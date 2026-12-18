# DASSO — Architecture Decision Records

Approved decisions below are planning baselines; no implementation is implied. See [architecture](ARCHITECTURE.md) and [SRS](SRS.md).

## ADR-001 — Microservices instead of a modular monolith

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Four independently deployable services with explicit interfaces.

**Alternatives considered:** Modular monolith.

**Rationale:** Service ownership and independent deployment.

**Consequences:** Distributed consistency and operational overhead.

**Outstanding implementation details:** Service interface details.

## ADR-002 — Four core backend services

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Identity and Gateway, Tenancy, Finance and Notifications.

**Alternatives considered:** One service or a service per entity.

**Rationale:** Bounded responsibilities with manageable service count.

**Consequences:** Each service requires independent operations.

**Outstanding implementation details:** Detailed domain interfaces.

## ADR-003 — Monorepo repository

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Keep frontend, services, contracts, infrastructure and documentation together.

**Alternatives considered:** Separate repositories.

**Rationale:** A solo developer can coordinate changes and compatibility.

**Consequences:** Build automation must retain service independence.

**Outstanding implementation details:** CI path filters.

## ADR-004 — Database per service

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Each service owns a separate database and credentials.

**Alternatives considered:** Shared database with unrestricted access.

**Rationale:** Enforce ownership and independent schema evolution.

**Consequences:** Cross-service queries and foreign keys are unavailable.

**Outstanding implementation details:** Detailed schemas and roles.

## ADR-005 — One physical PostgreSQL instance initially

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Host the four logical databases on one PostgreSQL 17 instance.

**Alternatives considered:** Separate database servers.

**Rationale:** Reduce cost and operational burden.

**Consequences:** Shared infrastructure failure domain.

**Outstanding implementation details:** Capacity and recovery design.

## ADR-006 — UUID-based cross-service references

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Reference external entities by UUID and validate through interfaces or events.

**Alternatives considered:** Cross-database foreign keys.

**Rationale:** Preserve database ownership.

**Consequences:** Validation and eventual consistency require design.

**Outstanding implementation details:** Projection and reconciliation details.

## ADR-007 — REST-based synchronous communication

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Use authenticated versioned REST APIs for immediate interactions.

**Alternatives considered:** Direct database access or unapproved RPC infrastructure.

**Rationale:** Explicit interfaces with familiar tooling.

**Consequences:** Timeouts and dependency failures must be managed.

**Outstanding implementation details:** Endpoints and timeout budgets.

## ADR-008 — Transactional outbox with HTTP event delivery

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Commit business change and outbox locally; deliver events over authenticated HTTP at least once.

**Alternatives considered:** Message broker or best-effort in-memory delivery.

**Rationale:** Durability without an additional broker.

**Consequences:** Deduplication, replay and per-consumer delivery tracking required.

**Outstanding implementation details:** Payload schemas and worker configuration.

## ADR-009 — Saga-based distributed workflows

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Use local commits, durable events, retries and compensations.

**Alternatives considered:** Distributed database transactions.

**Rationale:** Maintain service autonomy and recoverable workflows.

**Consequences:** Eventual consistency and manual intervention may be needed.

**Outstanding implementation details:** Orchestration versus choreography.

## ADR-010 — Combined Identity and Gateway Service

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Identity authenticates and routes public application API traffic.

**Alternatives considered:** Separate gateway and identity services.

**Rationale:** Fewer operational components.

**Consequences:** Gateway is a critical dependency.

**Outstanding implementation details:** Routing and scaling details.

## ADR-011 — Session-based browser authentication

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Use Django database-backed sessions and Allauth Headless.

**Alternatives considered:** Browser JWT authentication.

**Rationale:** Matches approved browser security model.

**Consequences:** CSRF and cookie configuration are essential.

**Outstanding implementation details:** Session lifetime and recovery policies.

## ADR-012 — Signed internal credentials and scoped service authentication

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Use short-lived signed user credentials and scoped service credentials.

**Alternatives considered:** Trust private network or client-supplied headers.

**Rationale:** Services can verify caller identity and authorisation.

**Consequences:** Key distribution and rotation required.

**Outstanding implementation details:** Token format, algorithm and rotation.

## ADR-013 — Service-owned private local document storage

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Use private persistent VPS volumes through Django storage, owned by tenancy and finance.

**Alternatives considered:** Shared unrestricted files or object storage.

**Rationale:** Access isolation and manageable initial deployment.

**Consequences:** Backups and authorised retrieval are required.

**Outstanding implementation details:** Retention and recovery policies.

## ADR-014 — Single VPS deployment using Docker Compose

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Deploy initial services on one Ubuntu VPS with Caddy.

**Alternatives considered:** Kubernetes or multiple hosts.

**Rationale:** Appropriate initial scale and operational simplicity.

**Consequences:** No infrastructure-level high availability.

**Outstanding implementation details:** Provider, sizing and domain.

## ADR-015 — Cron and Django management commands

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Use scheduled commands and database-backed locking for jobs.

**Alternatives considered:** Celery and Redis.

**Rationale:** Small initial workload without additional infrastructure.

**Consequences:** Scheduling, retries and monitoring need careful implementation.

**Outstanding implementation details:** Schedules and worker limits.

## ADR-016 — Lightweight monitoring using UptimeRobot

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Use UptimeRobot, health checks, structured logs and job monitoring.

**Alternatives considered:** Full observability stack.

**Rationale:** Appropriate solo-developer operations.

**Consequences:** Less sophisticated telemetry.

**Outstanding implementation details:** Alert thresholds and endpoints.

## ADR-017 — Documenso as independently deployed conditional signing service

**Status:** Approved; production use subject to validation.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Tenancy integrates with optional separate Documenso via APIs and webhooks; production use gated.

**Alternatives considered:** Custom signature image or mandatory live signing.

**Rationale:** Selected platform while preserving physical workflow.

**Consequences:** Legal, licensing and certificate validation required.

**Outstanding implementation details:** Deployment and compliance verification.

## ADR-018 — Financial operations grouped within one service

**Status:** Approved.

**Context:** DASSO is a solo-developed property system initially serving eight apartments.

**Decision:** Finance owns billing, payments, deposits, expenses and receipts.

**Alternatives considered:** Separate services per financial feature.

**Rationale:** Atomic local financial operations and simpler consistency.

**Consequences:** Finance has a broader responsibility.

**Outstanding implementation details:** Detailed internal module boundaries.

## ADR-019 — One primary tenant per tenancy

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** An MVP tenancy has one primary tenant.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-020 — Tenant archival

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** Archive tenant records while preserving required history, subject to lawful retention.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-021 — Rental price history

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** Preserve official apartment rental price history.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-022 — Continuous tenancy on renewal

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** Keep the tenancy identifier on renewal and do not duplicate initial rent or deposit.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-023 — Initial communal charge

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** For a move-in after the first, the full initial charge is due on move-in.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-024 — Final communal charge

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** Charge the full communal amount for the final partial month.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-025 — Integer FCFA

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** Store monetary amounts as whole FCFA in BIGINT.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-026 — Payments and allocations

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** Keep payments separate from landlord-selected allocations.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-027 — Financial consistency

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** Confirm payments, allocations and relevant financial changes atomically within Finance.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-028 — Historical snapshots

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** Preserve signed contract and issued receipt snapshots.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-029 — Cross-service references

**Status:** Approved.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** Use UUID references and service interfaces rather than cross-database foreign keys.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-030 — Occupancy conflicts

**Status:** Approved; exclusion constraint implementation proposed.

**Context:** Preserve DASSO's tenancy and financial history across independent services.

**Decision:** Prevent concurrent conflicting occupancy commitments at the database level; proposed implementation uses date-range exclusion constraints.

**Alternatives considered:** Ad hoc application-only handling.

**Rationale:** Consistent records and auditable business operations.

**Consequences:** Detailed constraints, migrations and verification are required before implementation.

**Outstanding implementation details:** See [database draft](DATABASE.md).

## ADR-031 — Approved API baseline (consolidated)

**Status:** Approved as supplied; original decision grouping and supporting contract artifacts unavailable.

**Context:** The supplied reconciliation brief states there were 12 approved API decisions, but this repository contains no API specification or prior record identifying their exact boundaries. This consolidated record preserves the supplied decisions without inventing 12 historical ADRs.

**Decision:** Use REST with public `/api/v1/` and internal `/internal/v1/` routes; session authentication, CSRF protection and Allauth Headless at the browser boundary; and signed scoped credentials internally. Design contract-first using OpenAPI 3.0.3, drf-spectacular and openapi-typescript. Standardize JSON errors and pagination (default 20, maximum 100). Apply idempotency to sensitive and financial operations, secure uploads and expiring tenant links, HTTP polling rather than WebSockets, transactional outbox and durable inbox with versioned events, and explicit lifecycle actions rather than unrestricted state modification.

**Alternatives considered:** The original alternatives for the 12 decisions are unavailable; existing ADR-007, ADR-008, ADR-011 and ADR-012 remain applicable.

**Rationale:** Provide consistent interfaces, secure access and reliable distributed workflows across the approved service boundaries.

**Consequences:** Contracts, generation pipelines, error schemas, pagination and retry behaviours need implementation and validation; no implemented functionality is implied.

**Outstanding implementation details:** Recover the source and precise grouping of the original 12 decisions; create and approve the missing API specification, OpenAPI documents and event schemas. Specify token format, rotation, endpoint schemas and lifecycle details. Preserve ADR-001–030; this record refines rather than supersedes the compatible existing decisions.

