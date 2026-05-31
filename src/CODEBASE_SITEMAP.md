# TEDU .NET 6 Microservices — Codebase Sitemap & File Reference

> **Purpose of this document:** Index the solution structure, explain what each project and source file is responsible for, and describe which cross-cutting problems the shared building blocks solve.  
> **Solution:** `tedu-microservice.sln` · **SDK:** .NET 6 (`global.json`) · **Root source:** `src/`

---

## Table of contents

1. [Executive summary](#1-executive-summary)
2. [Architecture overview](#2-architecture-overview)
3. [Solution sitemap (folder tree)](#3-solution-sitemap-folder-tree)
4. [Cross-cutting problems & how this repo solves them](#4-cross-cutting-problems--how-this-repo-solves-them)
5. [Infrastructure & Docker](#5-infrastructure--docker)
6. [BuildingBlocks](#6-buildingblocks)
7. [ApiGateways](#7-apigateways)
8. [Microservices (Services)](#8-microservices-services)
9. [Saga orchestrator](#9-saga-orchestrator)
10. [Web applications](#10-web-applications)
11. [Communication patterns](#11-communication-patterns)
12. [Local URLs & ports](#12-local-urls--ports)
13. [How to navigate the codebase](#13-how-to-navigate-the-codebase)

---

## 1. Executive summary

This repository is a **reference e-commerce microservices** solution (TEDU training stack) demonstrating:

| Concern | Implementation |
|--------|----------------|
| **API gateway** | Ocelot — single entry, routing, rate limit, QoS, aggregated Swagger |
| **Polyglot persistence** | MySQL (Product), PostgreSQL (Customer), SQL Server (Order), Redis (Basket), MongoDB (Inventory, Hangfire) |
| **Async integration** | MassTransit + RabbitMQ (`BasketCheckoutEvent` → Ordering) |
| **Sync integration** | HTTP between Saga orchestrator and services; gRPC for stock lookup |
| **Distributed checkout** | Saga (`Stateless`) with compensating rollback on inventory failure |
| **Clean architecture (Ordering)** | Domain → Application (MediatR/CQRS) → Infrastructure → API |
| **Observability** | Serilog → Elasticsearch/Kibana; Health Checks UI |
| **Background jobs** | Hangfire (Mongo storage) for reminder emails |

There are **19 .NET projects** and roughly **246 C# source files** (excluding `obj/`, `bin/`, generated gRPC stubs).

---

## 2. Architecture overview

```mermaid
flowchart TB
    subgraph clients [Clients]
        UI[Web / Postman]
    end

    subgraph edge [Edge]
        GW[OcelotApiGw :5000]
        SAGA[Saga.Orchestrator :5009]
    end

    subgraph apis [Microservice APIs]
        P[Product.API :5002<br/>MySQL]
        C[Customer.API :5003<br/>PostgreSQL]
        B[Basket.API :5004<br/>Redis]
        O[Ordering.API :5005<br/>SQL Server]
        I[Inventory.Product.API :5006<br/>MongoDB]
        H[Hangfire.API :5008<br/>MongoDB]
    end

    subgraph grpc [gRPC]
        IG[Inventory.Grpc :5007<br/>MongoDB]
    end

    subgraph infra [Infrastructure]
        RMQ[RabbitMQ]
        ES[Elasticsearch]
    end

    UI --> GW
    UI --> SAGA
    GW --> P & C & B & O & I
    B -->|GetStock gRPC| IG
    B -->|Publish checkout| RMQ
    RMQ --> O
    SAGA -->|HTTP| B & O & I
    B -.->|schedule email| H
    apis --> ES
```

### Two checkout paths (important)

| Path | Trigger | Flow | Use case |
|------|---------|------|----------|
| **Event-driven** | `POST /api/baskets/checkout` on Basket | Publish `BasketCheckoutEvent` → RabbitMQ → `BasketCheckoutConsumer` → `CreateOrderCommand` | Decoupled, async order creation |
| **Saga (orchestrated)** | `POST api/checkout/{userName}` on Saga | HTTP: get basket → create order → sales inventory → delete basket; rollback on failure | Demonstrates **choreography with compensation** across services |

Basket **line updates** call **Inventory.Grpc** to attach available stock quantities without going through the gateway.

---

## 3. Solution sitemap (folder tree)

```
tedu-microservice/
├── global.json
├── README.md
├── resources/Tedu-Microservices-Solution_Architect.jpg
├── tedu-microservice.sln
└── src/
    ├── docker-compose.yml              # Base compose: DB images, network, volumes
    ├── docker-compose.override.yml     # Ports, env, infra containers
    │
    ├── ApiGateways/
    │   └── OcelotApiGw/                # API Gateway (Ocelot)
    │
    ├── BuildingBlocks/
    │   ├── Common.Logging/             # Serilog + HTTP logging handler
    │   ├── Contracts/                  # Abstractions (repos, domain, saga, email)
    │   ├── EventBus/
    │   │   ├── EventBus.Messages/      # Integration event contracts
    │   │   └── EventBus.MessageComponents/  # MassTransit messages + consumer iface
    │   ├── Infrastructure/             # Shared implementations (EF, Mongo, JWT, email)
    │   └── Shared/                     # DTOs, config POCOs, API wrappers, enums
    │
    ├── Saga.Orchestrator/
    │   └── Saga.Orchestrator/          # Checkout saga (Stateless + HttpClient)
    │
    ├── Services/
    │   ├── Basket.API/
    │   ├── Customer.API/
    │   ├── Hangfire.API/
    │   ├── Inventory/
    │   │   ├── Inventory.Grpc/
    │   │   └── Inventory.Product.API/
    │   ├── Ordering/
    │   │   ├── Ordering.API/
    │   │   ├── Ordering.Application/   # CQRS / MediatR
    │   │   ├── Ordering.Domain/
    │   │   └── Ordering.Infrastructure/
    │   └── Product.API/
    │
    └── WebApps/
        └── WebHealthStatus/            # Health Checks UI shell
```

---

## 4. Cross-cutting problems & how this repo solves them

| Problem | Where solved | Mechanism |
|---------|--------------|-----------|
| Duplicated repository/EF boilerplate | `Contracts` + `Infrastructure` | `IRepositoryBaseAsync`, `RepositoryQueryBase`, `RepositoryBaseAsync`, `UnitOfWork` |
| Inconsistent API response shape | `Shared/SeedWork/ApiResult` | `ApiResult`, `ApiSuccessResult`, `ApiErrorResult` |
| Configuration sprawl | `Shared/Configurations` + `ConfigurationExtensions` | Typed options: `DatabaseSettings`, `JwtSettings`, `EventBusSettings`, etc. |
| JWT auth across services | `Infrastructure/Identity` | `TokenService`, `ConfigureAuthAuthorHandler`, claim filters |
| Unhandled exceptions leaking stack traces | `ErrorWrappingMiddleware` | Uniform JSON error envelope |
| Unreliable service-to-service HTTP | `HttpClientRetryPolicy` | Polly retry, circuit breaker, timeout |
| Cross-service logging | `Common.Logging` | `Serilogger` + `LoggingDelegatingHandler` → Elasticsearch |
| Integration without tight coupling | `EventBus.*` + MassTransit | `BasketCheckoutEvent` / `IBasketCheckoutConsumer` |
| Long-running / deferred work | `Hangfire.API` + `ScheduleJobs/*` | Hangfire on Mongo; `ScheduledJobClient` for remote enqueue |
| Email notifications | `EmailSMTPService`, `EmailTemplateService`, `OrdersDomainHandler` | SMTP + HTML templates on order lifecycle |
| Mongo collection naming | `BsonCollectionAttribute` | Convention for document collection names |
| Permission / feature codes | `Shared/Common/Constants` | `CommandCode`, `FunctionCode`, `PermissionHelper` |
| Multi-step checkout failure | `SagaOrderManager` | Stateless state machine + inventory/order rollback |

---

## 5. Infrastructure & Docker

### `docker-compose.yml`

Defines **images and volumes** for data stores and tooling. Microservice **build targets are commented out** — default workflow runs APIs from Visual Studio/dotnet CLI while Docker provides databases only.

| Service | Image | Role |
|---------|-------|------|
| `orderdb` | SQL Server 2019 | Ordering service database |
| `productdb` | MySQL 8 | Product catalog |
| `customerdb` | PostgreSQL | Customer profiles (+ Hangfire schema on same DB in dev) |
| `basketdb` | Redis | Shopping carts |
| `inventorydb` | MongoDB | Inventory ledger |
| `hangfiredb` | MongoDB | Hangfire job storage |
| `rabbitmq` | RabbitMQ management | MassTransit broker |
| `elasticsearch` / `kibana` | ELK 7.17 | Log aggregation & search |
| `portainer` | Portainer CE | Container UI |
| `pgadmin` | pgAdmin 4 | PostgreSQL admin |

Network: `tedu_microservices` (bridge).

### `docker-compose.override.yml`

Binds **host ports** and environment (passwords, volume mounts). Example ports: SQL `1435`, MySQL `3306`, Postgres `5433`, Redis `6379`, Mongo `27017` / Hangfire Mongo `27018`, RabbitMQ `5672` / UI `15672`, Elasticsearch `9200`, Kibana `5601`.

---

## 6. BuildingBlocks

Shared libraries referenced by most APIs. **Dependency direction:** Services → Infrastructure → Contracts + Shared; EventBus projects are lightweight and referenced where messaging is needed.

### 6.1 `Shared` — contracts for HTTP and configuration

**Project purpose:** DTOs and settings shared across APIs and the saga so services do not reference each other’s assemblies.

| File | Responsibility | Problem addressed |
|------|----------------|-------------------|
| `Configurations/ApiConfiguration.cs` | API host metadata binding | Central API identity config |
| `Configurations/CacheSettings.cs` | Redis connection | Basket cache configuration |
| `Configurations/DatabaseSettings.cs` | Connection strings | One pattern for all EF services |
| `Configurations/EventBusSettings.cs` | RabbitMQ URI | MassTransit host discovery |
| `Configurations/GrpcSettings.cs` | Inventory gRPC URL | Client points to correct gRPC host |
| `Configurations/HangFireSettings.cs` | Hangfire options | Background job service config |
| `Configurations/JwtSettings.cs` | Signing key, issuer, audience | Token validation consistency |
| `Configurations/MongoDbSettings.cs` | Mongo connection + DB name | Inventory/Hangfire Mongo setup |
| `Configurations/UrlSettings.cs` | External base URLs | Cross-service URL discovery |
| `Common/Constants/CommandCode.cs` | Authorization command codes | Fine-grained auth vocabulary |
| `Common/Constants/FunctionCode.cs` | Feature codes for permissions | Role/claim mapping |
| `Common/Constants/SystemConstants.cs` | Global constants | Magic string reduction |
| `Common/Helpers/PermissionHelper.cs` | Permission checks | Reusable auth helper logic |
| `DTOs/Basket/*` | Cart, checkout payloads | Saga + Basket API share shapes |
| `DTOs/Identity/*` | Token request/response | Gateway token endpoint |
| `DTOs/Inventory/*` | Purchase, sales, paging DTOs | Inventory REST + saga sales |
| `DTOs/Order/*` | Create/read order DTOs | Order API + saga |
| `DTOs/Product/*` | Product CRUD DTOs | Product API contracts |
| `DTOs/ScheduledJob/ReminderEmailDto.cs` | Reminder job payload | Hangfire scheduled emails |
| `Enums/EOrderStatus.cs` | Order lifecycle states | Consistent status values |
| `Enums/Inventory/EDocumentType.cs` | Purchase vs sale documents | Inventory ledger typing |
| `SeedWork/ApiResult/*` | Standard API wrappers | Consistent HTTP JSON bodies |
| `SeedWork/Paging/*` | Page metadata & parameters | List endpoints pagination |
| `Services/Email/MailRequest.cs` | Email send model | SMTP abstraction input |

### 6.2 `Contracts` — abstractions (no implementations)

**Project purpose:** Define interfaces and domain bases so Application/Domain layers stay free of infrastructure packages.

| Area | Key files | Responsibility |
|------|-----------|----------------|
| **Domain bases** | `EntityBase`, `EntityAuditBase`, `MongoEntity` | Common keys and audit fields |
| **Domain interfaces** | `IEntityBase`, `IAuditable`, `IUserTracking`, `IDateTracking` | Auditing contracts |
| **Repository** | `IRepositoryBaseAsync`, `IRepositoryQueryBase`, `IUnitOfWork` | Persistence abstractions |
| **Events** | `BaseEvent`, `EventEntity`, `AuditableEventEntity` | Domain/integration event shape |
| **Identity** | `ITokenService` | JWT generation contract |
| **Saga** | `ISagaOrderManager` | Orchestrator interface |
| **Jobs** | `IScheduledJobService`, `IScheduledJobsClient` | Hangfire abstractions |
| **Email** | `IEmailSMTPService`, `IEmailTemplateService` | Mail contracts |
| **Other** | `IHttpClientHelper`, `ISerializerService`, `IMongoDbRepositoryBase` | Cross-cutting ports |

### 6.3 `Infrastructure` — default implementations

**Project purpose:** Reusable technical implementations (EF, Mongo, auth, email, resilience, middleware).

| File / folder | Responsibility | Problem addressed |
|---------------|----------------|-------------------|
| `Common/RepositoryQueryBase.cs` | Read-only EF queries with optional includes | DRY for `FindAll` / `GetById` |
| `Common/RepositoryBaseAsync.cs` | Add/update/delete on EF sets | Write side of repository pattern |
| `Common/UnitOfWork.cs` | `SaveChanges` boundary | Transactional consistency |
| `Common/MongoDbRepository.cs` | Generic Mongo CRUD | Inventory document access |
| `Common/HttpClientHelper.cs` | Typed HTTP calls | Saga/service HTTP consistency |
| `Common/SerializerService.cs` | JSON serialization | Shared serializer |
| `Configurations/EmailSMTPSetting.cs` | SMTP POCO | Binds `IEmailSMTPSetting` |
| `Exceptions/ValidationException.cs` | App validation errors | Maps to HTTP 400 |
| `Extensions/*` | AutoMapper, MediatR domain events, HttpClient, options binding | Startup composition helpers |
| `Identity/TokenService.cs` | JWT creation | Gateway + service auth |
| `Identity/ConfigureAuthAuthorHandler.cs` | Auth middleware registration | Single auth setup pattern |
| `Identity/Authorization/*` | Claim-based MVC filters | Declarative authorization |
| `Middlewares/ErrorWrappingMiddleware.cs` | Global exception handler | Safe, consistent error JSON |
| `Policies/HttpClientRetryPolicy.cs` | Polly policies | Transient fault handling |
| `ScheduleJobs/*` | Hangfire host, dashboard auth, `HangfireService` | Background processing |
| `Services/EmailSMTPService.cs` | MailKit sender | Actual email delivery |
| `Services/EmailTemplateService.cs` | Load HTML templates | Separates content from code |

### 6.4 `Common.Logging`

| File | Responsibility |
|------|----------------|
| `Serilogger.cs` | Configures Serilog (console + Elasticsearch sink) |
| `LoggingDelegatingHandler.cs` | Logs outbound `HttpClient` request/response bodies/metadata |

### 6.5 `EventBus.Messages` & `EventBus.MessageComponents`

| File | Responsibility |
|------|----------------|
| `IIntegrationEvent.cs` / `IntegrationBaseEvent.cs` | Base integration message (`Id`, timestamp) |
| `Events/IBasketCheckoutEvent.cs` | Checkout event contract |
| `BasketCheckoutEvent.cs` | Concrete MassTransit message |
| `IBasketCheckoutConsumer.cs` | Consumer interface for Ordering |

---

## 7. ApiGateways

### `OcelotApiGw`

**Purpose:** Single public HTTP entry; routes to backend services; optional JWT; aggregated Swagger via MMLib.

| File | Responsibility |
|------|----------------|
| `Program.cs` | Host: Ocelot pipeline, CORS, Swagger for Ocelot, Serilog |
| `Extensions/HostExtensions.cs` | Loads `ocelot.{Environment}.json` |
| `Extensions/ServiceExtensions.cs` | Registers Ocelot, Polly, CacheManager, auth, Swagger aggregation |
| `Controllers/TokenController.cs` | Issues JWT for local testing (`ITokenService`) |
| `ocelot.Development.json` / `ocelot.Local.json` | Route definitions (products, customers, baskets, orders, inventory) |
| `appsettings*.json` | JWT and host configuration |

**Routes (Development, gateway `http://localhost:5000`):**

| Upstream | Downstream service (typical port) |
|----------|-----------------------------------|
| `/api/products*` | Product `:5002` |
| `/api/customers/{username}` | Customer `:5003` |
| `/api/baskets*` | Basket `:5004` |
| `/api/{version}/orders*` | Ordering `:5005` |
| `/api/inventory/*` | Inventory.Product `:5006` |

---

## 8. Microservices (Services)

### 8.1 `Product.API` — catalog (MySQL + EF Core)

**Bounded context:** Product catalog CRUD.  
**Database:** MySQL (`ProductDB`) via Pomelo provider.

| File | Responsibility |
|------|----------------|
| `Program.cs` | Host, migrate DB, seed, Serilog |
| `Controllers/ProductsController.cs` | REST CRUD for products |
| `Controllers/HomeController.cs` | Root/home endpoint |
| `Entities/CatalogProduct.cs` | Product EF entity |
| `Persistence/ProductContext.cs` | DbContext |
| `Persistence/ProductContextSeed.cs` | Seed data |
| `Repositories/ProductRepository.cs` | Data access |
| `Repositories/Interfaces/IProductRepository.cs` | Repository contract |
| `MappingProfile.cs` | AutoMapper profiles |
| `Extensions/*` | DI, middleware, host configuration |
| `Migrations/*` | EF schema migrations (init DB, unique product number) |

### 8.2 `Customer.API` — customers (PostgreSQL + EF Core)

**Bounded context:** Customer profile by username.  
**Database:** PostgreSQL (`CustomerDb`). Hangfire can use same DB for job storage in this solution.

| File | Responsibility |
|------|----------------|
| `Program.cs` | Host, migrate, seed |
| `Controllers/CustomersController.cs` | Get/update customer |
| `Entities/Customer.cs` | Customer entity |
| `Persistence/CustomerContext.cs` | Npgsql DbContext |
| `Persistence/CustomerContextSeed.cs` | Seed |
| `Repositories/CustomerRepository.cs` | Persistence |
| `Services/CustomerService.cs` | Application logic layer |
| `Extensions/*` | DI, Hangfire, health checks |
| `Migrations/*` | Init + seed migrations |

### 8.3 `Basket.API` — shopping cart (Redis + MassTransit + gRPC)

**Bounded context:** Per-user cart; checkout publishes integration event; stock enrichment via gRPC.

| File | Responsibility |
|------|----------------|
| `Program.cs` | Host bootstrap |
| `Controllers/BasketsController.cs` | Get/update/delete cart; checkout; triggers MassTransit publish |
| `Entities/Cart.cs`, `CartItem.cs`, `BasketCheckout.cs` | Redis-serialized models |
| `Repositories/BasketRepository.cs` | `IDistributedCache` / Redis persistence |
| `GrpcServices/StockItemGrpcService.cs` | Calls `Inventory.Grpc` `GetStock` |
| `Services/BasketEmailService.cs` | Builds reminder email HTML |
| `MappingProfile.cs` | Maps checkout → `BasketCheckoutEvent` |
| `Extensions/ServiceExtensions.cs` | Redis, MassTransit, gRPC client registration |
| `EmailTemplates/*` | HTML templates for reminders |

**Problems solved:** Fast ephemeral cart storage (Redis); decoupled order placement (RabbitMQ); real-time stock without REST round-trip (gRPC).

### 8.4 `Ordering` — clean architecture sample (SQL Server)

#### `Ordering.Domain`

| File | Responsibility |
|------|----------------|
| `Entities/Order.cs` | Order aggregate |
| `OrderAggregate/Events/OrderCreatedEvent.cs` | Raised after create (email side effects) |
| `OrderAggregate/Events/OrderDeletedEvent.cs` | Raised after delete |
| `Exceptions/*` | Domain-specific errors |

#### `Ordering.Application` (CQRS + MediatR + FluentValidation)

| Area | Responsibility |
|------|----------------|
| `ConfigureServices.cs` | Registers MediatR, validators, pipeline behaviors |
| `Common/Behaviours/*` | Validation, performance logging, unhandled exception handling |
| `Features/V1/Orders/Commands/*` | Create, update, delete handlers + validators |
| `Features/V1/Orders/Queries/*` | Get by id, list by username |
| `OrdersDomainHandler.cs` | Reacts to domain events (e.g. send email) |
| `Common/Mapping/MappingProfile.cs` | DTO ↔ entity maps |
| `Common/Interfaces/IOrderRepository.cs` | Persistence port |

#### `Ordering.Infrastructure`

| File | Responsibility |
|------|----------------|
| `ConfigureServices.cs` | SQL Server DbContext, repositories, email |
| `Persistence/OrderContext.cs` | EF Core context |
| `Configurations/OrderConfiguration.cs` | Fluent API mapping |
| `Repositories/OrderRepository.cs` | EF implementation |
| `Persistence/Migrations/*` | Schema evolution (`DocumentNo` for saga/inventory link) |

#### `Ordering.API`

| File | Responsibility |
|------|----------------|
| `Program.cs` | API host + MassTransit + health |
| `Controllers/OrdersController.cs` | HTTP v1 API → MediatR |
| `EventBusConsumer/BasketCheckoutConsumer.cs` | Maps `BasketCheckoutEvent` → `CreateOrderCommand` |

### 8.5 `Inventory.Product.API` — inventory REST (MongoDB)

**Bounded context:** Stock movements (purchase/sale), paging, delete by document.

| File | Responsibility |
|------|----------------|
| `Controllers/InventoryController.cs` | REST endpoints used by gateway and saga |
| `Entities/InventoryEntry.cs` | Mongo ledger document |
| `Services/InventoryService.cs` | Business rules for purchase/sales/paging |
| `Persistence/InventoryDbSeed.cs` | Sample data |
| `Extensions/PagedList.cs` | Pagination helper |

### 8.6 `Inventory.Grpc` — stock lookup (gRPC + MongoDB)

| File | Responsibility |
|------|----------------|
| `Protos/stock.proto` | `StockProtoService.GetStock` contract |
| `Services/InventoryService.cs` | gRPC server implementation |
| `Repositories/InventoryRepository.cs` | Reads quantity by item number |

**Problem solved:** Low-latency, contract-first stock reads for Basket without JSON HTTP overhead.

### 8.7 `Hangfire.API` — background jobs (MongoDB)

| File | Responsibility |
|------|----------------|
| `Program.cs` | Hangfire server + dashboard |
| `Controllers/ScheduledJobsController.cs` | Enqueue/cancel reminder emails |
| `Services/BackgroundJobService.cs` | Executes SMTP jobs |

**Problem solved:** Deferred work (cart abandonment reminders) without blocking HTTP requests.

---

## 9. Saga orchestrator

### `Saga.Orchestrator`

**Purpose:** Orchestrate checkout across Basket, Order, and Inventory using **synchronous HTTP** and a **Stateless** state machine; compensate on failure.

**Happy path (`SagaOrderManager.CreateOrder`):**

1. `GetBasket` (Basket API)  
2. `CreateOrder` (Ordering API)  
3. `GetOrder` (retrieve `DocumentNo`)  
4. `UpdateInventory` — sales order with line items  
5. `DeleteBasket`  

**Compensation:** On inventory failure → delete inventory document + delete order.

| File | Responsibility |
|------|----------------|
| `Controllers/CheckoutController.cs` | `POST api/checkout/{userName}` entry |
| `OrderManager/SagaOrderManager.cs` | Stateless saga implementation |
| `OrderManager/EOrderAction.cs`, `EOrderTransactionState.cs` | Triggers and states |
| `OrderManager/OrderResponse.cs` | Success/failure result |
| `HttpRepository/*HttpRepository.cs` | Typed HTTP clients to microservices |
| `Services/CheckoutService.cs` | Alternate imperative checkout (optional) |
| `MappingProfile.cs` | DTO mapping for saga |
| `Extensions/ServiceExtensions.cs` | HttpClient + Polly base URLs |

---

## 10. Web applications

### `WebHealthStatus`

| File | Responsibility |
|------|----------------|
| `Program.cs` | Registers Health Checks UI (in-memory storage) |
| `Controllers/HomeController.cs` | Redirects `/` → `/healthchecks-ui` |
| `Models/ErrorViewModel.cs` | MVC error page model |
| `Views/*`, `wwwroot/*` | Standard ASP.NET Core MVC static UI shell |

**Purpose:** Operational dashboard to monitor configured health endpoints (not business domain).

---

## 11. Communication patterns

| Pattern | Technology | Example in this solution |
|---------|------------|---------------------------|
| **External API** | HTTP via Ocelot | Client → Gateway → Product/Customer/Basket/Order/Inventory |
| **Sync service-to-service** | HttpClient + Polly | Saga → Basket/Order/Inventory APIs |
| **High-performance read** | gRPC | Basket → `Inventory.Grpc.GetStock` |
| **Async integration** | MassTransit + RabbitMQ | Basket checkout event → Ordering consumer |
| **Distributed transaction** | Saga + compensation | `SagaOrderManager` rollback order/inventory |
| **Background work** | Hangfire | Reminder emails via `Hangfire.API` |
| **Logging** | Serilog → Elasticsearch | All `Program.cs` hosts using `Serilogger` |

---

## 12. Local URLs & ports

### Via API Gateway (Development)

| Service | URL |
|---------|-----|
| Gateway | http://localhost:5000 |
| Product (through GW) | http://localhost:5000/api/products |
| Customer | http://localhost:5000/api/customers/{username} |
| Basket | http://localhost:5000/api/baskets |
| Orders | http://localhost:5000/api/v1/orders |

### Direct service ports (`launchSettings`)

| Service | Port |
|---------|------|
| OcelotApiGw | 5000 |
| Product.API | 5002 |
| Customer.API | 5003 |
| Basket.API | 5004 |
| Ordering.API | 5005 |
| Inventory.Product.API | 5006 |
| Inventory.Grpc | 5007 |
| Hangfire.API | 5008 |
| Saga.Orchestrator | 5009 |
| WebHealthStatus | 5010 |

### Docker tooling (from README)

| Tool | URL |
|------|-----|
| RabbitMQ management | http://localhost:15672 |
| Kibana | http://localhost:5601 |
| Portainer | http://localhost:9000 |

---

## 13. How to navigate the codebase

| If you need to… | Start here |
|-----------------|------------|
| Add a new public route | `ApiGateways/OcelotApiGw/ocelot.*.json` |
| Change shared DTOs | `BuildingBlocks/Shared/DTOs` |
| Add EF repository behavior | `Contracts` interface → `Infrastructure/Common` base → service repository |
| Add order use case (CQRS) | `Ordering.Application/Features/V1/Orders` |
| Change checkout messaging | `Basket.API` publish + `Ordering.API/EventBusConsumer` |
| Change orchestrated checkout | `Saga.Orchestrator/OrderManager/SagaOrderManager.cs` |
| Change stock read path | `Inventory.Grpc/Protos/stock.proto` + `Basket.API/GrpcServices` |
| Configure databases | Service `appsettings.json` + `Shared/Configurations/DatabaseSettings` |
| Run infrastructure only | `src/` → `docker-compose up` (see README) |

### Project reference cheat sheet

```
Ordering.API
  → Ordering.Application → Ordering.Domain
  → Ordering.Infrastructure → Contracts, Infrastructure, Shared
  → EventBus.MessageComponents

Basket.API → Infrastructure, Shared, EventBus.*, gRPC client

Product.API / Customer.API → Infrastructure, Shared

Saga.Orchestrator → Contracts (ISagaOrderManager), Shared DTOs, Infrastructure (Polly)

OcelotApiGw → Infrastructure (TokenService), Common.Logging
```

---

## Appendix A — Complete C# file index by project

Paths are relative to `src/`. Generated files under `obj/` (e.g. `StockGrpc.cs`) are omitted.

### Shared (35 files)

All under `BuildingBlocks/Shared/` — see [section 6.1](#61-shared--contracts-for-http-and-configuration) table.

### Contracts (22 files)

All under `BuildingBlocks/Contracts/` — see [section 6.2](#62-contracts--abstractions-no-implementations).

### Infrastructure (28 files)

All under `BuildingBlocks/Infrastructure/` — see [section 6.3](#63-infrastructure--default-implementations).

### Common.Logging (2 files)

`Serilogger.cs`, `LoggingDelegatingHandler.cs`

### EventBus.Messages (3 files)

`IIntegrationEvent.cs`, `IntegrationBaseEvent.cs`, `Events/IBasketCheckoutEvent.cs`

### EventBus.MessageComponents (2 files)

`Consumers/Basket/BasketCheckoutEvent.cs`, `Consumers/Basket/IBasketCheckoutConsumer.cs`

### OcelotApiGw (4 .cs files)

`Program.cs`, `Extensions/HostExtensions.cs`, `Extensions/ServiceExtensions.cs`, `Controllers/TokenController.cs`

### Saga.Orchestrator (18 .cs files)

`Program.cs`, `Extensions/*`, `Controllers/CheckoutController.cs`, `Controllers/HomeController.cs`, `MappingProfile.cs`, `OrderManager/*`, `Services/CheckoutService.cs`, `Services/Interfaces/ICheckoutService.cs`, `HttpRepository/*`

### Product.API (18 .cs files)

Includes `Program.cs`, controllers, entity, persistence, repository, extensions, migrations.

### Customer.API (17 .cs files)

Includes controllers, entity, persistence, repository, service layer, migrations.

### Basket.API (15 .cs files)

Includes controllers, entities, Redis repository, gRPC wrapper, email service, extensions.

### Ordering.Domain (5 .cs files)

`Entities/Order.cs`, domain events, domain exceptions.

### Ordering.Application (28 .cs files)

MediatR commands/queries, validators, behaviours, mapping, `OrdersDomainHandler.cs`.

### Ordering.Infrastructure (14 .cs files)

DbContext, repository, EF configuration, migrations.

### Ordering.API (6 .cs files)

`Program.cs`, controllers, `BasketCheckoutConsumer.cs`, extensions.

### Inventory.Product.API (12 .cs files)

Controllers, entity, service, seed, extensions, paging helper.

### Inventory.Grpc (6 .cs files)

`Program.cs`, gRPC service, Mongo repository, entity, extensions.

### Hangfire.API (7 .cs files)

`Program.cs`, scheduled job controller, background mail service, extensions.

### WebHealthStatus (3 .cs files)

`Program.cs`, `HomeController.cs`, `ErrorViewModel.cs`

---

## Appendix B — Design references in repo

- Architecture diagram: `resources/Tedu-Microservices-Solution_Architect.jpg`
- Run guide: root `README.md`
- Influences cited in README: eShopOnContainers, Clean Architecture (Jason Taylor), Ocelot docs

---

*Document generated from static analysis of the TEDU microservices solution. Update this file when adding projects or moving folders.*
