# 04 — ★ Best Example: Proper Async HTTP Saga

**Files:**
- `Saga.Orchestrator/Services/CheckoutService.cs` — **correct** async orchestration
- `Saga.Orchestrator/HttpRepository/OrderHttpRepository.cs` — HttpClient async APIs
- `Saga.Orchestrator/OrderManager/SagaOrderManager.cs` — **wrong** (compare in [09-anti-patterns.md](./09-anti-patterns.md))

---

## Why `CheckoutService` is the model to follow

```32:83:Saga.Orchestrator/Saga.Orchestrator/Services/CheckoutService.cs
    public async Task<bool> CheckoutOrderAsync(string userName, BasketCheckoutDto basketCheckout)
    {
        var cart = await _basketHttpRepository.GetBasketAsync(userName);
        if (cart == null) return false;

        var order = _mapper.Map<CreateOrderDto>(basketCheckout);
        order.TotalPrice = cart.TotalPrice;
        var orderId = await _orderHttpRepository.CreateOrderAsync(order);
        if (orderId < 0) return false;

        var addedOrder = await _orderHttpRepository.GetOrderAsync(orderId);
        // ...
        try
        {
            foreach (var item in cart.Items)
            {
                var documentNo = await _inventoryHttpRepository.CreateSalesItemAsync(saleOrder);
                inventoryDocumentNos.Add(documentNo);
            }
            result = await _basketHttpRepository.DeleteBasketAsync(userName);
        }
        catch (Exception e)
        {
            RollbackCheckoutOrder(userName, orderId, inventoryDocumentNos);
            result = false;
        }
        return result;
    }
```

Every remote call uses **`await`** — thread is not blocked during network I/O.

---

## HttpRepository — async HttpClient

```17:36:Saga.Orchestrator/Saga.Orchestrator/HttpRepository/OrderHttpRepository.cs
    public async Task<long> CreateOrderAsync(CreateOrderDto order)
    {
        var response = await _client.PostAsJsonAsync("orders", order);
        if (!response.EnsureSuccessStatusCode().IsSuccessStatusCode) return -1;

        var orderId = await response.ReadContentAs<ApiSuccessResult<long>>();
        return orderId.Data;
    }

    public async Task<OrderDto> GetOrderAsync(long id)
    {
        var order = await _client.GetFromJsonAsync<ApiSuccessResult<OrderDto>>($"orders/{id}");
        return order.Data;
    }
```

| Method | Built-in API | I/O |
|--------|--------------|-----|
| Create | `PostAsJsonAsync` | HTTP POST + serialize body |
| Read | `GetFromJsonAsync` | HTTP GET + deserialize JSON |
| Delete | `DeleteAsync` | HTTP DELETE |

---

## Sequential async chain (orchestration)

```
await GetBasketAsync          ──► Basket API :5004
await CreateOrderAsync        ──► Order API :5005
await GetOrderAsync           ──► Order API
await CreateSalesItemAsync    ──► Inventory API :5006  (per item, sequential)
await DeleteBasketAsync       ──► Basket API
```

**Sequential by design:** Each step needs data from the previous (orderId, documentNo). Cannot parallelize the main chain without changing business logic.

**Possible parallelization:** Inventory sales for **independent** line items could use `Task.WhenAll` — not done in this code (simpler error handling sequentially).

---

## HttpClient registration + Polly (async policies)

From `Saga.Orchestrator/Extensions/ServiceExtensions.cs`:

```csharp
services.AddHttpClient<IOrderHttpRepository, OrderHttpRepository>("OrderAPI", ...)
    .AddHttpMessageHandler<LoggingDelegatingHandler>()
    .UseLinearHttpRetryPolicy();
```

When `await _client.PostAsJsonAsync` fails transiently, Polly's **`WaitAndRetryAsync`** retries with delays **without blocking a thread** (async delay).

Details: [07-httpclient-polly.md](./07-httpclient-polly.md)

---

## `LoggingDelegatingHandler` — async pipeline

```16:35:BuildingBlocks/Common.Logging/LoggingDelegatingHandler.cs
    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
    {
        _logger.LogInformation("Sending request to {Url}...", request.RequestUri);
        var response = await base.SendAsync(request, cancellationToken);
        // log response...
        return response;
    }
```

**DelegatingHandler** pattern: wraps HttpClient pipeline. `await base.SendAsync` = actual HTTP call. Runs for every Saga HTTP request.

---

## Execution timeline (one checkout request)

```
T=0ms    Saga controller receives POST
T=1ms    await GetBasketAsync starts
T=50ms   Basket responds, await CreateOrderAsync starts
T=120ms  Order created, await GetOrderAsync starts
T=180ms  Order fetched, loop inventory sales...
T=400ms  await DeleteBasketAsync
T=450ms  return true to client
```

Thread pool threads are reused during waits — high concurrency under many simultaneous checkouts.

---

## vs `SagaOrderManager` (same steps, wrong async)

`SagaOrderManager.CreateOrder` is **synchronous** and uses `.Result`:

```csharp
cart = _basketHttpRepository.GetBasketAsync(input.UserName).Result;  // BLOCKS
```

Same HTTP calls, **opposite async style** — see [09-anti-patterns.md](./09-anti-patterns.md).

**Interview line:** "`CheckoutService` demonstrates async orchestration; `SagaOrderManager` shows what happens when Stateless callbacks force sync blocking — deadlock risk under ASP.NET."

---

## Next

→ [05-mediatr-pipeline.md](./05-mediatr-pipeline.md)
