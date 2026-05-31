# 10 — Microservices Concurrency Model (No Shared Memory)

This solution achieves **concurrency** without classic multi-threading patterns (`lock`, `ConcurrentDictionary`, `Parallel.ForEach`).

---

## Three layers of concurrency

### Layer 1: Process / instance scaling

```
                    ┌─────────────┐
Load Balancer ─────►│ Ordering #1 │──┐
                    └─────────────┘  │
                    ┌─────────────┐  ├──► SQL Server
                    └── Ordering #2 │──┘
                    ┌─────────────┐
                    └── Ordering #3 │──► RabbitMQ consumers in parallel
```

Each instance runs independent async request loops.

### Layer 2: Async I/O per instance

One instance handles **many concurrent HTTP requests** on few threads because awaits release threads during I/O.

### Layer 3: Message queue parallelism

Multiple `BasketCheckoutEvent` messages processed by multiple consumer instances concurrently — **competing consumers** pattern.

---

## Service boundaries = concurrency boundaries

| Service | Data store | Isolation |
|---------|------------|-----------|
| Basket | Redis | Own cart keys per username |
| Ordering | SQL Server | Own OrderDb |
| Inventory | MongoDB | Own inventory collection |
| Product | MySQL | Own ProductDB |

**No shared in-memory state** between services → no `lock` needed across services.

Race conditions move to **business level** (e.g. overselling stock) — solved by inventory service logic / saga, not C# locks.

---

## DI lifetimes and thread safety

| Service | Lifetime | Thread-safe? |
|---------|----------|--------------|
| `DbContext` | Scoped | **Not** for parallel use on same instance |
| `IHttpClientFactory` clients | Transient/typed | HttpClient is thread-safe |
| `IDistributedCache` (Redis) | Singleton impl | Thread-safe |
| Repositories | Scoped | One per request |

**Rule:** Never run `Task.WhenAll` with two EF queries on **same** `DbContext`.

ValidationBehaviour is safe — validators don't touch DbContext concurrently in a bad way (only validation rules).

---

## Hangfire — background concurrency

`BasketRepository` schedules email via HTTP to `Hangfire.API`:

```csharp
var jobId = await _scheduledJobsClient.SendReminderEmailAsync(model);
```

Hangfire runs jobs on **worker threads** in Hangfire process — separate from ASP.NET request handling.

**Decoupling:** Cart update doesn't wait for email to send — only for job **enqueue** HTTP call.

---

## Redis cart updates

```csharp
await _redisCacheService.SetStringAsync(cart.UserName, jsonCart, options);
```

Redis is single-threaded per instance but **network async** from Basket.API perspective. Concurrent updates to **same username** from two clients could race — production might use Redis transactions or optimistic concurrency.

---

## gRPC / HTTP/2

gRPC client multiplexes many calls on one connection — concurrent stock requests possible at transport level even when controller loop is sequential.

---

## What "multi-threading" means in interviews for this stack

When interviewer asks about concurrency in microservices, discuss:

1. **async/await** for I/O scalability  
2. **Message brokers** for async work distribution  
3. **Horizontal scaling** of stateless APIs  
4. **Idempotency** and **sagas** for distributed consistency  
5. **Polly** for fault tolerance  

Not: "we spawn threads per request."

---

## Next

→ [11-interview-cheatsheet.md](./11-interview-cheatsheet.md)
