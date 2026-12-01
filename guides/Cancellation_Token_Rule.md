# Cancellation token: one token, end to end (MUST-FIX)

**Applies to:** every C# backend change that calls a mediator (`ISender`, `IMediator`, `IPublisher`).
**Severity:** every violation is a Must-Fix in review.

## The rule

The `CancellationToken` that ASP.NET Core gives the endpoint is passed down through every layer, unchanged. Each hop passes
the token it received. Nobody creates a new one.

```
endpoint  →  Send(request, ct)  →  handler  →  service  →  Send(request, ct) inside the service  →  nested handler …
```

Every `Send`, `Publish` and `CreateStream` call passes the token as its last argument.

## What each layer does

### 1. Endpoint (controller or minimal API)

Declare a `CancellationToken cancellationToken` parameter and forward it to `Send`.

- ASP.NET Core binds the parameter to `HttpContext.RequestAborted` itself. It is not a route, query or body value, and
  the caller never sends it.
- Declaring it is not enough. It flows nowhere unless the endpoint passes it on.
- With no parameter, or a `Send` without the token, MediatR uses `CancellationToken.None`. The handler then never sees a
  client abort.

```csharp
app.MapGet("/items", async (ISender sender, CancellationToken cancellationToken) =>
{
    var result = await sender.Send(new GetItemsQuery(), cancellationToken);
    return Results.Ok(result);
});
```

### 2. Handler

`Handle(request, cancellationToken)` receives the token from the `Send` call. The handler passes it to:

- every service method it calls,
- every mediator call it makes,
- every EF Core / `HttpClient` call (`ToListAsync(cancellationToken)`, `SaveChangesAsync(cancellationToken)`).

### 3. Service

A service method that calls a mediator, or any async API, declares `CancellationToken cancellationToken` as its **own last
parameter** and passes it on.

- The handler passes its token to the service. The service passes that same token to any mediator call inside it.
- Do not give the parameter a `= default` value to avoid updating callers. Update the callers.
- Do not read the token from `HttpContext`, `BaseService` or `BaseHandler`.

```csharp
public async Task<OrderDto> SubmitAsync(Guid id, CancellationToken cancellationToken)
{
    var order = await repository.GetAsync(id, cancellationToken);
    await sender.Send(new NotifyApproversCommand(order.Id), cancellationToken);   // same token
    return order.ToDto();
}
```

## What is a violation

| Violation | Example |
|---|---|
| `Send`/`Publish`/`CreateStream` without a token | `await sender.Send(command);` |
| Endpoint with no `CancellationToken` parameter that calls a mediator | `async (ISender sender) => await sender.Send(q)` |
| Handler calls a service without passing its token | `await service.SubmitAsync(id);` |
| Service calls a mediator without its own token | `await sender.Send(cmd);` inside a service method |
| Service method calls a mediator but has no token parameter | `Task SubmitAsync(Guid id)` |
| Token parameter with a default value | `CancellationToken cancellationToken = default` |
| A new token created for a mediator call | `new CancellationTokenSource().Token`, `CancellationToken.None`, `default` |
| Token taken from a base class or a static | `BaseService.CancellationToken`, `BaseHandler.CancellationToken` |

`CancellationToken.None` or `default` is allowed only with a comment that says why the work must survive cancellation.

> **Do not use `BaseService.CancellationToken` or `BaseHandler.CancellationToken`.** In this codebase they are always
> already cancelled. A query that receives one throws `OperationCanceledException`.

## What the reviewer reports

For each violation the review finding:

- quotes the exact call (`Send(...)`, service call or `new CancellationTokenSource()`) with its line,
- names the method whose signature must take the token (endpoint, handler or service method),
- says which callers must pass the token down, when a service method gains the parameter.

## Where the rule lives

| Place | Location |
|---|---|
| Review guidelines | `code-review-guidelines.md`, "Every mediator call must pass the cancellation token" |
| Review pass prompt | `.claude/skills/pr-review/engine/pass-system.md`, lens L19 |
| Checklist | `guides/C#_Checklist.md`, MUST-FIX (cancellation token) |
| Module Brains | PR https://github.com/pbsgears/ososerp/pull/16014 (Cms, Crm, SDM, SMS, PMO, FinanceSupplyChain, HRMS, Lnd, Dashboard) |
