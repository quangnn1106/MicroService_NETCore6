# 02 — ★ Best Example: `Task.WhenAll` (Parallel Async)

**File:** `Services/Ordering/Ordering.Application/Common/Behaviours/ValidationBehaviour.cs`

This is the **strongest concurrency example** in the entire codebase — the only place that explicitly runs multiple async operations **in parallel**.

---

## Full source

```17:34:Services/Ordering/Ordering.Application/Common/Behaviours/ValidationBehaviour.cs
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken cancellationToken)
    {
        if (!_validators.Any()) return await next();

        var context = new ValidationContext<TRequest>(request);

        var validationResults = await Task.WhenAll(
            _validators.Select(v => v.ValidateAsync(context, cancellationToken)));

        var failures = validationResults
                .Where(r => r.Errors.Any())
                .SelectMany(r => r.Errors)
                .ToList();

        if (failures.Count != 0) throw new ValidationException(failures);

        return await next();
    }
```

---

## What problem does this solve?

`CreateOrderCommand` can have **multiple FluentValidation validators**. Running them **sequentially**:

```csharp
// Sequential — SLOWER
foreach (var v in _validators)
    await v.ValidateAsync(context, cancellationToken);
```

Running them **in parallel** with `Task.WhenAll`:

```csharp
// Parallel — FASTER when validators are independent
await Task.WhenAll(_validators.Select(v => v.ValidateAsync(context, cancellationToken)));
```

If 3 validators each take 10ms CPU/rules work, sequential ≈ 30ms; parallel ≈ 10ms (when work is independent).

---

## Line-by-line execution flow

```
MediatR sends CreateOrderCommand
  │
  ▼
ValidationBehaviour.Handle()
  │
  ├─► _validators.Any()? → if none, await next() immediately
  │
  ├─► new ValidationContext<TRequest>(request)
  │
  ├─► _validators.Select(v => v.ValidateAsync(...))
  │     Creates IEnumerable<Task<ValidationResult>>
  │     Tasks START immediately (hot tasks)
  │
  ├─► await Task.WhenAll(...)
  │     Waits until ALL validation tasks complete
  │     Returns ValidationResult[]
  │
  ├─► Aggregate failures → throw ValidationException if any
  │
  └─► await next()  → runs CreateOrderCommandHandler
```

---

## `Task.WhenAll` explained

```csharp
await Task.WhenAll(task1, task2, task3);
// OR
await Task.WhenAll(tasksEnumerable);
```

| Behavior | Detail |
|----------|--------|
| Starts all tasks | All `ValidateAsync` run concurrently |
| Waits for all | `await` completes when last one finishes |
| Failure | If one throws, `WhenAll` throws (AggregateException or first exception) |
| Return type | `Task<TResult[]>` when tasks are `Task<TResult>` |

---

## `CancellationToken cancellationToken`

Passed into every `ValidateAsync(context, cancellationToken)`.

**Purpose:** If HTTP client disconnects or request is cancelled, validators can stop early.

**Interview point:** Good async code propagates `CancellationToken` from ASP.NET Core → MediatR → downstream APIs. This behaviour does it correctly for validation.

---

## Where this sits in the MediatR pipeline

Registration order in `ConfigureServices.cs`:

```csharp
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(UnhandledExceptionBehaviour<,>));
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(PerformanceBehaviour<,>));
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(ValidationBehaviour<,>));
```

**Execution order (outer → inner):**

```
UnhandledExceptionBehaviour
  └── PerformanceBehaviour (Stopwatch)
        └── ValidationBehaviour  ← Task.WhenAll here
              └── CreateOrderCommandHandler
```

Each behaviour uses `await next()` — async **decorator chain**.

---

## Programming techniques used

| Technique | Example |
|-----------|---------|
| **Pipeline / Chain of Responsibility** | `IPipelineBehavior<TRequest,TResponse>` |
| **Parallel async** | `Task.WhenAll` |
| **LINQ Select** | One Task per validator |
| **Early exit** | `if (!_validators.Any()) return await next()` |
| **Fail fast** | Throw `ValidationException` before handler runs |

---

## When NOT to use `Task.WhenAll`

| Scenario | Why |
|----------|-----|
| Tasks depend on each other | Order matters — use sequential `await` |
| Shared mutable state without sync | Race conditions — not an issue here (validators read same `request`) |
| DbContext on same context | EF `DbContext` is **not thread-safe** — never parallel queries on one context |

---

## Interview answer template

> "In `ValidationBehaviour`, we run all FluentValidation validators concurrently with `Task.WhenAll` because they're independent read-only checks on the same command. This reduces latency before the handler runs. We pass `CancellationToken` through for cooperative cancellation."

---

## Next

→ [03-star-event-driven-checkout.md](./03-star-event-driven-checkout.md)
