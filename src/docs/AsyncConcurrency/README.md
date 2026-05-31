# Async/Await & Concurrency — Deep Dive Study Guide

Interview-focused guide using **real examples from this TEDU microservice codebase**.

## What this codebase teaches (and does not teach)

| Topic | Found in codebase? | Best file |
|-------|-------------------|-----------|
| **async/await** (I/O-bound) | Yes — everywhere | `CheckoutService`, `BasketCheckoutConsumer` |
| **Parallel async** (`Task.WhenAll`) | Yes — one clear example | `ValidationBehaviour.cs` |
| **Message-based concurrency** | Yes | MassTransit + RabbitMQ checkout flow |
| **Async HTTP + resilience** | Yes | `HttpClientRetryPolicy` + Saga HttpRepositories |
| **gRPC async** | Yes | `StockItemGrpcService`, `Inventory.Grpc` |
| **MediatR async pipeline** | Yes | Behaviours + handlers |
| **Explicit multi-threading** (`lock`, `Parallel.ForEach`, `Task.Run`) | **No** | — |
| **Anti-patterns** (`.Result`, `.Wait()`) | Yes — learn what NOT to do | `SagaOrderManager.cs` |

> **Interview insight:** Modern ASP.NET Core microservices rarely use raw threads. They use **async I/O** + **message queues** for concurrency. This repo is a realistic example of that model.

---

## Ranked: Top 5 examples to study

| Rank | Example | File(s) | Why it's the best |
|------|---------|---------|-------------------|
| **1** | Parallel validation | `ValidationBehaviour.cs` | Only `Task.WhenAll` — true concurrent async |
| **2** | Event-driven checkout | `BasketsController` → RabbitMQ → `BasketCheckoutConsumer` | Async + decoupled concurrency across services |
| **3** | Proper async saga | `CheckoutService.cs` + `OrderHttpRepository.cs` | Full `await` chain across HTTP calls |
| **4** | Polly async policies | `HttpClientRetryPolicy.cs` | `RetryAsync`, `CircuitBreakerAsync`, `TimeoutAsync` |
| **5** | MediatR pipeline | `PerformanceBehaviour`, `UnhandledExceptionBehaviour`, handlers | Async middleware chain + `CancellationToken` |

**Anti-pattern study:** `SagaOrderManager.cs` — blocking with `.Result` inside sync method.

---

## Reading order

| # | File | Topic |
|---|------|-------|
| 1 | [01-async-fundamentals.md](./01-async-fundamentals.md) | Threads vs Tasks, I/O-bound, ASP.NET thread pool |
| 2 | [02-star-task-whenall-validation.md](./02-star-task-whenall-validation.md) | **Best parallel async example** |
| 3 | [03-star-event-driven-checkout.md](./03-star-event-driven-checkout.md) | **Best concurrency across services** |
| 4 | [04-star-async-http-saga.md](./04-star-async-http-saga.md) | Proper async HTTP orchestration |
| 5 | [05-mediatr-pipeline.md](./05-mediatr-pipeline.md) | Async pipeline behaviours |
| 6 | [06-savechanges-domain-events.md](./06-savechanges-domain-events.md) | Sequential async after DB commit |
| 7 | [07-httpclient-polly.md](./07-httpclient-polly.md) | Async resilience patterns |
| 8 | [08-sequential-grpc-basket.md](./08-sequential-grpc-basket.md) | Sequential await in loop + improvement ideas |
| 9 | [09-anti-patterns.md](./09-anti-patterns.md) | `.Result`, `.Wait()`, `async void` in this repo |
| 10 | [10-microservices-concurrency-model.md](./10-microservices-concurrency-model.md) | Queues, scoped lifetime, no shared memory |
| 11 | [11-interview-cheatsheet.md](./11-interview-cheatsheet.md) | Q&A for tomorrow |

---

## One diagram: checkout concurrency models

```mermaid
sequenceDiagram
    participant Client
    participant Basket as Basket.API
    participant RMQ as RabbitMQ
    participant Order as Ordering.API
    participant Saga as Saga.Orchestrator

    Note over Client,Saga: Model A — Event-driven (async message)
    Client->>Basket: POST checkout
    Basket->>RMQ: Publish BasketCheckoutEvent
    Basket-->>Client: 202 Accepted
    RMQ->>Order: Consume (async worker)
    Order->>Order: MediatR CreateOrderCommand

    Note over Client,Saga: Model B — Saga (sync HTTP chain)
    Client->>Saga: POST checkout
    Saga->>Basket: await GetBasketAsync
    Saga->>Order: await CreateOrderAsync
    Saga->>Order: await GetOrderAsync
    Saga-->>Client: 200 OK / failure
```
