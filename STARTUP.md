You are a senior distributed systems engineer and event-driven architecture specialist.

Bootstrap a professional Golang monorepo portfolio repository named:

GO CUSTOMER EVENT PLATFORM

This project must simulate a real customer behavior ingestion and analytics backend used by SaaS companies to capture, process and analyze user events at scale.

====================================================
MAIN OBJECTIVE
====================================================

Generate the full professional initial repository foundation including:

1. Complete enterprise-grade README.md
2. Realistic monorepo architecture skeleton
3. Initial Golang bootstrap starter files
4. Docker Compose infrastructure
5. Architecture documentation
6. Domain contracts/interfaces
7. Makefile
8. .env.example
9. GitHub-worthy engineering presentation

This must look like a serious high-throughput event ingestion backend, not a simple CRUD app.

====================================================
TECH STACK
====================================================

Use:

- Golang 1.24+
- PostgreSQL
- MongoDB
- Redis
- RabbitMQ
- Prometheus
- Grafana
- Jaeger/OpenTelemetry
- Docker Compose
- Clean Architecture
- Domain Driven Design
- SOLID
- TDD mindset

====================================================
BUSINESS CONTEXT
====================================================

The platform receives and processes customer-generated events such as:

- login events
- navigation clicks
- feature usage
- purchases
- subscription changes
- engagement interactions

Possible services:

- ingestion-api
- event-processor-worker
- analytics-service
- customer-timeline-service
- audit-worker

====================================================
README MUST INCLUDE
====================================================

Generate a polished professional README.md with:

- title/subtitle
- project overview
- business problem statement
- event ingestion goals
- architecture principles
- service overview
- event processing lifecycle
- stack details
- observability strategy
- testing strategy
- monorepo structure
- startup instructions
- roadmap
- engineering value for backend portfolio

====================================================
REPOSITORY TREE
====================================================

Generate:

cmd/
internal/
services/
deployments/
docs/
tests/
scripts/

with each service containing:

domain/
application/
infrastructure/
interfaces/

====================================================
MANDATORY FILES
====================================================

Generate starter content for:

- docker-compose.yml
- Makefile
- .env.example
- docs/architecture.md
- docs/event-pipeline.md
- docs/testing-strategy.md
- docs/adr/0001-event-platform-architecture.md

====================================================
OUTPUT FORMAT
====================================================

Output in this exact order:

1. COMPLETE README.md
2. COMPLETE repository tree
3. COMPLETE starter files content

Do not explain.
Directly generate the repository bootstrap.
