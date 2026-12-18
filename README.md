# .NET Software Engineer

### C# · ASP.NET Core · Backend Development · Distributed Systems · Azure

I build backend systems, REST APIs and business applications with **C#, .NET 10, ASP.NET Core, Entity Framework Core and SQL Server**. My engineering work focuses on reliable asynchronous processing, data consistency, maintainable architecture, observability and automated testing.

Experience in international IT and business operations helps me translate complex business requirements into practical software solutions and evaluate technical trade-offs.

Selected repositories showcase my own implementations of backend solutions developed as part of broader client projects.

## Flagship Project

### [ConferenceProFlow](https://github.com/AlanRacic/ConferenceProFlow) — Distributed Conference Registration and Seat Allocation

**Release [v1.0.0](https://github.com/AlanRacic/ConferenceProFlow/releases/tag/v1.0.0) · December 2026**

A distributed .NET 10 backend for conference registration, asynchronous seat allocation and event-driven analytics, drawing on my experience in international conference management.

The system accepts registrations while allocation services are temporarily unavailable, processes pending requests after recovery and prevents overbooking under concurrent demand.

- **Distributed architecture** — Three independently deployable .NET applications with service-owned SQL Server databases, RabbitMQ for operational messaging and Apache Kafka for analytics and event replay.
- **Reliability and consistency** — Transactional Outbox, Durable Inbox, idempotent message processing, optimistic concurrency and bounded retries.
- **Observability and performance** — Distributed tracing with OpenTelemetry and Jaeger, application metrics with Prometheus and Grafana, and performance analysis using k6 and SQL diagnostics.
- **Testing and delivery** — xUnit, Testcontainers, Docker Compose, local Kubernetes deployment, GitHub Actions and automated NuGet vulnerability auditing.

### Selected Engineering Results

| Result | Evidence |
|---|---|
| **424 passing automated tests** | 226 unit and 198 integration tests, with zero failures or skips in the [documented CI run](https://github.com/AlanRacic/ConferenceProFlow/actions/runs/47172910560). |
| **~87% lower sampled peak Outbox backlog** | Adaptive polling reduced the sampled peak from approximately 47 to 6 pending rows in a local comparison at five registrations per second. [Performance report](https://github.com/AlanRacic/ConferenceProFlow/blob/v1.0.0/docs/M4_5_FINAL_VALIDATION_REPORT.md) |
| **21/21 successful SQL validation checks** | Verified registration, allocation and analytics consistency following controlled Kubernetes recovery and an API restart. [Recovery report](https://github.com/AlanRacic/ConferenceProFlow/blob/v1.0.0/docs/M5_5_KUBERNETES_VALIDATION_REPORT.md) |

[Architecture and setup](https://github.com/AlanRacic/ConferenceProFlow) · [Technical walkthrough and source code map](https://github.com/AlanRacic/ConferenceProFlow/blob/v1.0.0/docs/PORTFOLIO_TECHNICAL_OVERVIEW.md) · [Outbox polling tests](https://github.com/AlanRacic/ConferenceProFlow/blob/v1.0.0/tests/ConferenceProFlow.Registration.UnitTests/Infrastructure/Outbox/OutboxPollingPolicyTests.cs) · [Release notes](https://github.com/AlanRacic/ConferenceProFlow/releases/tag/v1.0.0)

## Featured Backend and Cloud Project

### [EnterpriseOperationsAPI](https://github.com/AlanRacic/EnterpriseOperationsAPI) — ASP.NET Core Web API with Clean Architecture and Azure

A .NET 10 REST API for managing operational tasks, with role-based access control, distributed caching, resilient external integrations and automated cloud deployment.

- **Architecture and security** — Clean Architecture, dependency injection, ASP.NET Core Identity, role-based authorization and centralized exception handling.
- **Data access and consistency** — EF Core, SQL Server, server-side filtering and pagination, database indexing and optimistic concurrency using SQL Server rowversion.
- **Caching and resilience** — Redis and in-memory caching with version-based invalidation, resilient HttpClient integrations and background processing with Hangfire.
- **Testing and cloud delivery** — xUnit, Moq, SQL Server integration tests with Testcontainers, Docker and GitHub Actions CI/CD to Azure Container Apps and Azure SQL Database using OIDC authentication.

[Architecture and implementation](https://github.com/AlanRacic/EnterpriseOperationsAPI) · [Concurrency integration test](https://github.com/AlanRacic/EnterpriseOperationsAPI/blob/master/tests/EnterpriseOperations.IntegrationTests/OperationTasks/OperationTaskConcurrencyTests.cs) · [CI/CD workflows](https://github.com/AlanRacic/EnterpriseOperationsAPI/tree/master/.github/workflows)

## Engineering Toolkit

| Area | Technologies and practices |
|---|---|
| Backend development | C#, .NET 10, ASP.NET Core, REST APIs, Minimal APIs, MVC, background workers |
| Software architecture | Clean Architecture, SOLID principles, dependency injection, design patterns, event-driven architecture |
| Data and persistence | SQL Server, Entity Framework Core, LINQ, Code-First, Database-First, transactions, indexing, optimistic concurrency |
| Messaging and resilience | RabbitMQ, Apache Kafka, Transactional Outbox, Durable Inbox, idempotency, eventual consistency, retries and timeouts |
| Security and integration | ASP.NET Core Identity, JWT, role-based authorization, HttpClient, external API integration |
| Caching and observability | Redis, in-memory caching, OpenTelemetry, Jaeger, Prometheus, Grafana, structured logging, health checks |
| Testing and performance | xUnit, Moq, Testcontainers, integration testing, k6, SQL diagnostics |
| Cloud and delivery | Docker, Docker Compose, Kubernetes, GitHub Actions, GHCR, Azure Container Apps, Azure App Service, Azure SQL Database, OIDC |

## Other Selected Projects

| Project | Engineering focus |
|---|---|
| [WeatherGatewayAPI](https://github.com/AlanRacic/WeatherGatewayAPI) | External API integration, typed HttpClient, JWT authentication, DTO mapping and Azure App Service deployment |
| [WebShopMVC](https://github.com/AlanRacic/WebShopMVC) | E-commerce workflows, ASP.NET Core MVC, Identity, role-based administration, inventory management and Docker Compose |
| [MovieManagementAPI](https://github.com/AlanRacic/MovieManagementAPI) | REST API and separate MVC client, repository-based data access, server-side filtering, pagination and xUnit tests |
| [InvoiceManagementMVC](https://github.com/AlanRacic/InvoiceManagementMVC) | EF Core Database-First, SQL Server reverse engineering, relational data modeling and invoice calculations |
| [TodoListAPI](https://github.com/AlanRacic/TodoListAPI) | Authenticated REST APIs, ASP.NET Core Identity, per-user resource ownership and EF Core migrations |
