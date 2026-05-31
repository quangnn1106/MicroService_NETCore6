# 08 — End-to-End Execution Flow Walkthroughs

Three real scenarios from this codebase with step-by-step invocation.

---

## Flow 1: Get customer by username (read-only repo)

**File:** `Customer.API/Repositories/CustomerRepository.cs`

```csharp
public Task<Entities.Customer> GetCustomerByUsernameAsync(string username) =>
    FindByCondition(x => x.UserName.Equals(username)).SingleOrDefaultAsync();
```

### Sequence diagram

```
Client HTTP GET /api/customers/john
    │
    ▼
CustomersController
    │
    ▼
ICustomerRepository.GetCustomerByUsernameAsync("john")
    │
    ▼
CustomerRepository (derived class)
    │
    ├─► RepositoryQueryBase.FindByCondition(lambda, trackChanges:false)
    │       │
    │       ├─► _dbContext.Set<Customer>()          // DbSet
    │       ├─► .Where(lambda)                      // WHERE UserName = @p0
    │       └─► .AsNoTracking()                     // no tracker
    │       │
    │       └── returns IQueryable<Customer>        // NOT executed yet
    │
    ├─► .SingleOrDefaultAsync()
    │       │
    │       ├─► EF opens PostgreSQL connection
    │       ├─► Executes parameterized SQL
    │       └─► Maps row → Customer entity
    │
    └── returns Task<Customer> to controller
```

### SQL (conceptual)

```sql
SELECT c."Id", c."UserName", ...
FROM "Customers" AS c
WHERE c."UserName" = @username
LIMIT 2;  -- SingleOrDefault checks for duplicates
```

---

## Flow 2: Get orders by username (inherits query + write base)

**File:** `Ordering.Infrastructure/Repositories/OrderRepository.cs`

```csharp
public async Task<IEnumerable<Order>> GetOrdersByUserName(string userName)
{
    return await FindByCondition(x => x.UserName.Equals(userName)).ToListAsync();
}
```

### Differences from Flow 1

| Aspect | Flow 1 | Flow 2 |
|--------|--------|--------|
| Base class | `RepositoryQueryBase` only | `RepositoryBaseAsync` → still uses inherited `FindByCondition` |
| Terminal op | `SingleOrDefaultAsync` | `ToListAsync` |
| Return | One or null | Collection |
| Database | PostgreSQL | SQL Server |

### Inheritance chain at runtime

```
OrderRepository instance
  IS-A RepositoryBaseAsync<Order, long, OrderContext>
  IS-A RepositoryQueryBase<Order, long, OrderContext>  ← FindByCondition defined here
```

**Method lookup:** `FindByCondition` resolved on `RepositoryQueryBase` — no override in derived class.

---

## Flow 3: Get by ID (async primary key)

```csharp
await GetByIdAsync(orderId);
```

### Internal call stack

```
GetByIdAsync(1001L)
  └─► FindByCondition(x => x.Id.Equals(1001L))
        └─► Set<Order>().Where(...).AsNoTracking()
  └─► FirstOrDefaultAsync()
        └─► SQL: SELECT TOP(1) * FROM Orders WHERE Id = @id
```

If overload with includes:

```
GetByIdAsync(1001L, o => o.SomeNavigation)
  └─► FindByCondition(..., includeProperties)
        └─► FindByCondition(...)  // filter
        └─► Aggregate → Include(SomeNavigation)
  └─► FirstOrDefaultAsync()
        └─► SQL with JOIN on SomeNavigation table
```

---

## Flow 4: DI construction on first request

```
1. ASP.NET Core receives HTTP request
2. Creates scope (IServiceScope)
3. Resolves CustomerContext (scoped)
4. Resolves CustomerRepository(dbContext)
5. RepositoryQueryBase constructor runs:
      _dbContext = dbContext ?? throw ...
6. Request ends → scope disposed → DbContext disposed
```

**Interview point:** Repository must not be **Singleton** if it holds scoped `DbContext` — would cause captive dependency bug.

---

## Flow 5: What if you forget `await`?

```csharp
// BUG
public Task<Order> Bad() => GetByIdAsync(1);  // OK — returns Task

var order = GetByIdAsync(1);  // BUG — order is Task<Order?>, not Order
var name = order.UserName;    // compile error or wrong behavior
```

Always **`await`** or return `Task` to caller.

---

## Programming techniques summary in these flows

| Technique | Example in flows |
|-----------|------------------|
| **Inheritance** | `OrderRepository` uses base `FindByCondition` |
| **Composition** | Controller → interface → repository → EF |
| **Deferred execution** | Query built in repo; executed at `ToListAsync` |
| **Dependency injection** | `CustomerContext` injected in ctor |
| **Async I/O** | `*Async` EF methods |
| **Expression trees** | `x => x.UserName.Equals(username)` → SQL |

---

## Next

→ [09-interview-cheatsheet.md](./09-interview-cheatsheet.md)
