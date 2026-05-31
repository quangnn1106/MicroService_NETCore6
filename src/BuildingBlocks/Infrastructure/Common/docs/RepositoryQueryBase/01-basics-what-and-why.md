# 01 — Basics: What Is RepositoryQueryBase and Why?

## What problem does it solve?

Without a repository base class, every service would repeat the same EF Core code:

```csharp
// Repeated in ProductRepository, CustomerRepository, OrderRepository...
var customers = await _dbContext.Customers
    .AsNoTracking()
    .Where(x => x.UserName == username)
    .SingleOrDefaultAsync();
```

**Problems with duplication:**

- Inconsistent tracking (`AsNoTracking` forgotten → memory leaks, stale updates)
- Hard to unit-test (tied directly to `DbContext`)
- Violates **DRY** (Don't Repeat Yourself)
- No shared contract for “how we query data” across microservices

`RepositoryQueryBase` centralizes **read operations** once; concrete repos only add domain-specific queries.

---

## Repository Pattern (interview definition)

> A **Repository** mediates between the **domain** and **data mapping layers**, acting like an in-memory collection of domain objects.

In this codebase:

| Layer | Example |
|-------|---------|
| **Contract** | `IRepositoryQueryBase<T, K>` |
| **Implementation** | `RepositoryQueryBase<T, K, TContext>` |
| **Concrete repo** | `CustomerRepository`, `OrderRepository` |
| **Consumer** | `CustomerService`, MediatR handlers |

The service/handler depends on **`ICustomerRepository`**, not on `CustomerContext` directly → easier mocking in tests.

---

## Read vs Write separation (CQRS-lite)

This solution splits persistence into two bases:

| Class | Responsibility | Returns |
|-------|----------------|---------|
| **`RepositoryQueryBase`** | **Queries** (read) | `IQueryable<T>`, `Task<T?>` |
| **`RepositoryBaseAsync`** | **Commands** (write) | `CreateAsync`, `UpdateAsync`, `DeleteAsync` |

```csharp
// Customer.API — read-only repo
public class CustomerRepository : RepositoryQueryBase<Customer, int, CustomerContext>

// Ordering — full repo
public class OrderRepository : RepositoryBaseAsync<Order, long, OrderContext>
```

**Why separate reads?**

- Read paths often use `AsNoTracking()` (faster, less memory)
- Write paths need change tracking for `Update`/`Delete`
- Aligns with **CQRS** thinking: query model vs command model
- Customer service only needs lookups → inherits query base only

---

## What this class does NOT do

| Not responsible for | Where that lives |
|--------------------|------------------|
| `SaveChanges` / transactions | `RepositoryBaseAsync` + `IUnitOfWork` |
| Business rules | Application services / MediatR handlers |
| DTO mapping | AutoMapper in API/Application layer |
| API HTTP concerns | Controllers |

---

## The 6 methods (overview)

```
RepositoryQueryBase
├── FindAll(trackChanges)
├── FindAll(trackChanges, includeProperties...)
├── FindByCondition(expression, trackChanges)
├── FindByCondition(expression, trackChanges, includeProperties...)
├── GetByIdAsync(id)
└── GetByIdAsync(id, includeProperties...)
```

**Pattern:** Simple overload → advanced overload with `Include`.

---

## Key interview one-liner

> "`RepositoryQueryBase` is a generic EF Core read repository that exposes composable `IQueryable` queries with optional no-tracking and eager loading, implementing the Repository pattern's query side so microservices share consistent data-access behavior."

---

## Next

→ [02-generics-constraints-and-di.md](./02-generics-constraints-and-di.md)
