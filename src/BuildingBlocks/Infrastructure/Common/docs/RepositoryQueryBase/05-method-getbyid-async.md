# 05 — Method Deep Dive: `GetByIdAsync`

## Source code

```csharp
public async Task<T?> GetByIdAsync(K id) =>
    await FindByCondition(x => x.Id.Equals(id)).FirstOrDefaultAsync();

public async Task<T?> GetByIdAsync(K id, params Expression<Func<T, object>>[] includeProperties) =>
    await FindByCondition(x => x.Id.Equals(id), trackChanges: false, includeProperties)
        .FirstOrDefaultAsync();
```

---

## Purpose

Primary-key lookup — the most common read operation in CRUD APIs.

**Design choice:** Implemented **via `FindByCondition`**, not `_dbContext.Set<T>().FindAsync(id)`.

| Approach | Pros | Cons |
|----------|------|------|
| **`FindByCondition` + `FirstOrDefaultAsync`** (this code) | Consistent pipeline; supports `Include` overload; always `AsNoTracking` on simple overload | Slightly different from `Find()` tracking behavior |
| **`DbSet.FindAsync(id)`** | Uses identity map / key cache | Harder to add `Include`; tracking by default |

---

## Return type: `Task<T?>`

| Part | Meaning |
|------|---------|
| `Task<>` | Asynchronous operation — thread not blocked during I/O |
| `T?` | Nullable reference type (C# 8+) — entity may **not exist** |

```csharp
var order = await repo.GetByIdAsync(999L);
if (order is null)
    return NotFound();
```

---

## `async` / `await` flow

```csharp
public async Task<T?> GetByIdAsync(K id) =>
    await FindByCondition(x => x.Id.Equals(id)).FirstOrDefaultAsync();
```

### Step-by-step runtime flow

```
Caller: await GetByIdAsync(42)
  │
  ├─► FindByCondition(x => x.Id.Equals(42))
  │     └─► IQueryable<T> (not executed)
  │
  ├─► .FirstOrDefaultAsync()
  │     └─► EF Core opens connection, runs SQL:
  │           SELECT TOP(1) * FROM Orders WHERE Id = @id
  │     └─► Returns Task<T?>
  │
  └─► await completes → T? returned to caller
```

**While awaiting:** ASP.NET Core thread can serve other requests (I/O-bound, not CPU-bound).

---

## Built-in: `FirstOrDefaultAsync()`

| Method | Behavior if 0 rows | Behavior if 2+ rows |
|--------|-------------------|---------------------|
| `FirstOrDefaultAsync()` | Returns `null` | Returns **first** row |
| `SingleOrDefaultAsync()` | Returns `null` | **Throws** exception |

For primary key lookup, `FirstOrDefaultAsync` is correct — IDs should be unique; if duplicate IDs exist, that's a data integrity bug.

---

## Lambda: `x => x.Id.Equals(id)`

Uses **`EntityBase<K>.Id`** from generic constraint:

```csharp
where T : EntityBase<K>  // guarantees T has Id of type K
```

`.Equals(id)` works for `int`, `long`, `Guid`, etc.

Equivalent SQL concept: `WHERE Id = @id`

---

## Overload with includes

```csharp
public async Task<T?> GetByIdAsync(K id, params Expression<Func<T, object>>[] includeProperties)
```

**Example usage (conceptual):**

```csharp
var order = await orderRepo.GetByIdAsync(
    orderId,
    o => o.OrderItems,      // navigation 1
    o => o.ShippingAddress  // navigation 2
);
```

**Invocation chain:**

```
GetByIdAsync(id, include1, include2)
  → FindByCondition(x => x.Id.Equals(id), false, include1, include2)
      → FindByCondition(expression, false)  // base filter
      → Aggregate + Include for each navigation
  → FirstOrDefaultAsync()
  → SQL with JOINs for included tables
```

---

## Expression-bodied async method

Both overloads use `=>` with `await` — valid in C#:

```csharp
public async Task<T?> GetByIdAsync(K id) =>
    await FindByCondition(...).FirstOrDefaultAsync();
```

Compiler generates async state machine same as multi-line `{ return await ...; }`.

---

## Comparison with `RepositoryBaseAsync.UpdateAsync`

Update path uses **`Find()`** (synchronous, tracked):

```csharp
T exist = _dbContext.Set<T>().Find(entity.Id);  // tracked entity for update
_dbContext.Entry(exist).CurrentValues.SetValues(entity);
```

**Read path** (`GetByIdAsync`): no tracking, async, composable.  
**Write path** (`UpdateAsync`): needs tracked entity. Clear separation of concerns.

---

## Interview questions

**Q: When does the database get queried?**  
A: At `FirstOrDefaultAsync()`, not at `GetByIdAsync` entry or `FindByCondition`.

**Q: Why `Task<T?>` instead of `Task<T>`?**  
A: Missing ID is valid — return `null` instead of throwing (caller decides 404 vs error).

**Q: async all the way down?**  
A: Yes — from controller/handler → repository → EF async ADO.NET → database. Avoid `.Result` or `.Wait()` (deadlock risk in ASP.NET).

---

## Next

→ [06-include-eager-loading.md](./06-include-eager-loading.md)
