# 05 — MediatR Async Pipeline

**Files:** `Ordering.Application/Common/Behaviours/*.cs`, `OrdersController.cs`, `CreateOrderCommandHandler.cs`

---

## End-to-end async path (HTTP → DB)

```csharp
// OrdersController.cs
public async Task<ActionResult<ApiResult<long>>> CreateOrder(CreateOrderCommand command)
{
    var result = await _mediator.Send(command);
    return Ok(result);
}
```

```csharp
// CreateOrderCommandHandler.cs
public async Task<ApiResult<long>> Handle(CreateOrderCommand request, CancellationToken cancellationToken)
{
    var orderEntity = _mapper.Map<Order>(request);
    _orderRepository.CreateOrder(orderEntity);
    orderEntity.AddOrder();
    await _orderRepository.SaveChangeAsync();
    return new ApiSuccessResult<long>(orderEntity.Id);
}
```

---

## Pipeline behaviours (all async)

### 1. UnhandledExceptionBehaviour

```csharp
public async Task<TResponse> Handle(..., RequestHandlerDelegate<TResponse> next, ...)
{
    try
    {
        return await next();
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, ...);
        throw;
    }
}
```

Wraps entire inner pipeline — logs and rethrows.

### 2. PerformanceBehaviour

```csharp
_timer.Start();
var response = await next();
_timer.Stop();
if (elapsedMilliseconds > 500) _logger.LogWarning("Long Running Request...");
```

**Note:** `Stopwatch` measures wall-clock time including all `await` waits inside handler (DB time counts).

### 3. ValidationBehaviour

`Task.WhenAll` — see [02-star-task-whenall-validation.md](./02-star-task-whenall-validation.md)

---

## `RequestHandlerDelegate` — async continuation

```csharp
RequestHandlerDelegate<TResponse> next
```

Calling `await next()` invokes the **next** behaviour or the handler. This is the async version of middleware:

```
await next() in UnhandledException
  → await next() in Performance
    → await next() in Validation
      → await Handle() in CreateOrderCommandHandler
```

---

## Consumer also uses MediatR async

```csharp
// BasketCheckoutConsumer
var result = await _mediator.Send(command);
```

Same pipeline runs for **message-triggered** commands — not only HTTP.

---

## `CancellationToken` in handlers

`CreateOrderCommandHandler` receives `cancellationToken` but doesn't pass it to `SaveChangeAsync` in current code:

```csharp
await _orderRepository.SaveChangeAsync();  // could pass cancellationToken
```

**Improvement for interviews:** Mention propagating token to EF:

```csharp
await _context.SaveChangesAsync(cancellationToken);
```

---

## Sync vs async in same handler

```csharp
_orderRepository.CreateOrder(orderEntity);  // sync — adds to DbContext change tracker
orderEntity.AddOrder();                     // sync — domain logic / events
await _orderRepository.SaveChangeAsync();   // async — DB I/O
```

In-memory work stays sync; only I/O is async — correct pattern.

---

## Next

→ [06-savechanges-domain-events.md](./06-savechanges-domain-events.md)
