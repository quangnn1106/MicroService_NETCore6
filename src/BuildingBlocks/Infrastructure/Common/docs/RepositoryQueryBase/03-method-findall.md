# 03 — Method Deep Dive: `FindAll`

## Source code

```csharp
public IQueryable<T> FindAll(bool trackChanges = false) =>
    !trackChanges ? _dbContext.Set<T>().AsNoTracking() : _dbContext.Set<T>();
```

---

## Method signature breakdown

| Part | Meaning |
|------|---------|
| `public` | Callable from derived repos and tests |
| `IQueryable<T>` | **Deferred** query — not executed until terminal operator (`ToListAsync`, `FirstOrDefaultAsync`, etc.) |
| `FindAll` | Returns all rows of entity `T` (filter added later by caller) |
| `bool trackChanges = false` | Optional parameter; default = **no tracking** (read-optimized) |

---

## Built-in method: `_dbContext.Set<T>()`

EF Core generic access to a `DbSet` without a typed property on the context.

```csharp
// Equivalent to:
_dbContext.Customers   // if CustomerContext has DbSet<Customer> Customers

// Generic form works for ANY entity registered in the model:
_dbContext.Set<Customer>()
_dbContext.Set<Order>()
```

**Why `Set<T>()` in a base class?**

The base class does not know whether the context exposes `Customers`, `Orders`, or `Products` — `Set<T>()` works for all mapped entities.

---

## Built-in method: `AsNoTracking()`

```csharp
_dbContext.Set<T>().AsNoTracking()
```

| With tracking (default) | With `AsNoTracking()` |
|-------------------------|------------------------|
| EF **Change Tracker** watches entities | Entities are **detached** |
| Good for updates/deletes | Good for **read-only** queries |
| More memory per entity | Less memory, faster |
| `SaveChanges` can persist changes | Changes are **ignored** on save |

**Default `trackChanges = false`** → repository favors read performance (correct for query base).

### When caller passes `trackChanges: true`

```csharp
FindAll(trackChanges: true)
// → _dbContext.Set<T>()  — NO AsNoTracking()
```

Use when you will **modify** entities and call `SaveChanges` in the same context (rare in this query-only base; writes use `RepositoryBaseAsync`).

---

## Expression-bodied member (`=>`)

```csharp
public IQueryable<T> FindAll(bool trackChanges = false) =>
    !trackChanges ? _dbContext.Set<T>().AsNoTracking() : _dbContext.Set<T>();
```

Shorthand for a method with **single expression** return. Equivalent to:

```csharp
public IQueryable<T> FindAll(bool trackChanges = false)
{
    if (!trackChanges)
        return _dbContext.Set<T>().AsNoTracking();
    else
        return _dbContext.Set<T>();
}
```

---

## `IQueryable<T>` — deferred execution (critical for interviews)

```csharp
var query = FindAll();           // NO SQL yet — builds expression tree
var query2 = query.Where(x => x.Id > 5);  // STILL no SQL
var list = await query2.ToListAsync();    // NOW EF sends SQL to database
```

**Flow:**

```
FindAll()
  → returns IQueryable<T> (in-memory query description)
    → caller adds .Where(), .OrderBy(), .Skip(), .Take()
      → terminal async method (.ToListAsync())
        → EF Core builds SQL
          → database executes
            → materialized List<T>
```

**Benefit:** Repository returns composable queries; filtering/paging stays in the concrete repo or handler without duplicating base logic.

---

## Overload with `Include` (preview)

```csharp
public IQueryable<T> FindAll(bool trackChanges = false, 
    params Expression<Func<T, object>>[] includeProperties)
{
    var items = FindAll(trackChanges);  // calls simpler overload — method chaining
    items = includeProperties.Aggregate(items, 
        (current, includeProperty) => current.Include(includeProperty));
    return items;
}
```

**Method invocation flow:**

1. Call `FindAll(trackChanges)` — **same class, simpler overload** (C# overload resolution)
2. Start with base `IQueryable<T>`
3. For each navigation property in `includeProperties`, call EF's `.Include()`
4. Return enriched query

Details: [06-include-eager-loading.md](./06-include-eager-loading.md)

---

## Real usage example

From `OrderRepository`:

```csharp
// Implicitly could do:
await FindAll().Where(o => o.Status == "Pending").ToListAsync();

// Customer repo uses FindByCondition instead (filter first):
FindByCondition(x => x.UserName.Equals(username)).SingleOrDefaultAsync();
```

`FindAll()` alone is rarely called directly — it's the **root** of query composition.

---

## Interview questions

**Q: Does `FindAll()` hit the database immediately?**  
A: **No.** It returns `IQueryable<T>`. Execution happens at `ToListAsync()`, `CountAsync()`, `FirstOrDefaultAsync()`, etc.

**Q: Why default `trackChanges` to `false`?**  
A: This is a **query/read** repository. Most reads don't need change tracking; `AsNoTracking()` reduces overhead.

**Q: Difference between `IQueryable` and `IEnumerable` here?**  
A: `IQueryable` builds an **expression tree** EF translates to SQL. `IEnumerable` often means data is already in memory (or LINQ-to-Objects).

---

## Next

→ [04-method-findbycondition.md](./04-method-findbycondition.md)
