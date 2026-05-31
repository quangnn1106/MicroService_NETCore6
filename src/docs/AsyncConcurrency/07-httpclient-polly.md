# 07 — HttpClient + Polly Async Resilience

**File:** `BuildingBlocks/Infrastructure/Policies/HttpClientRetryPolicy.cs`  
**Usage:** `Saga.Orchestrator/Extensions/ServiceExtensions.cs`

---

## Why Polly with async HttpClient?

Microservice HTTP calls fail transiently (network blips, 503, timeouts). Polly wraps calls with **`IAsyncPolicy<HttpResponseMessage>`** — retries and circuit breaks **asynchronously**.

---

## Policy types in this repo

| Extension method | Polly API | Behavior |
|------------------|-----------|----------|
| `UseImmediateHttpRetryPolicy` | `RetryAsync` | Immediate retry, no delay |
| `UseLinearHttpRetryPolicy` | `WaitAndRetryAsync` | Fixed 3s between retries |
| `UseExponentialHttpRetryPolicy` | `WaitAndRetryAsync` | 2^attempt seconds backoff |
| `UseCircuitBreakerPolicy` | `CircuitBreakerAsync` | Open circuit after N failures |
| `ConfigureTimeoutPolicy` | `Policy.TimeoutAsync` | 5s timeout → `TimeoutRejectedException` |

---

## Example: exponential retry (Inventory client)

```csharp
return HttpPolicyExtensions
    .HandleTransientHttpError()
    .WaitAndRetryAsync(retryCount, retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)),
        (exception, retryCount, context) => { Log.Error(...); });
```

### What happens on `await PostAsJsonAsync` failure

```
Attempt 1 → 503 Service Unavailable
  await Task.Delay(2 seconds)   // async wait — thread released
Attempt 2 → 503
  await Task.Delay(4 seconds)
Attempt 3 → 200 OK → success
```

**Key:** `WaitAndRetryAsync` uses **async delays**, not `Thread.Sleep`.

---

## Circuit breaker

```csharp
.CircuitBreakerAsync(eventAllowedBeforeBreaking: 3, durationOfBreak: TimeSpan.FromSeconds(30));
```

After 3 consecutive failures → circuit **open** for 30s → fast-fail without hammering downstream service.

**Concurrency benefit:** Protects Inventory/Order APIs under cascade failure.

---

## Timeout + retry composition

```csharp
.UseImmediateHttpRetryPolicy()
.UseCircuitBreakerPolicy()
.ConfigureTimeoutPolicy();  // 5 seconds
```

Timeout throws `TimeoutRejectedException` — caught by retry policy (see `.Or<TimeoutRejectedException>()`).

---

## Saga client configuration map

| HttpClient | Retry policy |
|------------|--------------|
| Basket API | Immediate + CircuitBreaker + Timeout |
| Order API | Linear (3s wait) |
| Inventory API | Exponential backoff |

---

## Interview talking points

1. **IAsyncPolicy** integrates with HttpClient's async pipeline via `AddPolicyHandler`
2. Retries must be **idempotent** for POST — creating duplicate orders on retry is a design risk (this saga should use idempotency keys in production)
3. Polly ≠ multi-threading — it's async resilience

---

## Next

→ [08-sequential-grpc-basket.md](./08-sequential-grpc-basket.md)
