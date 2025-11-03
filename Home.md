# LevadS: mediator on steroi... topics.

LevadS (pronounced "_levadas_") is a lightweight, topic-aware mediator for .NET that supports:

- Three communication modes:
  - Message (send-to-one / publish-to-many)
  - Request / Response
  - Request / Stream
- Topics with rich pattern matching and typed captures
- Execution context via headers
- Two-stage filtering (dispatch vs handling) with exception handlers
- Delegate- or class-based services
- Manual or attribute-driven automatic startup registration
- Runtime registration and disposal of services
- Easy integration
- .NET 8+

## Installation and setup

- Target framework: .NET 8+
- Package: install via NuGet:

    - .NET CLI

    ```powershell
    # Core library
    dotnet add package LevadS

    # (Optional) Contracts package with shared abstractions
    dotnet add package LevadS.Abstractions
    ```

    - Visual Studio Package Manager Console

    ```powershell
    # Core library
    Install-Package LevadS

    # (Optional) Contracts package with shared abstractions
    Install-Package LevadS.Abstractions
    ```

    - Direct csproj reference

    ```xml
    <ItemGroup>
    <PackageReference Include="LevadS" Version="0.4.0-beta" />
    <!-- Optional contracts-only package -->
    <PackageReference Include="LevadS.Abstractions" Version="0.4.0-beta" />
    </ItemGroup>
    ```

- Register LevadS in your service container:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddLevadS(b => b
    // Option A: manual registrations
    .AddMessageHandler<string>((string msg) => Console.WriteLine(msg))
        .WithFilter((ctx, next) => next())
    .AddRequestHandler<MyReq, MyResp>((MyReq r) => new MyResp())
    .AddStreamHandler<MyStreamReq, int>((MyStreamReq r) => Stream())

    // Option B: auto-discovery from assembly with attributes
    .RegisterServicesFromAssemblyContaining<MyHandler>()
);
```


- Inject `IDispatcher` and start sending your messages:
```csharp
var app = builder.Build();

app.MapGet("/weather/{city}", (IDispatcher d)
    => d.RequestAsync(new WeatherRequest(), topic: $"city:{city}"));

app.Run();
```



## Core concepts

### Communication modes

- Message: fire-and-forget
  - Send: `IDispatcher.SendAsync<TMessage>(message, topic?, headers?)` — delivered to the first matching handler
  - Publish: `IDispatcher.PublishAsync<TMessage>(message, topic?, headers?)` — delivered to all matching handlers
- Request/response
  - `IDispatcher.RequestAsync<TResponse>(request, topic?, headers?)` — handled by a single matching handler and returns a response
- Request/stream
  - `IDispatcher.StreamAsync<TResponse>(request, topic?, headers?)` — handled by a single matching handler and returns an `IAsyncEnumerable<TResponse>`

### Context and headers

All pipelines operate on a context implementing `IContext` and its specializations:

- `IMessageContext<TMessage>` for messages
- `IRequestContext<TRequest>` for request/response
- `IStreamContext<TRequest>` for request/stream

Every context exposes:
- `Headers` (read-only view) — modifiable by filters via the `next(newHeaders)` API
- `Topic` — effective topic of the dispatch
- `CapturedValues` — key/value map produced by topic pattern captures
- `DispatchType` — Send/Publish/Request/Stream
- `CancellationToken`
- `ServiceProvider`

Headers are immutable from the consumer’s perspective but can be replaced in filters by passing a new dictionary to `next(...)`.

## Topics and pattern matching

Topics are colon-separated by default, for example: `orders:created`, `foo:42`, `a:b:c`.

A topic pattern is validated by `IsValidTopicPattern` and matched by `MatchesTopicPattern`. Supported parts:

- Literal: any text without wildcards/braces, e.g., `orders`, `created`
- `#` repeated: each `#` matches exactly one part; e.g., `##` matches two parts
- `*`: matches zero or more parts (single asterisk only)
- `+`: matches one or more parts (single plus only)
- Captures: `{name}` or `{name:type}`; supported types: `int|int32|long|int64|double|bool|boolean|string|guid`

Examples
- `*` — matches anything (including empty topic)
- `orders:*` — any number of parts after `orders`
- `orders:##` — exactly two parts after `orders`
- `foo:+` — at least one part after `foo`
- `boo:{value}` — captures a string part as `value`
- `boo:{value:int}` — captures an int part as `value`

Captured values are available from `IContext.CapturedValues` and can be injected into delegates or constructors (see below).

> - Each and every message is dispatched using string topic.
> - Each and every service is registered using topic pattern.
> - Topic default on message dispatch is empty string `""` and topic pattern default for registered services is `"*"` (match-any).
> - When you don't need topics, don't use them! Every message will be handled anyway.
> - If no available handler matches topic and message types, an `InvalidOperationException` is thrown.

## Handlers: message, request, stream

Handlers are the units that process your messages/requests. There are three kinds, each with a dedicated interface and context:

- Message handlers — implement `IMessageHandler<TMessage>` and return `Task`
  - Method: `Task HandleAsync(IMessageContext<TMessage> ctx)`
- Request handlers — implement `IRequestHandler<TRequest, TResponse>` and return `Task<TResponse>`
  - Method: `Task<TResponse> HandleAsync(IRequestContext<TRequest> ctx)`
- Stream handlers — implement `IStreamHandler<TRequest, TResponse>` and return `IAsyncEnumerable<TResponse>`
  - Method: `IAsyncEnumerable<TResponse> HandleAsync(IStreamContext<TRequest> ctx)`

Selection and delivery
- Handlers are selected by topic pattern and type. Register with a `topicPattern` (default `"*"`).
- Delivery semantics:
  - Send/Request/Stream → delivered to the first matching handler
  - Publish → delivered to all matching handlers
- Type variance is supported (handlers registered on base/interface types may handle derived messages). See “Matching and variance”.

Registration options
- Manual registration of delegate-based handlers (builder):
  - `AddMessageHandler<T>(topicPattern?, delegate)`
  - `AddRequestHandler<TReq, TRes>(topicPattern?, delegate)`
  - `AddStreamHandler<TReq, TRes>(topicPattern?, delegate)`
- Manual registration of class-based handlers (builder):
  - `AddMessageHandler<T, THandler>(topicPattern?)`
  - `AddRequestHandler<TReq, TRes, THandler>(topicPattern?)`
  - `AddStreamHandler<TReq, TRes, THandler>(topicPattern?)`
- Automatic (attributes + scanning):
  - `[LevadSRegistration("orders:*")]` on concrete types
  - `[LevadSGenericRegistration<MyHandler<PlaceOrder, OrderPlaced>>("orders:place")]` for open generic types

Example (manual registration)
```csharp
levad.AddMessageHandler<string>(([FromTopic] string id, string msg) => Console.WriteLine($"{id}: {msg}"))
     .WithFilter((ctx, next) => next());

levad.AddRequestHandler<PlaceOrder, OrderPlaced>((PlaceOrder r) => new OrderPlaced());

levad.AddStreamHandler<MyStreamReq, int>((MyStreamReq r) => GetNumbers());
```

Error modes
- No matching handler results in `InvalidOperationException` (see “Error handling and edge cases”).
- For requests, exception handlers that return `true` must provide a fallback response.

## Filters: dispatch vs handling

LevadS handles message in two stages made of two distinct pipelines:

- Dispatch filters: run once per dispatch, before handler resolution; can modify topic and headers
  - Interfaces: `IMessageDispatchFilter<T>`, `IRequestDispatchFilter<TReq, TRes>`, `IStreamDispatchFilter<TReq, TRes>`
  - Delegate signatures receive `(context, next)` where `next(newTopic?, newHeaders?)` forwards with optional overrides
- Handling filters: run for each selected handler; can modify headers; include exception handlers
  - Interfaces: `IMessageHandlingFilter<T>`, `IRequestHandlingFilter<TReq, TRes>`, `IStreamHandlingFilter<TReq, TRes>`
  - Delegate signatures receive `(context, next)` where `next(newHeaders?)` forwards with optional header overrides

Registration
- Global filters: via `ILevadSBuilder.Add<Message|Request|Stream>Filter(...)`
- Scoped filters: attach to a handler via `.WithFilter(...)` on handler builders


## Exception handlers (handling-stage)

Exception handlers are specialized handling filters that catch unhandled exceptions of a given type and optionally provide a fallback.

- Message: `IMessageExceptionHandler<TMessage, TException>` or delegate `MessageExceptionHandlerDelegate<TMessage, TException>`
  - Return `true` to mark handled; `false` to rethrow
- Request: `IRequestExceptionHandler<TRequest, TResponse, TException>` or delegate
  - If handled, you must call the fallback callback with a `TResponse`; otherwise LevadS throws `InvalidOperationException("Fallback response not provided")`
- Stream: `IStreamExceptionHandler<TRequest, TResponse, TException>` or delegate
  - If handled, call the fallback callback for each replacement item you want to emit

These can be registered as global filters or attached scoped to a handler via `.WithExceptionHandler(...)`.


## Implementing services: delegate-based and class-based

You can implement handlers and filters as lambdas (delegates) or as classes implementing the appropriate interfaces.

- Message handler (delegate):
```csharp
levad.AddMessageHandler<string>((string msg) => Console.WriteLine(msg));
```
- Message handler (class):
```csharp
class PrintHandler : IMessageHandler<string>
{
    public Task HandleAsync(IMessageContext<string> ctx)
    {
        Console.WriteLine(ctx.Message);
        return Task.CompletedTask;
    }
}

levad.AddMessageHandler<string, PrintHandler>("*");
```
- Request handler (delegate):
```csharp
levad.AddRequestHandler<MyReq, MyResp>((MyReq req) => new MyResp());
```
- Stream handler (class):
```csharp
class Numbers : IStreamHandler<MyStreamReq,int>
{
    public async IAsyncEnumerable<int> HandleAsync(IStreamContext<MyStreamReq> ctx, CancellationToken _)
    {
        for (var i = 0; i < 3; i++) { yield return i; await Task.Yield(); }
    }
}
```

The same pattern applies to dispatch/handling filters.


## Registering services

### Manual registration (Program.cs via builder)

- Handlers:
```csharp
levad.AddMessageHandler<string>((string s) => { /* ... */ });
levad.AddRequestHandler<MyReq, MyResp>((MyReq r) => new MyResp());
levad.AddStreamHandler<MyStreamReq, int>((MyStreamReq r) => GetStream());
```
- Filters (global):
```csharp
levad.AddMessageDispatchFilter<string>((ctx, next) => next(ctx.Topic, ctx.Headers));
levad.AddMessageFilter<string>((ctx, next) => next());
levad.AddRequestFilter<MyReq, MyResp>((ctx, next) => next());
levad.AddStreamFilter<MyStreamReq, int>((ctx, next) => next());
```
- Exception handlers (global):
```csharp
levad.AddRequestExceptionHandler<MyReq, MyResp, TimeoutException>((ctx, fallback) =>
{
    fallback(new MyResp());
    return Task.FromResult(true);
});
```
- Scoped filters/exception handlers:
```csharp
levad.AddMessageHandler<string>((string s) => Console.WriteLine(s))
     .WithFilter((ctx, next) => next())
     .WithExceptionHandler<InvalidOperationException>((ctx) => Task.FromResult(true));
```

All `Add*` methods accept an optional `topicPattern` overload; default is `"*"`.

### Automatic registration (attributes + scanning)

Add attributes to your classes and call `RegisterServicesFromAssemblyContaining<T>()`.

- Register a concrete type implementing a LevadS interface for a given topic pattern:
```csharp
[LevadSRegistration("orders:{id:int}")]
class OrdersHandler : IMessageHandler<OrderMsg> { /* ... */ }
```
- Narrow to a specific interface if a class implements multiple:
```csharp
[LevadSRegistration<IRequestHandlingFilter<PlaceOrder,OrderPlaced>>("orders:place")]
class OrderValidationFilter : IRequestHandlingFilter<PlaceOrder,OrderPlaced> { /* ... */ }
```
- Register generic implementations by specifying a CLOSED generic service type (and optionally the specific CLOSED interface):
```csharp
// Place the attribute on the generic class definition and close it via the attribute
[LevadSGenericRegistration<MyHandler<PlaceOrder, OrderPlaced>>("foo:bar")]
// Or narrow to a specific closed interface implemented by the closed class
[LevadSGenericRegistration<IRequestHandler<PlaceOrder, OrderPlaced>, MyHandler<PlaceOrder, OrderPlaced>>("foo:bar")]
class MyHandler<TReq, TRes> : IRequestHandler<TReq, TRes> { /* ... */ }
```
- Scope filters to a specific handler type:
```csharp
[LevadSFilterFor<SomeHandler>]
[LevadSRegistration("foo:*")]
class OnlyForSomeHandlerFilter : IMessageHandlingFilter<string> { /* ... */ }
```
- Scope exception handlers to a specific handler type:
```csharp
[LevadSExceptionHandlerFor<SomeHandler>]
[LevadSRegistration("foo:*")]
class SomeHandlerException : IMessageExceptionHandler<string, InvalidOperationException> { /* ... */ }
```

Notes
- Registration attributes validate patterns using `IsValidTopicPattern`.
- Filter/exception scoping uses handler keys under the hood; global registrations use the special key `"global"`.


## Runtime registration and disposal

You can add and remove handlers/filters at runtime via injectable registers.

- Message: `IMessageServicesRegister` (includes handlers, dispatch filters, handling filters, exception handlers)
- Request: `IRequestServicesRegister`
- Stream: `IStreamServicesRegister`

Example (SSE-style subscription; see `LevadS.Examples.Program`):
```csharp
app.MapGet("/subscribe", async (HttpContext http, IHandlersRegister register) =>
{
    http.Response.Headers.Append("Content-Type", "text/event-stream");

    var handle = register
        .AddMessageHandler<string>(async (string message) =>
        {
            await http.Response.WriteAsync($"data: {message}\n\n");
            await http.Response.Body.FlushAsync();
        })
        .Build();

    await using (handle)
    {
        while (!http.RequestAborted.IsCancellationRequested)
            await Task.Delay(1000);
    }

    return Results.Empty;
});
```

- Builder `Build()` returns `IAsyncDisposable`; disposing unregisters the services and disposes any created singletons/scoped instances tied to the registration.


## Parameter and constructor binding

LevadS can inject values into delegates and constructors:

- From topic captures
  - Explicit: `[FromTopic]` or `[FromTopic("name")]`
  - Implicit by parameter name (case-insensitive) when provider doesn’t supply the parameter
  - Values are converted to the target type (`int`, `double`, `bool`, `Guid`, etc.)
- From message/request
  - Delegate parameters typed as the message/request, or marked `[FromMessage]` / `[FromRequest]`
- Context
  - Parameters assignable to the relevant context interface are injected (`IMessageContext<T>`, `IRequestContext<T>`, `IStreamContext<T>`, or base `IContext`)
- Services
  - Remaining parameters are resolved from `IServiceProvider`
- Defaults
  - If still unresolved and a default value exists, it’s used

Resolution order (delegates and constructors):
1) `[FromTopic]` → 2) implicit topic by name → 3) message/request parameter → 4) context parameter → 5) DI services → 6) default value → error

Examples
```csharp
levad.AddMessageHandler<string>(([FromTopic] string tenant, string message) => { /* ... */ });
levad.AddRequestHandler<PlaceOrder, OrderPlaced>(((IRequestContext<PlaceOrder> ctx)) => new OrderPlaced());

class Handler([FromTopic("id")] int id, ILogger<Handler> log) : IMessageHandler<string>
{
    public Task HandleAsync(IMessageContext<string> ctx) { /* ... */ return Task.CompletedTask; }
}
```


## Using the dispatcher

```csharp
// Send to first matching handler
await dispatcher.SendAsync("hello", topic: "foo:bar", headers: new() { ["x-corr-id"] = Guid.NewGuid() });

// Publish to all matching handlers
await dispatcher.PublishAsync("broadcast", topic: "foo:+");

// Request/response (explicit TResponse)
var resp = await dispatcher.RequestAsync<PlaceOrderResponse>(new PlaceOrder(/*...*/), topic: "orders:place");

// Request/response (IRequest<TResponse> enables type inference — no generic needed)
// If PlaceOrder : IRequest<PlaceOrderResponse>
var respInferred = await dispatcher.RequestAsync(new PlaceOrder(/*...*/), topic: "orders:place");

// Request/response (object request with explicit TResponse)
var resp2 = await dispatcher.RequestAsync<MyResp>((object)new MyReq(), topic: "topic");

// Request/stream (explicit TResponse)
await foreach (var item in dispatcher.StreamAsync<int>(new MyStreamReq(), topic: "stream:topic"))
{
    Console.WriteLine(item);
}

// Request/stream (IRequest<TResponse> enables type inference — no generic needed)
// If MyStreamReq : IRequest<int>
await foreach (var item in dispatcher.StreamAsync(new MyStreamReq(), topic: "stream:topic"))
{
    Console.WriteLine(item);
}
```

Dispatch filters can alter the effective topic and headers:
```csharp
levad.AddMessageDispatchFilter<string>((ctx, next) =>
{
    var headers = new Dictionary<string, object>(ctx.Headers) { ["x-user"] = "alice" };
    return next(topic: ctx.Topic, headers: headers);
});
```

Handling filters can alter headers per-handler execution:
```csharp
levad.AddRequestHandler<MyReq, MyResp>((MyReq r) => new MyResp())
     .WithFilter((ctx, next) =>
     {
         var headers = new Dictionary<string, object>(ctx.Headers) { ["x-scoped"] = true };
         return next(headers);
     });
```

> Implementing `IRequest<TResponse>` on request message types simplifies dispatcher calls, but is completely optional for LevadS to work.

## Matching and variance

Handler and filter selection supports variance for message/request/response types:
- Message handlers may match when registered against interfaces or base classes of the message
- Request/stream handlers consider both request and response variance when mapping implementations

The service resolver envelopes filters/handlers so that implementations written for base/interface types can participate in pipelines handling derived/concrete types.


## Error handling and edge cases

- No matching handler
  - `RequestAsync`/`StreamAsync` throw `InvalidOperationException("No handler found for ...")`
- Exception handlers
  - Request exception handlers must provide a fallback via `fallbackCallback` if they return `true`
- Cancellation
  - Pipelines check `CancellationToken` and stop early
- Topics
  - Invalid patterns throw `ArgumentException`; captures require unique names and supported types


## Minimal end-to-end example

```csharp
builder.Services.AddLevadS(b => b
    .AddMessageHandler<string>("chat:{id}", ([FromTopic] string id, string msg)
        => Console.WriteLine($"{id}: {msg}"))
);

app.MapGet("/send/{id}/{msg}", (IDispatcher d, string id, string msg)
    => d.SendAsync(msg, topic: $"chat:{id}"));
```


## Reference index

- Public dispatcher: `LevadS.IDispatcher`
- Builder: `LevadS.Interfaces.ILevadSBuilder`
- Contexts: `LevadS.Interfaces.IMessageContext<T>`, `IRequestContext<T>`, `IStreamContext<T>`
- Handlers: `IMessageHandler<T>`, `IRequestHandler<TReq, TRes>`, `IStreamHandler<TReq, TRes>`
- Filters (dispatch): `IMessageDispatchFilter<T>`, `IRequestDispatchFilter<TReq, TRes>`, `IStreamDispatchFilter<TReq, TRes>`
- Filters (handling): `IMessageHandlingFilter<T>`, `IRequestHandlingFilter<TReq, TRes>`, `IStreamHandlingFilter<TReq, TRes>`
- Exception handlers: `IMessageExceptionHandler<T, TEx>`, `IRequestExceptionHandler<TReq, TRes, TEx>`, `IStreamExceptionHandler<TReq, TRes, TEx>`
- Attributes: `LevadSRegistration`, `LevadSGenericRegistration`, `LevadSFilterFor`, `LevadSExceptionHandlerFor`, `FromTopic`, `FromMessage`, `FromRequest`


## Verified status

- Build and tests: PASS (local `dotnet test` succeeded)
- Lint/type-check: PASS (C# compile succeeded with warnings only)
