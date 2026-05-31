# RepositoryQueryBase — Deep Dive Study Guide

Interview-focused documentation for `RepositoryQueryBase.cs` in this microservice solution.

## Source file

```1:47:BuildingBlocks/Infrastructure/Common/RepositoryQueryBase.cs
// Full implementation — read alongside these guides
```

**Related files:**

| File | Role |
|------|------|
| `Contracts/Common/Interfaces/IRepositoryQueryBase.cs` | Contract (interface) |
| `Contracts/Domains/EntityBase.cs` | Base entity with `Id` |
| `Infrastructure/Common/RepositoryBaseAsync.cs` | Extends query base with **writes** |
| `Services/Customer.API/Repositories/CustomerRepository.cs` | Read-only repo example |
| `Services/Ordering/Ordering.Infrastructure/Repositories/OrderRepository.cs` | Full CRUD repo example |

---

## Reading order (basic → advanced)

| # | File | Topic | Time |
|---|------|-------|------|
| 1 | [01-basics-what-and-why.md](./01-basics-what-and-why.md) | Repository pattern, read vs write, why this class exists | 10 min |
| 2 | [02-generics-constraints-and-di.md](./02-generics-constraints-and-di.md) | `T`, `K`, `TContext`, `where` clauses, constructor injection | 15 min |
| 3 | [03-method-findall.md](./03-method-findall.md) | `FindAll`, `AsNoTracking`, `IQueryable` deferred execution | 15 min |
| 4 | [04-method-findbycondition.md](./04-method-findbycondition.md) | `Expression<Func<>>`, `Where`, filtering | 20 min |
| 5 | [05-method-getbyid-async.md](./05-method-getbyid-async.md) | `GetByIdAsync`, `async/await`, `FirstOrDefaultAsync` | 15 min |
| 6 | [06-include-eager-loading.md](./06-include-eager-loading.md) | `Include`, `params`, `Aggregate`, N+1 problem | 20 min |
| 7 | [07-ef-core-built-in-methods.md](./07-ef-core-built-in-methods.md) | `Set<T>`, change tracker, SQL translation | 20 min |
| 8 | [08-execution-flow-walkthroughs.md](./08-execution-flow-walkthroughs.md) | Step-by-step call flows in real repos | 15 min |
| 9 | [09-interview-cheatsheet.md](./09-interview-cheatsheet.md) | Q&A, talking points, common traps | 15 min |

**Total:** ~2.5 hours for full deep dive.

---

## One-sentence summary

`RepositoryQueryBase` is a **generic, read-only EF Core repository** that returns **`IQueryable<T>`** so callers can compose queries in memory, then execute them asynchronously — with optional **no-tracking** reads and **eager loading** via `Include`.

---

## Class at a glance

```csharp
public class RepositoryQueryBase<T, K, TContext> : IRepositoryQueryBase<T, K, TContext>
    where T : EntityBase<K>      // Entity type with typed Id
    where TContext : DbContext   // EF Core database session
{
    // 6 public methods:
    //   FindAll (×2 overloads)
    //   FindByCondition (×2 overloads)
    //   GetByIdAsync (×2 overloads)
}
```

**Inheritance in this solution:**

```
IRepositoryQueryBase<T,K>
        ↑
IRepositoryQueryBase<T,K,TContext>
        ↑
RepositoryQueryBase<T,K,TContext>  ← YOU ARE HERE (reads)
        ↑
RepositoryBaseAsync<T,K,TContext>  ← adds Create/Update/Delete
```
