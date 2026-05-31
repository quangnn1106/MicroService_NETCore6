# 06 — Include, Eager Loading, `params`, and `Aggregate`

## The Include overload pattern (appears twice)

Same pattern in `FindAll` and `FindByCondition`:

```csharp
items = includeProperties.Aggregate(items, 
    (current, includeProperty) => current.Include(includeProperty));
```

---

## Problem: N+1 queries (interview favorite)

**Scenario:** Load orders and their line items.

```csharp
// WITHOUT Include — lazy loading or manual load per order
var orders = await FindAll().ToListAsync();  // 1 query
foreach (var o in orders)
    var items = o.OrderItems;  // +1 query PER order → N+1 problem
```

**With Include (eager loading):**

```csharp
var orders = await FindAll(includeProperties: o => o.OrderItems).ToListAsync();
// Often 1 SQL with JOIN
```

`RepositoryQueryBase` lets callers pass navigation properties to load in **one round trip**.

---

## Built-in: EF Core `.Include()`

```csharp
current.Include(includeProperty)
```

| Parameter type | Why `Expression<Func<T, object>>` |
|----------------|-------------------------------------|
| `o => o.OrderItems` | Strongly typed — compiler checks property exists |
| Returns `object` | Navigations can be collections or references |

**EF translates** `Include` into SQL `JOIN` or multiple queries (split query in EF Core 5+ depending on configuration).

---

## Programming technique: `params` array

```csharp
params Expression<Func<T, object>>[] includeProperties
```

**Caller can pass zero or many includes:**

```csharp
FindAll(false);                                    // no includes
FindAll(false, o => o.Items);                      // one
FindAll(false, o => o.Items, o => o.Customer);     // two
```

Compiler converts each argument into an array — syntactic sugar for variable arguments.

---

## Programming technique: LINQ `Aggregate`

```csharp
includeProperties.Aggregate(items, (current, includeProperty) => current.Include(includeProperty));
```

**What `Aggregate` does:** Folds a collection into a single result.

```
Start: items = query with Where/FindAll
Step 1: items = items.Include(o => o.OrderItems)
Step 2: items = items.Include(o => o.Customer)
Result: one IQueryable with both includes chained
```

**Equivalent imperative loop:**

```csharp
foreach (var includeProperty in includeProperties)
{
    items = items.Include(includeProperty);
}
```

**Why `Aggregate`?** Functional one-liner; same behavior as loop. Common in fluent API style.

### Visual flow

```
items ──Include(nav1)──► items' ──Include(nav2)──► items'' ──► return
```

---

## Method invocation: overload calls simpler overload

```csharp
public IQueryable<T> FindByCondition(..., params ... includeProperties)
{
    var items = FindByCondition(expression, trackChanges);  // ← calls 2-param overload
    items = includeProperties.Aggregate(...);
    return items;
}
```

**Techniques used:**

1. **Overload chaining** — DRY; filtering logic in one place
2. **Composition** — build query in stages

---

## `GetByIdAsync` with includes

```csharp
await FindByCondition(x => x.Id.Equals(id), trackChanges: false, includeProperties)
    .FirstOrDefaultAsync();
```

Forces `trackChanges: false` explicitly — read by ID with related data, no tracking.

---

## Limitations to mention in interviews

| Topic | Detail |
|-------|--------|
| **ThenInclude** | This base only supports top-level `Include`. Nested (`Include(o => o.Items).ThenInclude(i => i.Product)`) needs extra methods or direct `IQueryable` in concrete repo |
| **Cartesian explosion** | Many collection includes → huge JOINs; EF may use split queries |
| **Over-fetching** | Loading navigations you don't need wastes bandwidth |

---

## Next

→ [07-ef-core-built-in-methods.md](./07-ef-core-built-in-methods.md)
