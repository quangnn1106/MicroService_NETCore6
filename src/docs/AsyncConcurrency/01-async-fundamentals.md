# 01 — Async Fundamentals (Threads vs Tasks)

## The mental model for this codebase

When you see `async Task` in this solution, it almost always means:

> **"Release the thread while waiting for I/O"** (database, HTTP, Redis, RabbitMQ, gRPC)

It does **not** mean "spawn a new OS thread for each request."

---

## Thread vs Task vs async/await

| Concept | What it is | In this repo |
|---------|------------|--------------|
| **Thread** | OS-scheduled unit of execution | ASP.NET Core thread pool serves many requests |
| **Task** | Represents ongoing/async work | Return type of `GetBasketAsync()`, `SaveChangesAsync()` |
| **async/await** | Compiler syntax to resume after I/O completes | Used in controllers, handlers, repositories |

### I/O-bound vs CPU-bound

| Type | Example in repo | Best approach |
|------|-----------------|---------------|
| **I/O-bound** | EF `ToListAsync()`, `HttpClient.GetFromJsonAsync`, Redis `GetStringAsync` | `async/await` |
| **CPU-bound** | JSON serialize in memory, AutoMapper | Usually sync on request thread; use `Task.Run` only if heavy (rare here) |

---

## What happens on one HTTP request (ASP.NET Core)

```
1. Thread pool thread T1 picks up HTTP request
2. Controller action: await _repository.GetByIdAsync(1)
3. EF starts DB query → thread T1 is FREED (returns to pool)
4. Other requests use T1 while DB responds
5. DB completes → continuation runs (maybe T1 or another thread)
6. await completes → response sent
```

**Key interview line:** Async does not create extra threads for waiting on DB/network; it improves **scalability** under load.

---

## `Task` return types you will see

```csharp
Task                    // async void-like for methods with no result (prefer Task over void)
Task<T>                 // async method returning T
Task<T?>                // nullable result (GetByIdAsync)
ValueTask<T>            // not used in this repo (optimization for hot paths)
```

---

## `await` rules (golden rules)

1. **Async all the way** — controller → service → repository → EF/HttpClient
2. **Never block** — avoid `.Result`, `.Wait()`, `.GetAwaiter().GetResult()` on request threads
3. **Return Task from async methods** — don't wrap unnecessarily
4. **Use `CancellationToken`** — passed in MediatR handlers (see `ValidationBehaviour`)

---

## Where async appears in this solution (map)

```
HTTP Request
  └── Controller (async Task<IActionResult>)
        └── Repository / MediatR (async Task)
              └── EF Core *Async / HttpClient *Async / Redis *Async / gRPC *Async
                    └── Network / Database I/O
```

**MassTransit consumer** — separate async entry point (not HTTP):

```csharp
public async Task Consume(ConsumeContext<BasketCheckoutEvent> context)
```

RabbitMQ delivers messages; MassTransit invokes `Consume` on a worker — still async I/O when handler hits SQL Server.

---

## Concurrency without threads in this repo

| Mechanism | File | Concurrency type |
|-----------|------|------------------|
| `Task.WhenAll` | `ValidationBehaviour` | Parallel async operations |
| RabbitMQ + MassTransit | Basket → Ordering | Multiple consumers, multiple orders in parallel |
| HttpClient + Polly retry | Saga HttpRepositories | Retries async delays without blocking thread |
| Hangfire | `Hangfire.API` | Background job queue (separate worker process) |
| gRPC | Basket → Inventory.Grpc | Async RPC, HTTP/2 multiplexing |

---

## Next

→ [02-star-task-whenall-validation.md](./02-star-task-whenall-validation.md) — best parallel example
