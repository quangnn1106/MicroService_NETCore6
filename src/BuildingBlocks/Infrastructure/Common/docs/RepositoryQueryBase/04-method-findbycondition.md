# 04 — Method Deep Dive: `FindByCondition`

## Source code

```csharp
public IQueryable<T> FindByCondition(Expression<Func<T, bool>> expression, bool trackChanges = false)
{
    return !trackChanges 
        ? _dbContext.Set<T>().Where(expression).AsNoTracking() 
        : _dbContext.Set<T>().Where(expression);
}

public IQueryable<T> FindByCondition(
    Expression<Func<T, bool>> expression, 
    bool trackChanges = false, 
    params Expression<Func<T, object>>[] includeProperties)
{
    var items = FindByCondition(expression, trackChanges);
    items = includeProperties.Aggregate(items, 
        (current, includeProperty) => current.Include(includeProperty));
    return items;
}
```

This is the **most used** method in concrete repositories.

---

## `Expression<Func<T, bool>>` — the heart of EF filtering

### What is it?

A **lambda stored as a data structure** (expression tree), not just a compiled delegate.

```csharp
// This is Expression<Func<Customer, bool>>:
x => x.UserName.Equals(username)

// Broken down:
//   x        → parameter (Customer)
//   =>       → lambda
//   x.UserName.Equals(username) → body (bool)
```

### `Func<T, bool>` vs `Expression<Func<T, bool>>`

| | `Func<T, bool>` | `Expression<Func<T, bool>>` |
|--|-----------------|------------------------------|
| **What it is** | Compiled C# method | Tree describing the logic |
| **EF Core can translate to SQL?** | **No** (usually) | **Yes** |
| **Runs where** | In-memory on CLR | Translated → SQL `WHERE` |

**Interview line:** EF Core needs an **expression tree** to inspect `.Where()` and generate `WHERE UserName = @p0`, not pull all rows into memory.

---

## Built-in method: LINQ `Where`

```csharp
_dbContext.Set<T>().Where(expression)
```

Adds a filter to the `IQueryable` pipeline.

**Real call** (`CustomerRepository.cs`):

```csharp
public Task<Entities.Customer> GetCustomerByUsernameAsync(string username) =>
    FindByCondition(x => x.UserName.Equals(username)).SingleOrDefaultAsync();
```

### Execution flow

```
1. GetCustomerByUsernameAsync("john")
2. FindByCondition(x => x.UserName.Equals("john"))
   → IQueryable<Customer> with Where clause attached
3. .SingleOrDefaultAsync()
   → EF generates: SELECT ... FROM Customers WHERE UserName = @username LIMIT 2
   → Returns one Customer or null
```

**Note:** `SingleOrDefaultAsync` throws if **more than one** row matches. `FirstOrDefaultAsync` (used in `GetByIdAsync`) returns first match without that strict check.

---

## Order of operations: `Where` then `AsNoTracking`

```csharp
_dbContext.Set<T>().Where(expression).AsNoTracking()
```

Pipeline:

```
DbSet<T>
  → .Where(expression)     // filter in SQL
  → .AsNoTracking()        // hint: don't track results
```

Both are part of the same `IQueryable` chain → **one SQL query** with `WHERE`, not filter-in-memory.

---

## Method overloading — two `FindByCondition` signatures

| Overload | Parameters | Behavior |
|----------|------------|----------|
| #1 | `expression`, `trackChanges` | Filter only |
| #2 | + `includeProperties...` | Filter + eager load navigations |

Overload #2 **delegates to #1** first:

```csharp
var items = FindByCondition(expression, trackChanges);  // reuse logic
```

**Programming technique:** **Layered overloads** — simple method does core work; advanced overload adds features without duplicating `Where` + `AsNoTracking` logic.

---

## Real usage — `OrderRepository`

```csharp
public async Task<IEnumerable<Order>> GetOrdersByUserName(string userName)
{
    return await FindByCondition(x => x.UserName.Equals(userName)).ToListAsync();
}
```

| Step | What happens |
|------|----------------|
| 1 | `FindByCondition` builds query |
| 2 | `.ToListAsync()` executes SQL |
| 3 | Returns `List<Order>` as `IEnumerable<Order>` |

---

## Closure capture: `username` in lambda

```csharp
FindByCondition(x => x.UserName.Equals(username))
```

`username` is captured from the outer method scope. EF translates it to a **SQL parameter** (`@username`), not string concatenation in SQL → helps prevent SQL injection when using parameterized queries.

---

## Common interview traps

**Trap 1: Using `.ToList()` before `.Where()`**

```csharp
// BAD — loads entire table into memory
_dbContext.Set<T>().ToList().Where(x => x.UserName == name);

// GOOD — filter in SQL
_dbContext.Set<T>().Where(x => x.UserName == name).ToListAsync();
```

**Trap 2: Non-translatable expressions**

```csharp
// May fail at runtime — EF cannot translate arbitrary C# methods
FindByCondition(x => MyHelper.IsValid(x.UserName))
```

**Trap 3: Assuming query ran**

```csharp
var q = FindByCondition(x => x.Id > 1);  // no DB call yet
// ... later ...
await q.ToListAsync();  // DB call here
```

---

## Next

→ [05-method-getbyid-async.md](./05-method-getbyid-async.md)
