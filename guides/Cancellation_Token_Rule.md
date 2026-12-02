# Cancellation token: one token, end to end (MUST-FIX)

**Applies to:** every C# backend change that calls a mediator (`ISender`, `IMediator`, `IPublisher`), in **net8.0+ hosts**
(everything under `src/`). The legacy `Core/` and `JobPortal/` projects are on net7.0 and are out of scope for this rule.
The client-abort behaviour described below was checked against the .NET 8 runtime only.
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
| Token parameter with a default value on a new or changed method | `CancellationToken cancellationToken = default` |
| A new token created for a mediator call | `new CancellationTokenSource().Token`, `CancellationToken.None`, `default` |
| Token taken from a base class or a static | `BaseService.CancellationToken`, `BaseHandler.CancellationToken` |
| A catch-all that swallows cancellation | `catch (Exception) { ... }` or `catch { ... }` around awaited work, with no `OperationCanceledException` rethrow |

`CancellationToken.None` or `default` is allowed only with a comment that says why the work must survive cancellation.

> **Do not use `BaseService.CancellationToken` or `BaseHandler.CancellationToken`.** In this codebase they are always
> already cancelled. A query that receives one throws `OperationCanceledException`.

## Scope: what the reviewer flags

- The rule applies to **new or changed** code in the PR. Do not flag untouched lines.
- Fix the path the PR touches. When a service method gains the token parameter, update its direct callers. Do not ask
  for a sweep of unrelated callers or services in the same PR.
- **Signatures that mirror EF Core are exempt** from the `= default` ban: `SaveChangesAsync(CancellationToken cancellationToken = default)`
  on the `I<Module>DbContext` interfaces. Every other method that a PR adds or changes takes the token with no default.
- Existing `= default` parameters in services the PR does not change are not flagged. Mention them once as a follow-up at
  most.

## Cancellation is not an error

- Do not swallow `OperationCanceledException` / `TaskCanceledException`. A `try/catch (Exception)` around awaited work
  must either rethrow cancellation (`catch (OperationCanceledException) { throw; }` placed first, or a
  `when (ex is not OperationCanceledException)` filter) or not exist.
- Handlers and services do not turn cancellation into a result or an error. They let it propagate.
- A real client abort needs no code in `CustomExceptionHandler`. ASP.NET Core's `ExceptionHandlerMiddleware` already
  handles `OperationCanceledException` (and `IOException`) when `HttpContext.RequestAborted` is cancelled: it logs it,
  sets status 499 if the response has not started, and returns **without calling any registered `IExceptionHandler`**.
  This requires the host to call `UseExceptionHandler`. Do not ask for a cancellation branch in `CustomExceptionHandler`
  for this case.
- Hosts that call `UseExceptionHandler` today: `src/Web`, `src/SRM.Portal/SRM.Portal.Web`, `src/Dashboard.Web`. Hosts
  that do not (no match in `src`): `JobPortal.Web`, `OBP.Gateway.Web`, `BoldReports`, `Notifications`, `Jobs`. On a
  host without it, a client abort is an unhandled exception with no 499 early exit. If a PR adds MediatR endpoints to
  such a host, flag the missing `UseExceptionHandler` once on the PR.
- An `OperationCanceledException` that is **not** from `RequestAborted` (a timeout or a linked token that fired) does
  reach `CustomExceptionHandler`, where it falls into the default `_ =>` branch: logged as an error and returned as a 500.
  Flag a PR that adds such a timeout or linked token without deciding the status code for it.

## Background work and writes

- **No request, no request token.** Hosted services, Hangfire/scheduled jobs and fire-and-forget work have no
  `RequestAborted`. Use the `stoppingToken` or the job's own token for them. Use `CancellationToken.None` only with a
  comment that says why the work must finish.
- **Commands and writes get the token too.** `SaveChangesAsync(cancellationToken)` is correct: a client abort before the
  commit rolls the transaction back, which is the intended result.
- **Work that must complete once it has started** (for example sending a notification after the data is already
  committed, or the second half of a multi-step operation that cannot be left half done) may use
  `CancellationToken.None` with a comment that names the step and says why it must survive cancellation. Without that
  comment it is a violation.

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
