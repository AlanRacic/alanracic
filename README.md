# .NET Software Engineer

I build backend services and business applications with **C#, .NET 10, ASP.NET Core, EF Core and SQL Server**. I focus on how systems handle concurrent updates, duplicate messages and temporary outages.

My background in international conference management shapes the problems I choose to solve. Some repositories also feature components I designed and implemented as part of larger client projects.

## Explore the projects

| Project | Try it in your browser |
| --- | --- |
| [ConferenceProFlow](https://github.com/AlanRacic/ConferenceProFlow) | [Explore the interactive simulation](https://alanracic.github.io/ConferenceProFlow/) and see what happens when the allocation worker goes offline. |
| [EnterpriseOperationsAPI](https://github.com/AlanRacic/EnterpriseOperationsAPI) | [Open Task Explorer](https://ca-enterpriseoperations-dev.whitebeach-8d6d1664.italynorth.azurecontainerapps.io/) to filter sample tasks and inspect the JSON response in a read-only Azure demo. |
| [WeatherGatewayAPI](https://github.com/AlanRacic/WeatherGatewayAPI) | [Get current weather for Zagreb](https://weathergatewayapi-a8hqgeavazg6a5c3.italynorth-01.azurewebsites.net/api/demo/weather?city=Zagreb) from a live Azure App Service endpoint backed by OpenWeather. |

## ConferenceProFlow · Distributed seat allocation

A registration can arrive while the allocation worker is offline. I designed the API to record the request as pending so the participant can check the outcome after recovery without registering again.

RabbitMQ carries seat requests and decisions. Each service uses its own SQL database, with transactional outboxes and durable inboxes to handle retries and duplicate deliveries. Apache Kafka lets the analytics worker process and replay finalized registrations independently.

- **Capacity under contention.** The [SQL Server integration test](https://github.com/AlanRacic/ConferenceProFlow/blob/master/tests/ConferenceProFlow.Allocation.IntegrationTests/Processing/AllocationConcurrencyIntegrationTests.cs#L153) processes 100 requests for 10 seats with up to eight parallel operations. It verifies 10 confirmations, 90 rejections and exactly 10 reserved seats.
- **Performance investigation.** In a [local k6 comparison](https://github.com/AlanRacic/ConferenceProFlow/blob/master/docs/M4_5_FINAL_VALIDATION_REPORT.md), the sampled peak outbox backlog fell from about 47 rows to 6 after I adjusted polling. End-to-end P95 latency improved only slightly.
- **Automated testing.** [All 424 tests passed](https://github.com/AlanRacic/ConferenceProFlow/actions/runs/50518829491) across five test projects, with no skips.

[Run the .NET services locally](https://github.com/AlanRacic/ConferenceProFlow#run-the-local-demo) · [Review the architecture](https://github.com/AlanRacic/ConferenceProFlow/blob/master/docs/PORTFOLIO_TECHNICAL_OVERVIEW.md) · [See the Kubernetes recovery results](https://github.com/AlanRacic/ConferenceProFlow/blob/master/docs/M5_5_KUBERNETES_VALIDATION_REPORT.md)

## EnterpriseOperationsAPI · Concurrent task updates

When two people edit the same task, the first save succeeds. If the second editor submits the old version, the API returns `409 Conflict` and preserves the first edit. The [integration test](https://github.com/AlanRacic/EnterpriseOperationsAPI/blob/master/tests/EnterpriseOperations.IntegrationTests/OperationTasks/OperationTaskConcurrencyTests.cs) exercises this through ASP.NET Core against SQL Server.

The authenticated API uses ASP.NET Core Identity, role-based authorization and versioned Redis cache invalidation. GitHub Actions deploys the application to Azure Container Apps. The public explorer uses fictional data held in memory.

## WeatherGatewayAPI · External API resilience

A single request resolves a city to coordinates and retrieves current conditions from OpenWeather. I use a typed HTTP client, timeouts, retries for transient failures and a circuit breaker to handle upstream disruptions.

## Other selected projects

| Project | Engineering focus |
| --- | --- |
| [WebShopMVC](https://github.com/AlanRacic/WebShopMVC) | Transactional checkout, inventory updates and optimistic concurrency |
| [MovieManagementAPI](https://github.com/AlanRacic/MovieManagementAPI) | REST API and separate MVC client with server-side filtering and pagination |
| [InvoiceManagementMVC](https://github.com/AlanRacic/InvoiceManagementMVC) | EF Core Database-First, relational modeling and invoice calculations |
| [TodoListAPI](https://github.com/AlanRacic/TodoListAPI) | ASP.NET Core Identity and per-user access to tasks |

## Tools I use

- **Testing and diagnostics** — xUnit, Testcontainers, k6, OpenTelemetry, Jaeger, Prometheus and Grafana
- **Delivery and infrastructure** — Docker Compose, Kubernetes, GitHub Actions, Azure Container Apps, Azure App Service and Azure SQL Database
