# 11 — Interview Cheatsheet: Async & Concurrency

---

## 30-second pitch

> "This microservice solution uses async/await for all I/O — EF, HttpClient, Redis, gRPC, and MassTransit. Concurrency comes from the thread pool plus message queues, not manual threading. The best parallel example is `ValidationBehaviour` with `Task.WhenAll`. The best distributed async pattern is Basket publishing `BasketCheckoutEvent` to RabbitMQ while Ordering consumes it. I'd avoid `SagaOrderManager`'s `.Result` blocking and prefer `CheckoutService`'s async HTTP chain."

---

## Top examples to name-drop

| # | File | One line |
|---|------|----------|
| 1 | `ValidationBehaviour.cs` | Parallel validators via `Task.WhenAll` |
| 2 | `BasketsController.CheckoutAsync` + `BasketCheckoutConsumer` | Async messaging concurrency |
| 3 | `CheckoutService.cs` | Proper multi-step `await` HTTP saga |
| 4 | `HttpClientRetryPolicy.cs` | `RetryAsync`, circuit breaker, timeout |
| 5 | `OrderContext.SaveChangesAsync` | Async DB then domain events |
| 6 | `LoggingDelegatingHandler` | Async HttpClient pipeline |
| 7 | `BasketsController.UpdateBasketAsync` | Sequential gRPC (improve with WhenAll) |

---

## 20 Q&A

### 1. Difference async/await vs multi-threading?

Async frees thread during **I/O wait**. Multi-threading runs **CPU work** on multiple threads simultaneously. This repo is mostly async I/O.

### 2. Best `Task.WhenAll` example?

`ValidationBehaviour` — parallel FluentValidation.

### 3. Does async create a new thread?

**No** for I/O-bound await. Thread pool thread may resume continuation when I/O completes.

### 4. Why HTTP 202 on basket checkout?

Order creation is **async** via RabbitMQ — client shouldn't wait for Ordering service.

### 5. What runs the consumer?

MassTransit hosted service in Ordering.API — pulls from RabbitMQ, calls `Consume` async.

### 6. Why is `.Result` bad in ASP.NET?

Can **deadlock** and **blocks** thread pool threads → reduced throughput.

### 7. What's wrong with `async void`?

Exceptions can't be caught by caller; can't await completion. See `RollbackCheckoutOrder`.

### 8. Is DbContext thread-safe?

**No.** One context per request; don't parallel EF on same instance.

### 9. How does Polly retry without blocking?

`WaitAndRetryAsync` uses async delays.

### 10. Sequential vs parallel gRPC in basket?

Loop uses sequential `await`; could use `Task.WhenAll` per item for latency.

### 11. What is `CancellationToken` for?

Cooperative cancellation when client disconnects — passed in MediatR behaviours.

### 12. `Task` vs `Task<T>`?

`Task` = no result; `Task<T>` = returns T after await.

### 13. When domain events fire?

After `await base.SaveChangesAsync()` in `OrderContext`.

### 14. Competing consumers?

Multiple Ordering instances consume RabbitMQ queue in parallel.

### 15. HttpClient factory why?

Reuse connections; Polly handlers; avoid socket exhaustion.

### 16. Difference saga HTTP vs event checkout?

Saga: client waits for full chain. Event: fire-and-forget, decoupled.

### 17. `ConfigureAwait(false)` needed?

Rarely in ASP.NET Core — no legacy sync context. Not used in this repo.

### 18. `FirstOrDefaultAsync` vs `SingleOrDefaultAsync`?

Single throws if multiple matches — used for unique username lookup.

### 19. Hangfire concurrency?

Separate worker process; jobs queued and executed concurrently up to worker count.

### 20. How to improve SagaOrderManager?

Make orchestration async like `CheckoutService`; remove `.Result`.

---

## Code snippets to recall

**Good — parallel validation:**
```csharp
await Task.WhenAll(_validators.Select(v => v.ValidateAsync(context, cancellationToken)));
```

**Good — event publish:**
```csharp
await _publicEndpoint.Publish(eventMessage);
return Accepted();
```

**Good — HTTP saga:**
```csharp
var cart = await _basketHttpRepository.GetBasketAsync(userName);
var orderId = await _orderHttpRepository.CreateOrderAsync(order);
```

**Bad — blocking:**
```csharp
cart = _basketHttpRepository.GetBasketAsync(userName).Result;
```

---

## Study checklist tonight

- [ ] Read [02-star-task-whenall-validation.md](./02-star-task-whenall-validation.md)
- [ ] Trace [03-star-event-driven-checkout.md](./03-star-event-driven-checkout.md) diagram aloud
- [ ] Compare `CheckoutService` vs `SagaOrderManager` side by side in IDE
- [ ] Explain why no `lock`/`Parallel` in this codebase
- [ ] Memorize anti-patterns in [09-anti-patterns.md](./09-anti-patterns.md)

Good luck.
