# 03 — ★ Best Example: Event-Driven Async (MassTransit + RabbitMQ)

**Concurrency model:** Multiple services process work **asynchronously** without blocking each other — via message queue, not shared threads.

---

## The three files that tell the story

| Role | File |
|------|------|
| **Publisher** | `Services/Basket.API/Controllers/BasketsController.cs` |
| **Broker** | RabbitMQ (docker-compose) |
| **Consumer** | `Services/Ordering/Ordering.API/EventBusConsumer/BasketCheckoutConsumer.cs` |

---

## 1. Publisher — Basket checkout (fire-and-forget)

```70:84:Services/Basket.API/Controllers/BasketsController.cs
        public async Task<ActionResult> CheckoutAsync(BasketCheckout basketCheckout)
        {
            var basket = await _basketRepository.GetBasketByUserNameAsync(basketCheckout.UserName);
            if (basket == null) return NotFound();

            // publish checkout event to EventBus Message
            var eventMessage = _mapper.Map<BasketCheckoutEvent>(basketCheckout);
            eventMessage.TotalPrice = basket.TotalPrice;
            await _publicEndpoint.Publish(eventMessage);

            // remove the basket
            await _basketRepository.DeleteBasketFromUserNameAsync(basket.UserName);

            return Accepted();
        }
```

### Async flow (HTTP thread)

```
Step 1: await GetBasketByUserNameAsync     → Redis I/O
Step 2: await _publicEndpoint.Publish(...)  → RabbitMQ I/O (MassTransit)
Step 3: await DeleteBasketFromUserNameAsync → Redis I/O
Step 4: return Accepted()                   → HTTP 202
```

**Important:** Order is **NOT created** in this request. Client gets **202 Accepted** — work continues asynchronously on Ordering service.

---

## 2. MassTransit configuration — Basket (publisher only)

```76:96:Services/Basket.API/Extensions/ServiceExtensions.cs
        private static void ConfigureMassTransit(this IServiceCollection services)
        {
            // ...
            services.AddMassTransit(config =>
            {
                config.UsingRabbitMq((ctx, cfg) =>
                {
                    cfg.Host(mqConnection);
                });
                config.AddRequestClient<IBasketCheckoutEvent>();
            });
        }
```

Basket registers RabbitMQ host + request client — **no consumer** in Basket.API.

---

## 3. Consumer — Ordering service

```23:28:Services/Ordering/Ordering.API/EventBusConsumer/BasketCheckoutConsumer.cs
    public async Task Consume(ConsumeContext<BasketCheckoutEvent> context)
    {
        var command = _mapper.Map<CreateOrderCommand>(context.Message);
        var result = await _mediator.Send(command);
        _logger.Information($"BasketCheckoutEvent consumed successfully. Order is created with Id: {result.Data}");
    }
```

### Async flow (MassTransit worker)

```
RabbitMQ delivers message
  → MassTransit calls Consume() on worker thread pool
    → await _mediator.Send(command)
      → ValidationBehaviour (Task.WhenAll)
      → CreateOrderCommandHandler
        → await SaveChangeAsync()  → SQL Server
  → ACK message to RabbitMQ
```

---

## 4. Ordering MassTransit — consumer registration

```34:47:Services/Ordering/Ordering.API/Extensions/ServiceExtensions.cs
        services.AddMassTransit(config =>
        {
            config.AddConsumersFromNamespaceContaining<BasketCheckoutConsumer>();
            config.UsingRabbitMq((ctx, cfg) =>
            {
                cfg.Host(mqConnection);
                cfg.ConfigureEndpoints(ctx);
            });
        });
```

`ConfigureEndpoints` auto-creates queue + binds consumer — convention-based.

---

## Concurrency properties (interview gold)

| Property | How this flow achieves it |
|----------|---------------------------|
| **Decoupling** | Basket doesn't call Order HTTP API directly |
| **Temporal decoupling** | Checkout returns before order exists |
| **Load leveling** | RabbitMQ buffers spikes if Ordering is slow |
| **Parallel consumers** | Scale Ordering.API instances → multiple consumers process messages concurrently |
| **At-least-once delivery** | Must design idempotent handlers (this handler creates new order each time) |

---

## Async vs multi-threading here

You don't write `new Thread()` or `Task.Run()`. Instead:

- **Basket thread** publishes and exits quickly
- **RabbitMQ** holds the message
- **Ordering process** (possibly different machine/container) consumes on its thread pool

That's **distributed async concurrency**.

---

## Sequence diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Basket.API
    participant R as Redis
    participant Q as RabbitMQ
    participant O as Ordering.API
    participant DB as SQL Server

    C->>B: POST /checkout
    B->>R: await GetBasket
    B->>Q: await Publish(BasketCheckoutEvent)
    B->>R: await DeleteBasket
    B-->>C: 202 Accepted

    Note over C,DB: Client may continue — order creation happens later

    Q->>O: Deliver message
    O->>O: await MediatR Send
    O->>DB: await SaveChangesAsync
    O->>Q: ACK
```

---

## Comparison with synchronous saga

See [04-star-async-http-saga.md](./04-star-async-http-saga.md) — Saga blocks client until all HTTP steps finish.

**When to prefer events (this pattern):**

- Long-running downstream work
- Don't want checkout HTTP call to wait for Order DB
- Need retry/dead-letter at broker level

---

## Next

→ [04-star-async-http-saga.md](./04-star-async-http-saga.md)
