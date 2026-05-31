# 09 — Anti-Patterns Found in This Codebase

Study these to explain **what not to do** in interviews — and why the rest of the codebase avoids them.

---

## 1. ★ `.Result` blocking — `SagaOrderManager.cs`

```41:41:Saga.Orchestrator/Saga.Orchestrator/OrderManager/SagaOrderManager.cs
                cart = _basketHttpRepository.GetBasketAsync(input.UserName).Result;
```

Same pattern on lines 51, 60, 74, 83, 118.

### Why it's bad

| Problem | Explanation |
|---------|-------------|
| **Blocks thread** | Waits synchronously for async operation |
| **Deadlock risk** | ASP.NET Core sync context + `.Result` can deadlock |
| **Scalability** | Thread pool starvation under load |
| **Hides async** | Method signature is sync `OrderResponse CreateOrder()` |

### Root cause here

`Stateless` state machine callbacks are **synchronous** `Func<>` — author blocked on async HTTP instead of making `CreateOrder` async end-to-end.

### Fix (conceptual)

```csharp
public async Task<OrderResponse> CreateOrderAsync(BasketCheckoutDto input)
{
    var cart = await _basketHttpRepository.GetBasketAsync(input.UserName);
    // ... state machine refactored to async or use CheckoutService pattern
}
```

**Compare:** `CheckoutService.CheckoutOrderAsync` — same business steps, **proper await**.

---

## 2. `.Wait()` on startup — `Product.API/Program.cs`

```csharp
ProductContextSeed.SeedProductAsync(context, Log.Logger).Wait();
```

Blocks main thread during startup seed — acceptable **only** at boot, not per-request.

**Better:**

```csharp
await ProductContextSeed.SeedProductAsync(context, Log.Logger);
// in async Main or host extension
```

---

## 3. `.GetAwaiter().GetResult()` — `CustomerContextSeed.cs`

```csharp
customerContext.Database.MigrateAsync().GetAwaiter().GetResult();
```

Same class of problem as `.Wait()` — sync blocking on async EF migrate.

---

## 4. `async void` — `CheckoutService.RollbackCheckoutOrder`

```85:104:Saga.Orchestrator/Saga.Orchestrator/Services/CheckoutService.cs
    private async void RollbackCheckoutOrder(string userName, long orderId, List<string> inventoryDocumentNos)
    {
        await _orderHttpRepository.DeleteOrderAsync(orderId);
        foreach (var documentNo in inventoryDocumentNos)
            await _inventoryHttpRepository.DeleteOrderByDocumentNoAsync(documentNo);
    }
```

### Why `async void` is dangerous

| Issue | Detail |
|-------|--------|
| **Uncaught exceptions** | Crash process or lost exceptions |
| **Can't await** | Caller in `catch` doesn't wait for rollback to finish |
| **Fire-and-forget** | Rollback may not complete before method returns `false` |

### Fix

```csharp
private async Task RollbackCheckoutOrderAsync(...)
{
    // ...
}

// in catch:
await RollbackCheckoutOrderAsync(...);
```

---

## 5. Fire-and-forget without await — `OrderRepository`

```csharp
public void CreateOrder(Order order) => CreateAsync(order);  // Task ignored!
public void DeleteOrder(Order order) => DeleteAsync(order);
```

Discards `Task` — exceptions unobserved. Handler uses async path instead (`SaveChangeAsync`), but these sync wrappers are risky.

---

## Summary table

| Location | Anti-pattern | Severity (request path) |
|----------|--------------|------------------------|
| `SagaOrderManager` | `.Result` | **High** |
| `CheckoutService.Rollback` | `async void` | **High** |
| `ProductContextSeed` / Program | `.Wait()` at startup | Low (boot only) |
| `CustomerContextSeed` | `.GetResult()` at seed | Low |
| `OrderRepository` | Unawaited Task | Medium |

---

## Interview answer

> "The codebase mostly follows async best practices — controllers and MediatR handlers use await throughout. The main exception is `SagaOrderManager`, which blocks on `.Result` because Stateless callbacks are synchronous; I'd refactor toward `CheckoutService`'s async approach or use async-friendly orchestration. I'd also fix `async void` rollback to return `Task` and await it."

---

## Next

→ [10-microservices-concurrency-model.md](./10-microservices-concurrency-model.md)
