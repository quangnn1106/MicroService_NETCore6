# 09 — Interview Cheatsheet: RepositoryQueryBase

Last-minute review before your interview.

---

## 30-second pitch

> "`RepositoryQueryBase` is a generic read-side repository for EF Core. It injects a `DbContext`, exposes composable `IQueryable` methods with optional `AsNoTracking`, filters via expression trees that translate to SQL, and supports eager loading through `Include`. Write operations live in `RepositoryBaseAsync`, which inherits this class."

---

## Top 15 questions & answers

### 1. What design pattern is this?

**Repository Pattern** — abstracts data access behind an interface. **Generic Repository** variant — one base for all entities.

### 2. Why generic `<T, K, TContext>`?

- `T` = entity type  
- `K` = primary key type  
- `TContext` = service-specific DbContext  

Compile-time safety + reuse across microservices with different databases.

### 3. What does `where T : EntityBase<K>` enforce?

Every entity has `Id` of type `K` — required for `GetByIdAsync`.

### 4. Why return `IQueryable<T>` instead of `List<T>`?

**Deferred execution** — caller adds filters/paging; one SQL query; no loading entire tables.

### 5. When does EF hit the database?

At **terminal async operators**: `ToListAsync`, `FirstOrDefaultAsync`, `CountAsync`, etc. — not at `FindAll` / `FindByCondition`.

### 6. What is `AsNoTracking()`?

Disables change tracking for read-only queries → less memory, faster. Default in this class (`trackChanges = false`).

### 7. When would you use `trackChanges: true`?

When you need EF to track entities for update in the same `DbContext` without re-fetching. Rare for this query-only base.

### 8. `Expression<Func<T, bool>>` vs `Func<T, bool>`?

Expression = tree EF translates to SQL. Func = compiled delegate — usually LINQ-to-Objects, not EF SQL.

### 9. What is method overloading used for here?

Simple `FindByCondition(expr)` vs extended version with `Include` — second calls first, then adds includes.

### 10. What does `Aggregate` do in Include overload?

Chains multiple `.Include()` calls from `params` array into one query pipeline.

### 11. N+1 problem and how Include helps?

Loading parent then each child separately = 1+N queries. `Include` eager-loads in fewer round trips.

### 12. Difference `FirstOrDefaultAsync` vs `SingleOrDefaultAsync`?

`SingleOrDefault` throws if multiple matches. PK lookup uses `FirstOrDefault`; unique business keys (username) often use `SingleOrDefault`.

### 13. How does this relate to CQRS?

Query base = read model access. `RepositoryBaseAsync` = commands (Create/Update/Delete). Lightweight CQRS split.

### 14. Repository pattern criticisms (show balanced thinking)

| Pro | Con |
|-----|-----|
| Testability, DRY, consistent API | Can leak `IQueryable` to application layer |
| Hides EF details | Abstraction over abstraction if too thin |
| Good for CRUD microservices | Not ideal for complex queries (may need specifications or direct SQL) |

### 15. Why not use `DbSet.FindAsync(id)` in `GetByIdAsync`?

Current design keeps one pipeline (`FindByCondition` + optional Include + no tracking). `FindAsync` is tracked and harder to compose with Include overload.

---

## Code recall (memorize structure)

```csharp
public class RepositoryQueryBase<T, K, TContext> : IRepositoryQueryBase<T, K, TContext>
    where T : EntityBase<K>
    where TContext : DbContext
{
    private readonly TContext _dbContext;

    public RepositoryQueryBase(TContext dbContext)
    {
        _dbContext = dbContext ?? throw new ArgumentNullException(nameof(dbContext));
    }

    // FindAll → Set<T>() [+ AsNoTracking]
    // FindByCondition → Set<T>().Where(expr) [+ AsNoTracking]
    // Both have Include overloads using Aggregate
    // GetByIdAsync → FindByCondition(Id) + FirstOrDefaultAsync
}
```

---

## Real examples to cite

```csharp
// Customer.API — query-only repository
CustomerRepository : RepositoryQueryBase<Customer, int, CustomerContext>
GetCustomerByUsernameAsync → FindByCondition(...).SingleOrDefaultAsync()

// Ordering — full repository
OrderRepository : RepositoryBaseAsync<Order, long, OrderContext>
GetOrdersByUserName → FindByCondition(...).ToListAsync()
CreateOrderAsync → CreateAsync (from base write class)
```

---

## Red flags interviewers listen for

| Weak answer | Strong answer |
|-------------|---------------|
| "It runs SQL immediately" | "It returns IQueryable; SQL runs at ToListAsync/FirstOrDefaultAsync" |
| "Repository replaces DbContext entirely" | "It wraps DbContext for consistent read patterns; UoW handles SaveChanges" |
| "Always use tracking" | "Default no tracking for reads; tracking for updates in write repository" |
| "Func and Expression are the same" | "EF needs Expression trees for SQL translation" |

---

## Optional advanced topics (if they go deeper)

- **Specification pattern** — alternative to exposing `IQueryable` to handlers  
- **Ardalis Specification** / **Clean Architecture** — repository at infrastructure edge  
- **Split queries** in EF Core 5+ for multiple collection includes  
- **Compiled queries** for hot paths  
- **DbContext pooling** for performance at scale  

---

## Study checklist tonight

- [ ] Read [README](./README.md) + this cheatsheet  
- [ ] Trace Flow 1 in [08-execution-flow-walkthroughs.md](./08-execution-flow-walkthroughs.md) aloud  
- [ ] Explain `Expression<Func<T,bool>>` without notes  
- [ ] Draw inheritance: `RepositoryQueryBase` → `RepositoryBaseAsync`  
- [ ] Open `CustomerRepository.cs` and `OrderRepository.cs` in IDE and follow one call  

Good luck tomorrow.
