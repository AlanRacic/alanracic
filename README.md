# .NET Software Engineer

### C# · ASP.NET Core · Backend Engineering · Distributed Systems · Azure

I build backend systems and business applications with **C#, .NET 10, ASP.NET Core, Entity Framework Core and SQL Server**. My independent projects focus on reliable APIs, asynchronous messaging, data consistency, observability, automated testing and containerized delivery.

My background in international IT and business leadership complements my software engineering work, bringing a practical understanding of business requirements, technical trade-offs, collaboration and long-term system maintainability.

## Flagship Project

### [ConferenceProFlow](https://github.com/AlanRacic/ConferenceProFlow) — Distributed .NET Backend

**Latest release: [v1.0.0](https://github.com/AlanRacic/ConferenceProFlow/releases/tag/v1.0.0) · December 2026**

A production-aware portfolio project inspired by conference operations: accepting registrations asynchronously, allocating limited seats without overbooking and maintaining an independent analytics projection across service boundaries.

- **Distributed architecture:** three independently deployable .NET applications, service-owned SQL databases, RabbitMQ operational messaging, Apache Kafka analytics and isolated bounded replay.
- **Reliability and consistency:** Transactional Outbox, Durable Inbox, at-least-once delivery, idempotent processing, optimistic concurrency and bounded retries.
- **Observability and performance:** OpenTelemetry, Jaeger, Prometheus, Grafana, k6 and SQL diagnostics.
- **Delivery and quality:** Docker, local Kubernetes, xUnit, Testcontainers, GitHub Actions and automated NuGet vulnerability auditing.

**Selected engineering results**

| Result | Evidence |
|---|---|
| **424 passing automated tests** | 226 unit and 198 integration tests; zero failures or skips in the [final CI run](https://github.com/AlanRacic/ConferenceProFlow/actions/runs/47172910560). |
| **~87% lower sampled peak Outbox backlog** | Approximately 47 to 6 pending rows in a local 5 registrations/s comparison; sampled backlog, not end-to-end latency. [Performance report](https://github.com/AlanRacic/ConferenceProFlow/blob/v1.0.0/docs/M4_5_FINAL_VALIDATION_REPORT.md) |
| **21/21 successful SQL validation checks** | Following controlled Kubernetes recovery and Registration API restart. [Recovery report](https://github.com/AlanRacic/ConferenceProFlow/blob/v1.0.0/docs/M5_5_KUBERNETES_VALIDATION_REPORT.md) |

[Architecture & setup](https://github.com/AlanRacic/ConferenceProFlow) · [Technical walkthrough & source code map](https://github.com/AlanRacic/ConferenceProFlow/blob/v1.0.0/docs/PORTFOLIO_TECHNICAL_OVERVIEW.md) · [Release notes](https://github.com/AlanRacic/ConferenceProFlow/releases/tag/v1.0.0)

## Featured Backend & Cloud Project

### [EnterpriseOperationsAPI](https://github.com/AlanRacic/EnterpriseOperationsAPI)

ASP.NET Core Web API applying production-oriented patterns for maintainability, API security, integration resilience and cloud delivery.

- Clean Architecture, ASP.NET Core Identity, role-based authorization, EF Core / SQL Server, pagination, indexing and optimistic concurrency.
- Redis and in-memory caching with version-based invalidation, resilient `HttpClient` integration, Hangfire, OpenTelemetry and health checks.
- xUnit, Moq, SQL Server Testcontainers integration tests and Docker; automated container deployment to Azure Container Apps with Azure SQL persistence, GitHub Actions, GHCR and OIDC federation.

## Engineering Toolkit

| Area | Technologies and practices |
|---|---|
| Backend & architecture | C#, .NET 10, ASP.NET Core, REST APIs, Minimal APIs, MVC, Clean Architecture, dependency injection, background workers |
| Data & consistency | SQL Server, EF Core, LINQ, Code-First, Database-First, transactions, indexing, optimistic concurrency |
| Messaging & resilience | RabbitMQ, Apache Kafka, Transactional Outbox, Durable Inbox, idempotency, eventual consistency, retries and timeouts |
| Security & integration | ASP.NET Core Identity, JWT, role-based authorization, Redis, in-memory caching, `HttpClient`, external API integration |
| Observability & performance | OpenTelemetry, Jaeger, Prometheus, Grafana, structured logging, health checks, k6 |
| Testing & delivery | xUnit, Moq, Testcontainers, Docker, Docker Compose, Kubernetes, GitHub Actions, GHCR, Azure Container Apps, Azure SQL, OIDC |

## Other Selected Projects

| Project | Focus |
|---|---|
| [WeatherGatewayAPI](https://github.com/AlanRacic/WeatherGatewayAPI) | External API integration, typed `HttpClient`, JWT authorization, DTO mapping and Azure App Service deployment. |
| [WebShopMVC](https://github.com/AlanRacic/WebShopMVC) | E-commerce workflows, ASP.NET Core MVC, Identity, role-based administration, SQL Server and Docker Compose. |
| [MovieManagementAPI](https://github.com/AlanRacic/MovieManagementAPI) | Multi-project REST API and MVC client, repository-based data access, database-side filtering, sorting, pagination and xUnit tests. |

Additional projects: [InvoiceManagementMVC](https://github.com/AlanRacic/InvoiceManagementMVC) — EF Core Database-First and relational business logic; [TodoListAPI](https://github.com/AlanRacic/TodoListAPI) — authenticated APIs and per-user resource ownership.

## Connect

Open to .NET backend and software engineering opportunities.

[LinkedIn](https://www.linkedin.com/in/alanracic) · [Email](mailto:alan.racic@gmail.com)
