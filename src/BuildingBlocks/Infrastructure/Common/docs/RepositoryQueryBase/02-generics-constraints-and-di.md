# 02 — Generics, Constraints, and Dependency Injection

## The class signature decoded

```csharp
public class RepositoryQueryBase<T, K, TContext> : IRepositoryQueryBase<T, K, TContext>
    where T : EntityBase<K>
    where TContext : DbContext
```

Three type parameters — each has a specific role.

---

## Type parameter `T` — the entity

**Meaning:** The domain/EF entity being queried (e.g. `Customer`, `Order`, `CatalogProduct`).

**Constraint:** `where T : EntityBase<K>`

```csharp
// Contracts/Domains/EntityBase.cs
public abstract class EntityBase<T> : IEntityBase<T>
{
    public T Id { get; set; }
}
```

**Why this constraint?**

1. Guarantees every `T` has an **`Id`** property → `GetByIdAsync(K id)` can use `x.Id.Equals(id)`
2. Compiler enforces only valid entities at compile time
3. Shared identity contract across all microservices

**Example instantiation:**

```csharp
RepositoryQueryBase<Customer, int, CustomerContext>
//                  T=Customer   K=int
```

---

## Type parameter `K` — the key type

**Meaning:** Type of the primary key (`Id`).

| Entity | `K` | Typical reason |
|--------|-----|----------------|
| `Customer` | `int` | SQL identity / serial |
| `Order` | `long` | Larger key range |
| Some entities | `Guid` | Distributed IDs |

**Why separate `K` from `T`?**

- `GetByIdAsync(K id)` is strongly typed — no `object id` casting
- Different tables can use different key types in the same solution

---

## Type parameter `TContext` — the DbContext

**Constraint:** `where TContext : DbContext`

Each microservice has its own context and database:

```csharp
CustomerContext  → PostgreSQL  (Customer.API)
OrderContext     → SQL Server  (Ordering)
ProductContext   → MySQL       (Product.API)
```

**Why generic context?**

- One base class works for **all databases** (polyglot persistence)
- Each microservice **owns its data** — context stays inside that service boundary

---

## Interface hierarchy

```csharp
public interface IRepositoryQueryBase<T, K> where T : EntityBase<K>
{
    IQueryable<T> FindAll(...);
    // ... all query methods
}

public interface IRepositoryQueryBase<T, K, TContext> : IRepositoryQueryBase<T, K>
    where T : EntityBase<K>
    where TContext : DbContext
{ }  // No extra methods — TContext is for registration/DI clarity
```

Concrete repository:

```csharp
public interface ICustomerRepository 
    : IRepositoryQueryBase<Customer, int, CustomerContext>
```

Handlers depend on **`ICustomerRepository`**, not `CustomerContext` — easier to mock.

---

## Constructor and Dependency Injection

```csharp
private readonly TContext _dbContext;

public RepositoryQueryBase(TContext dbContext)
{
    _dbContext = dbContext ?? throw new ArgumentNullException(nameof(dbContext));
}
```

### Technique: Null-coalescing throw (`?? throw`)

| Line | Meaning |
|------|---------|
| `dbContext ?? throw ...` | If `null`, throw immediately instead of failing later on `_dbContext.Set<T>()` |
| `nameof(dbContext)` | Parameter name in exception — survives refactoring |

### DI registration (typical in `ServiceExtensions.cs`)

```csharp
services.AddDbContext<CustomerContext>(options => ...);
services.AddScoped<IUnitOfWork<CustomerContext>, UnitOfWork<CustomerContext>>();
services.AddScoped<ICustomerRepository, CustomerRepository>();
```

**Lifetime:** `DbContext` is **Scoped** (one per HTTP request in ASP.NET Core). Repository gets the same scoped instance.

### Call chain at runtime

```
HTTP Request
  → CustomerController
    → ICustomerRepository (CustomerRepository)
      → RepositoryQueryBase constructor already ran with CustomerContext
        → _dbContext.Set<Customer>() ...
```

---

## Generic inheritance in this solution

```csharp
public class RepositoryBaseAsync<T, K, TContext> 
    : RepositoryQueryBase<T, K, TContext>,   // inherits ALL query methods
      IRepositoryBaseAsync<T, K, TContext>
```

`OrderRepository` gets `FindByCondition` **for free** from the base class and adds `CreateAsync` / `UpdateAsync` from `RepositoryBaseAsync`.

---

## Interview questions

**Q: Why use generics instead of a non-generic base?**  
A: Type safety at compile time — `FindAll()` returns `IQueryable<Customer>`, not `IQueryable<object>`. No casting; IntelliSense works on entity properties.

**Q: What happens if `T` does not inherit `EntityBase<K>`?**  
A: **Compile error** — the `where` constraint rejects it.

**Q: Why inject `DbContext` in the base constructor?**  
A: Repository **is** the data-access abstraction over that context. DI provides the correct scoped context per request.

---

## Next

→ [03-method-findall.md](./03-method-findall.md)
