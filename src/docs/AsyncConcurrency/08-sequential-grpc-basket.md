# 08 — Sequential gRPC Calls in Basket (and how to improve)

**Files:**
- `Services/Basket.API/Controllers/BasketsController.cs`
- `Services/Basket.API/GrpcServices/StockItemGrpcService.cs`
- `Services/Inventory/Inventory.Grpc/Services/InventoryService.cs`

---

## Current code — sequential await in loop

```43:47:Services/Basket.API/Controllers/BasketsController.cs
            foreach (var item in cart.Items)
            {
                var stock = await _stockItemGrpcService.GetStock(item.ItemNo);
                item.SetAvailableQuantity(stock.Quantity);
            }
```

### Flow for cart with 5 items

```
await GetStock(item1)  → Inventory.Grpc → MongoDB  (~20ms)
await GetStock(item2)  → (~20ms)
await GetStock(item3)  → (~20ms)
await GetStock(item4)  → (~20ms)
await GetStock(item5)  → (~20ms)
Total ≈ 100ms sequential
```

Each `await` is **correct async** — thread not blocked — but calls run **one after another**.

---

## gRPC client async

```14:20:Services/Basket.API/GrpcServices/StockItemGrpcService.cs
    public async Task<StockModel> GetStock(string itemNo)
    {
        var stockItemRequest = new GetStockRequest { ItemNo = itemNo };
        return await _stockProtoService.GetStockAsync(stockItemRequest);
    }
```

`GetStockAsync` — generated gRPC client async method (HTTP/2 under the hood).

---

## gRPC server async

```19:31:Services/Inventory/Inventory.Grpc/Services/InventoryService.cs
    public override async Task<StockModel> GetStock(GetStockRequest request, ServerCallContext context)
    {
        var stockQuantity = await _inventoryRepository.GetStockQuantity(request.ItemNo);
        return new StockModel { Quantity = stockQuantity };
    }
```

Server handles many concurrent gRPC calls on thread pool — **concurrency at server level**, sequential at this controller loop.

---

## Improvement: parallel stock lookups

If items are independent (they are):

```csharp
var stockTasks = cart.Items.Select(async item =>
{
    var stock = await _stockItemGrpcService.GetStock(item.ItemNo);
    item.SetAvailableQuantity(stock.Quantity);
});
await Task.WhenAll(stockTasks);
```

**Caution:** Mutating `item` in parallel is OK here — each `item` is different object. Don't parallelize mutations on **same** object.

**Alternative:** Batch RPC (single proto with repeated item numbers) — best for production.

---

## After gRPC — more async I/O

```csharp
await _basketRepository.UpdateBasketAsync(cart, options);
```

Inside repository — Redis + Hangfire HTTP:

```csharp
await DeleteReminderCheckoutOrder(...);
await _redisCacheService.SetStringAsync(...);
await TriggerSendEmailReminderCheckoutOrder(...);  // HTTP to Hangfire.API
return await GetBasketByUserNameAsync(...);
```

**Multi-service async chain** in one user action — all sequential `await`.

---

## BasketRepository — fire-and-forget email errors

```csharp
try
{
    await TriggerSendEmailReminderCheckoutOrder(cart);
}
catch (Exception ex)
{
    _logger.Error($"UpdateBasket: {ex.Message}");
}
```

Email scheduling failure **doesn't fail** cart update — async side effect isolated.

---

## Next

→ [09-anti-patterns.md](./09-anti-patterns.md)
