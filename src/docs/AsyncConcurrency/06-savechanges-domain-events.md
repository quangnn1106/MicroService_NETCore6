# 06 — `SaveChangesAsync` + Domain Events (Sequential Async)

**File:** `Services/Ordering/Ordering.Infrastructure/Persistence/OrderContext.cs`  
**Helper:** `BuildingBlocks/Infrastructure/Extensions/MediatorExtensions.cs`

---

## Override pattern

```48:84:Services/Ordering/Ordering.Infrastructure/Persistence/OrderContext.cs
    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = new CancellationToken())
    {
        SetBaseEventsBeforeSaveChages();  // collect domain events BEFORE save

        // audit fields on Added/Modified entities (sync loop)
        foreach (var item in modified) { ... }

        var result = await base.SaveChangesAsync(cancellationToken);  // DB I/O
        await _mediator.DispatchDomainEventAsync(_baseEvents, _logger);  // AFTER commit

        return result;
    }
```

---

## Why order matters: DB first, then events

```
1. SetBaseEventsBeforeSaveChages()  — snapshot events from entities
2. Apply audit timestamps            — sync, in-memory
3. await base.SaveChangesAsync()     — transaction hits SQL Server
4. await DispatchDomainEventAsync()  — publish OrderCreatedEvent etc.
```

**Reason:** Handlers (e.g. send email on `OrderCreatedEvent`) should run **after** order is persisted — avoids notifying about orders that failed to save.

---

## Domain event dispatch — sequential await

```10:21:BuildingBlocks/Infrastructure/Extensions/MediatorExtensions.cs
    public static async Task DispatchDomainEventAsync(this IMediator mediator, List<BaseEvent> domainEvents, ILogger logger)
    {
        foreach (var domainEvent in domainEvents)
        {
            await mediator.Publish(domainEvent);
            // log...
        }
    }
```

**Sequential** `await mediator.Publish` — one event at a time.

**Could parallelize?** Only if handlers are independent and don't share DbContext:

```csharp
// Possible if handlers are safe:
await Task.WhenAll(domainEvents.Select(e => mediator.Publish(e)));
```

This codebase chooses **sequential** for simplicity and predictable ordering.

---

## `OrdersDomainHandler` — async signature, sync work

```csharp
public Task Handle(OrderCreatedEvent notification, CancellationToken cancellationToken)
{
    // build email, log — sync
    return Task.CompletedTask;
}
```

Returns **`Task.CompletedTask`** — "async method with no await" (no I/O in handler currently).

**Interview:** If email were sent via SMTP async, you'd `await _emailService.SendAsync(...)`.

---

## Concurrency note: one DbContext per request

`OrderContext` is **scoped**. All `SaveChangesAsync` in one HTTP/message consume share one context — **not thread-safe** for parallel operations on same instance.

---

## Next

→ [07-httpclient-polly.md](./07-httpclient-polly.md)
