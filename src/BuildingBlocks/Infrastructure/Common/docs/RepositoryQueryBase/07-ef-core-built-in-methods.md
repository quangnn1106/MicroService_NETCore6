# 07 — EF Core Built-In Methods Used by RepositoryQueryBase

Quick reference for every EF/LINQ API touched by this class.

---

## `_dbContext` (TContext : DbContext)

**Role:** Unit of work + session to the database for one request.

| Responsibility | Used in RepositoryQueryBase? |
|----------------|------------------------------|
| Query entities | Yes — `Set<T>()`, `Where`, `Include` |
| Change tracking | Optional via `trackChanges` |
| `SaveChanges` | No — `RepositoryBaseAsync` / `IUnitOfWork` |

**Lifetime:** Scoped in ASP.NET Core — one context per HTTP request (typical).

---

## `DbContext.Set<T>()`

```csharp
_dbContext.Set<T>()
```

Returns `DbSet<T>` — table-like API for entity `T`.

**Requirements:** `T` must be registered in `OnModelCreating` or exposed as `DbSet<T>` property on context.

**Generated SQL concept:** `SELECT * FROM [TableName]`

---

## `DbSet<T>.AsNoTracking()`

Returns a new query with **QueryTrackingBehavior.NoTracking**.

**Effects:**

- No entries in `ChangeTracker`
- Lower memory for large read lists
- Entities are snapshots — updates won't persist unless re-attached

**When NOT used in this class:** `trackChanges == true` branch.

---

## `DbSet<T>.Where(expression)`

LINQ method on `IQueryable<T>`.

**EF Core behavior:**

1. Receives `Expression<Func<T, bool>>`
2. Walks expression tree
3. Builds SQL `WHERE` clause
4. Does **not** execute until terminal operator

**Cannot translate:** arbitrary C# methods, complex in-memory logic.

---

## `Include(expression)`

Eager-loads related entities (navigation properties).

```csharp
.Include(o => o.OrderItems)
```

SQL: typically `LEFT JOIN` or separate query (split query).

---

## Terminal operators (called by consumers, not base class)

| Method | Executes query | Typical return |
|--------|----------------|----------------|
| `ToListAsync()` | Yes | `List<T>` |
| `FirstOrDefaultAsync()` | Yes | `T?` |
| `SingleOrDefaultAsync()` | Yes | `T?` (throws if >1) |
| `CountAsync()` | Yes | `int` |
| `AnyAsync()` | Yes | `bool` |

**RepositoryQueryBase stops at `IQueryable<T>`** — execution is caller's choice (flexibility).

---

## Change Tracker (when tracking enabled)

When `AsNoTracking()` is **not** applied:

```
DbContext.ChangeTracker
  └── tracks EntityState: Added, Modified, Deleted, Unchanged
```

`RepositoryBaseAsync.UpdateAsync` relies on tracking via `Find()`:

```csharp
T exist = _dbContext.Set<T>().Find(entity.Id);
_dbContext.Entry(exist).CurrentValues.SetValues(entity);
```

Query base **avoids** this path by defaulting to no tracking.

---

## SQL translation pipeline (mental model)

```
C# Lambda (Expression)
    ↓
IQueryable expression tree
    ↓
EF Core Query Compiler
    ↓
SQL + parameters
    ↓
Database provider (SqlServer / Npgsql / MySQL)
    ↓
Result mapped to T entities
```

**Interview tip:** Say "LINQ to Entities" not "LINQ to Objects" when describing EF queries.

---

## Polyglot persistence in this solution

Same `RepositoryQueryBase` code; different providers per service:

| Service | Provider | Package |
|---------|----------|---------|
| Ordering | SQL Server | `Microsoft.EntityFrameworkCore.SqlServer` |
| Customer | PostgreSQL | `Npgsql.EntityFrameworkCore.PostgreSQL` |
| Product | MySQL | `Pomelo.EntityFrameworkCore.MySql` |

Repository base is **provider-agnostic** — only depends on `DbContext` abstraction.

---

## Next

→ [08-execution-flow-walkthroughs.md](./08-execution-flow-walkthroughs.md)
