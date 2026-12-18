# DASSO — Microservices Architecture Specification

## Document control

Version 1.0. Status: approved architecture; implementation and production validation pending. Owner: solo developer. This is a design baseline, not a description of an operational system. See [SRS](SRS.md) and [architecture decisions](DECISIONS.md).

## Table of contents

[Architecture overview](#architecture-overview) · [System context](#system-context-and-microservice-architecture) · [Service decomposition](#service-decomposition) · [Database architecture](#database-architecture) · [Communication](#inter-service-communication) · [Events](#business-event-architecture) · [Distributed transactions](#distributed-transaction-management) · [Security](#authentication-and-security-architecture) · [Workflows](#business-workflow-sequence-diagrams) · [Storage](#document-storage-architecture) · [Repository](#repository-architecture) · [Deployment](#deployment-architecture) · [Monitoring](#monitoring-and-observability) · [Testing](#testing-architecture) · [Roadmap](#proposed-implementation-order) · [Deferred decisions](#deferred-decisions)

## Architecture objectives and constraints

Provide independently deployable services with explicit ownership and reliable financial workflows, suitable for a solo developer and eight apartments. Avoid unapproved infrastructure, public access to private services and cross-service database access.


## System context and microservice architecture

```mermaid
flowchart LR
  subgraph Public["Public entry points"]
    L[Landlord browser] --> C[Caddy]
    T[Tenant browser] --> C
    C --> F[React frontend]
    C --> I[Identity and Gateway]
  end
  subgraph Private["Private services"]
    I -->|REST| TS[Tenancy]
    I -->|REST| FS[Finance]
    I -->|REST| NS[Notifications]
    TS <-->|REST| FS
    FS <-->|REST| NS
    TS -.->|Outbox and HTTP events| FS
    TS -.->|Outbox and HTTP events| NS
    FS -.->|Outbox and HTTP events| NS
  end
  subgraph Data["Private persistent storage"]
    subgraph PG["PostgreSQL 17 instance"]
      ID[(dasso_identity)]
      TD[(dasso_tenancy)]
      FD[(dasso_finance)]
      ND[(dasso_notifications)]
    end
    TV[Tenancy document volume]
    FV[Finance document volume]
  end
  I --> ID
  TS --> TD
  FS --> FD
  NS --> ND
  TS --> TV
  FS --> FV
  NS -->|Brevo API| B[Brevo]
  TS <-->|API and verified webhook| D[Optional Documenso deployment]
  U[UptimeRobot] -->|Safe public check| C
```

## Communication and authentication flows

```mermaid
sequenceDiagram
  participant B as Browser
  participant G as Identity and Gateway
  participant S as Private service
  B->>G: Session cookie and CSRF token
  G->>G: Authenticate and authorise; strip untrusted identity headers
  G->>S: REST request with short-lived signed scoped identity
  S->>S: Verify issuer, audience, signature, expiry and permissions
  S-->>G: Response with correlation ID
  G-->>B: Response
```

```mermaid
sequenceDiagram
  participant P as Publisher
  participant DB as Publisher database
  participant W as Outbox worker
  participant C as Consumer
  participant CD as Consumer database
  P->>DB: Commit business change and outbox event atomically
  W->>DB: Lock pending delivery
  W->>C: Authenticated HTTP event, at least once
  C->>CD: Deduplicate and durably accept or complete
  C-->>W: Acknowledge after durable acceptance
  W->>DB: Record per-consumer delivery status
  Note over W,C: Retry failures and support controlled replay
```

## Business workflow sequence diagrams

### New tenancy and physical signing

```mermaid
sequenceDiagram
  actor L as Landlord
  actor T as Tenant
  participant G as Identity gateway
  participant S as Tenancy
  participant F as Finance
  participant N as Notifications
  L->>G: Authenticate, register tenant and select apartment
  G->>S: Generate and approve contract
  S-->>F: ContractApproved event
  F->>F: Prepare initial rent and deposit obligations
  S-->>N: SigningRequested event
  N-->>T: Agreement and secure upload link
  T->>S: Upload physically signed page through gateway
  S->>S: Validate file
  L->>S: Verify upload and complete landlord signature
  S->>S: Archive complete agreement and pages
  L->>F: Record and allocate required payments
  L->>S: Activate when approved conditions are satisfied
  S-->>F: TenancyActivated event
  F->>F: Establish subsequent obligations
```

### Payment and receipt

```mermaid
sequenceDiagram
  actor L as Landlord
  participant G as Gateway
  participant F as Finance
  participant O as Finance outbox
  participant N as Notifications
  participant B as Brevo
  L->>G: Record payment and select allocations
  G->>F: Confirm payment
  F->>F: Validate and atomically update balances
  F->>O: Persist event with transaction
  F->>F: Generate receipt asynchronously
  F->>O: Persist ReceiptGenerated
  O-->>N: Deliver ReceiptGenerated
  N->>F: Retrieve authorised receipt
  N->>B: Send receipt
  N->>N: Track delivery and retry failures
```

### Reminders

```mermaid
sequenceDiagram
  participant C as Cron
  participant F as Finance
  participant N as Notifications
  participant B as Brevo
  C->>F: Run scheduled command
  F->>F: Evaluate timing and outstanding balances
  F-->>N: PaymentReminderRequested
  N->>F: Revalidate settlement where necessary
  N->>B: Send localised reminder if still due
  N->>N: Record delivery status
```

### Security deposit refund

```mermaid
sequenceDiagram
  actor L as Landlord
  participant T as Tenancy
  participant F as Finance
  participant N as Notifications
  L->>T: Close tenancy
  Note over L: Conduct property inspection outside DASSO
  L->>F: Record approved deductions and refund
  F->>F: Calculate balance and preserve audit history
  F-->>N: DepositRefunded
  N-->>L: Relevant notification and delivery status
```

## Deployment topology

```mermaid
flowchart TB
  U[Users and UptimeRobot] --> C
  subgraph VPS["Single Ubuntu VPS / Docker Compose"]
    C[Caddy and static frontend] --> G[Identity gateway container]
    G --> T[Tenancy API]
    G --> F[Finance API]
    G --> N[Notifications API]
    T --> TW[Tenancy worker and cron]
    F --> FW[Finance worker and cron]
    N --> NW[Notifications worker and cron]
    G --> PG[(PostgreSQL: four separate databases)]
    T --> PG
    F --> PG
    N --> PG
    T --> TV[Private tenancy volume]
    F --> FV[Private finance volume]
    D[Optional Documenso deployment]
  end
  N --> B[Brevo]
  T <--> D
```

The single VPS and PostgreSQL instance are single points of failure; independent deployment is not high availability. Database ownership is represented by the four named databases in the architecture diagram above.

## Architecture overview

The approved architecture is a microservices architecture consisting of four independently deployable Django backend services, a React frontend and supporting infrastructure.

The application is being developed by a solo developer and initially manages eight residential apartments in Douala, Cameroon.

The architecture must provide meaningful service independence while avoiding unnecessary operational complexity.

### Approved architectural decisions

| Component | Decision |
|---|---|
| Architecture | Microservices |
| Number of core backend services | Four |
| Repository strategy | Monorepo |
| Backend language | Python 3.13 |
| Backend framework | Django 5.2 LTS |
| API framework | Django REST Framework |
| Database | PostgreSQL 17 |
| Database ownership | Database per service |
| Physical database hosting | One PostgreSQL instance initially |
| Record identifiers | UUIDs |
| Synchronous communication | REST APIs |
| Asynchronous communication | PostgreSQL transactional outbox and HTTP event delivery |
| Distributed workflows | Saga pattern |
| API Gateway | Combined with Identity Service |
| Browser authentication | Django session-based authentication |
| Internal authentication | Short-lived signed tokens and scoped service credentials |
| Document storage | Service-owned private VPS storage |
| Scheduled tasks | Cron |
| Background processing | Django management commands |
| Deployment | Single Linux VPS with Docker Compose |
| Reverse proxy | Caddy |
| Email delivery | Brevo |
| Electronic signatures | Documenso, subject to production approval |
| External monitoring | UptimeRobot |

Do not introduce Kubernetes, Kafka, RabbitMQ, Celery, Redis, service meshes or additional infrastructure without explicit approval.

---

## Service decomposition

### Identity and Gateway Service

Service name: `identity`

Responsibilities:

- Landlord authentication.
- Login and logout.
- Password recovery.
- Session management.
- User account management.
- Role and permission management.
- TOTP-based multi-factor authentication.
- Recovery codes.
- Authentication rate limiting.
- API request routing.
- Internal authentication credential issuance.
- Request authorisation.
- Request correlation identifiers.
- Security-related audit logging.
- Controlled routing of tenant-facing upload links and external webhooks.

Technology:

- Python 3.13.
- Django 5.2 LTS.
- Django REST Framework.
- Django Allauth Headless.
- Argon2id.
- TOTP.
- PostgreSQL.
- Gunicorn.
- uv.

Owned database:

`dasso_identity`

Owned data:

- Users.
- Roles.
- Permissions.
- Authentication sessions.
- MFA configuration.
- Recovery codes.
- Authentication audit records.

The Identity and Gateway Service shall be the primary authenticated entry point for application API requests.

Do not duplicate landlord authentication systems across the other services.

### Property and Tenancy Service

Service name: `tenancy`

Responsibilities:

- Property management.
- Apartment management.
- Apartment specifications.
- Official rental prices.
- Tenant registration.
- Tenant information management.
- Occupancy tracking.
- Historical tenancy onboarding.
- Tenancy agreement generation.
- Contract templates.
- Contract template versioning.
- Contract approval.
- Physical signing workflows.
- Secure tenant signature uploads.
- Landlord verification of signed documents.
- Electronic signature integration.
- Documenso integration.
- Contract lifecycle management.
- Tenancy activation.
- Tenancy renewals.
- Tenancy termination.
- Historical contract preservation.
- Contract document storage.

Technology:

- Python 3.13.
- Django 5.2 LTS.
- Django REST Framework.
- PostgreSQL.
- docxtpl.
- LibreOffice Headless.
- num2words.
- Documenso.
- Gunicorn.
- uv.

Owned database:

`dasso_tenancy`

Owned data:

- Properties.
- Apartments.
- Apartment specifications.
- Tenant profiles.
- Official rental prices.
- Tenancy agreements.
- Contract templates.
- Contract versions.
- Contract documents.
- Signature requests.
- Uploaded signature pages.
- Signature verification records.
- Tenancy lifecycle records.
- Occupancy history.
- Tenancy-related audit records.

This service is the authoritative source for property, apartment, tenant and contractual information.

It shall not directly create or modify financial transactions in the Financial Service database.

### Financial Service

Service name: `finance`

Responsibilities:

- Initial advance rent obligations.
- Quarterly rental obligations.
- Monthly communal charge obligations.
- Security deposit obligations.
- Payment scheduling.
- Payment recording.
- Payment confirmation.
- Manual payment allocation.
- Partial payments.
- Overpayments and unallocated credit.
- Outstanding balances.
- Overdue payment detection.
- Payment corrections and reversals.
- Security deposit management.
- Deposit deductions and refunds.
- Expense management.
- Shared expense allocation.
- Recurring expense budgets.
- Electronic receipt generation.
- Financial reporting.
- Profitability calculations.
- Cash flow analysis.
- Apartment-level financial analytics.
- Expected versus received income.
- Financial audit records.

Technology:

- Python 3.13.
- Django 5.2 LTS.
- Django REST Framework.
- PostgreSQL.
- WeasyPrint.
- Cron.
- Django management commands.
- PostgreSQL transactional outbox.
- Gunicorn.
- uv.

Owned database:

`dasso_finance`

Owned data:

- Financial obligations.
- Payment schedules.
- Payments.
- Payment allocations.
- Financial adjustments.
- Payment reversals.
- Security deposits.
- Deposit transactions.
- Expense categories.
- Expenses.
- Expense allocations.
- Recurring expense budgets.
- Receipts.
- Necessary financial reporting projections.
- Financial audit records.

The Financial Service is the authoritative source for all monetary transactions, balances and financial reporting.

Keep closely related financial operations within this service so that payment confirmation, payment allocation and balance updates can be completed atomically within a single database transaction.

Do not split billing, payments, deposits, expenses and receipts into separate microservices during the MVP.

### Notification Service

Service name: `notifications`

Responsibilities:

- Transactional email delivery.
- Brevo API integration.
- Tenant signing invitations.
- Physical signing instructions.
- Secure upload link delivery.
- Upcoming rent reminders.
- Overdue rent reminders.
- Communal charge reminders.
- Payment confirmation emails.
- Electronic receipt delivery.
- Contract status notifications.
- Notification templates.
- English and French email templates.
- Notification history.
- Email delivery tracking.
- Retry processing.
- Duplicate notification prevention.
- Delivery failure monitoring.
- Brevo webhook handling.

Technology:

- Python 3.13.
- Django 5.2 LTS.
- Django REST Framework.
- PostgreSQL.
- Brevo REST API.
- Cron.
- Django management commands.
- PostgreSQL transactional outbox.
- Gunicorn.
- uv.

Owned database:

`dasso_notifications`

Owned data:

- Notifications.
- Notification templates.
- Notification jobs.
- Email delivery attempts.
- Delivery statuses.
- Provider message references.
- Notification preferences where applicable.
- Notification processing history.
- Notification audit records.

The Notification Service shall not calculate authoritative rent balances or determine whether financial obligations have been settled.

The Financial Service shall remain responsible for those decisions.

---

## Frontend architecture

The application shall have one React frontend communicating with the Identity and Gateway Service.

Approved frontend stack:

- React.
- TypeScript.
- Vite.
- Node.js 24 LTS.
- npm.
- Tailwind CSS.
- shadcn/ui.
- Lucide React.
- React Router.
- TanStack Query.
- React Hook Form.
- Zod.
- Recharts.
- i18next.
- react-i18next.

The frontend shall provide:

- Landlord dashboard.
- Apartment management.
- Tenant management.
- Contract management.
- Payment management.
- Expense management.
- Financial analytics.
- Notification management.
- Account settings.
- Limited tenant-facing signature upload interfaces.

French shall be the default application language, with English available.

The frontend shall not communicate directly with private backend services.

Browser requests shall use the public application gateway, preferably under the same origin.

Authoritative business rules and financial calculations shall reside in backend services.

---

## High-level architecture

The system architecture includes:

- Landlord and tenant browsers.
- Caddy reverse proxy.
- React frontend.
- Identity and Gateway Service.
- Property and Tenancy Service.
- Financial Service.
- Notification Service.
- Internal REST communication.
- Transactional outbox event delivery.
- PostgreSQL.
- Separate service-owned databases.
- Service-owned private document storage.
- Brevo.
- Documenso.
- UptimeRobot.

The system diagram distinguishes public entry points, private services, persistent storage and external providers.

The gateway shall route authenticated requests to the appropriate services.

Tenant-facing upload routes shall use restricted, purpose-specific authorisation rather than landlord accounts.

Documenso is a separate optional third-party deployment component, not one of the four core DASSO microservices.

---

## Database architecture

The [database specification](DATABASE.md) documents proposed dictionaries and ERDs. Approved rules include one primary tenant per tenancy, tenant archival subject to lawful retention, official price history, continuous tenancy identifiers through renewal, and full initial and final partial-month communal charges; the first charge is due on a mid-month move-in date. Four independently owned databases and cross-service UUID references remain the architectural baseline.

Use the Database-per-Service pattern.

Initially, deploy one PostgreSQL 17 instance containing four logically independent databases.

| Database | Owning service |
|---|---|
| dasso_identity | Identity and Gateway |
| dasso_tenancy | Property and Tenancy |
| dasso_finance | Financial |
| dasso_notifications | Notification |

Each service shall:

- Have its own database.
- Have its own database credentials.
- Maintain independent database migrations.
- Own its database schema.
- Control access to its business data.
- Maintain local relational integrity.

Services must not directly query or modify databases owned by other services.

Use restricted PostgreSQL roles and database permissions to enforce this separation.

### Cross-service references

Use UUIDs to reference entities across services.

For example:

- Financial records may reference `tenant_id`.
- Financial obligations may reference `tenancy_id`.
- Receipts may reference `apartment_id`.
- Notifications may reference `payment_id`.

These references shall not use cross-database foreign keys.

Validate cross-service references through approved APIs, received business events or appropriately maintained local projections.

Where a service maintains a local copy of data owned elsewhere, document the authoritative owner, update mechanism and consistency expectations.

Historical financial and contractual snapshots shall not be overwritten simply because the authoritative tenant or apartment information changes.

Do not design the final database tables or ERDs during this task.

---

## Inter-service communication

Use two primary communication methods.

### Synchronous communication

Use REST APIs over HTTP within the private Docker network.

Suitable use cases include:

- Fetching current tenancy information.
- Validating cross-service identifiers.
- Retrieving authorised documents.
- Checking payment settlement.
- Performing operations requiring immediate responses.

Requirements:

- Explicit API contracts.
- API versioning.
- Appropriate authentication.
- Request timeouts.
- Consistent error responses.
- Correlation identifiers.
- Controlled retries where safe.
- Appropriate handling of unavailable dependencies.

Do not blindly retry state-changing requests without idempotency protection.

Avoid unnecessary synchronous request chains.

### Asynchronous communication

Use:

- PostgreSQL transactional outboxes.
- Django management commands.
- Cron scheduling.
- HTTP-based internal event delivery.

When a service performs a business transaction requiring an event, it shall save the business change and corresponding outbox record within the same local database transaction.

Background processes shall deliver pending events to the appropriate consuming services.

Requirements:

- Durable event storage.
- Database-backed job locking.
- Unique event identifiers.
- Idempotent event processing.
- Durable consumer-side deduplication.
- Retry handling.
- Failed event tracking.
- Controlled replay.
- Delivery acknowledgement.
- Event schema versioning.
- Protection against concurrent duplicate processing.

The delivery model shall assume at-least-once delivery rather than claiming exactly-once delivery.

An event shall only be acknowledged as successfully processed after the consumer has durably accepted or completed the required operation.

For events with multiple consumers, delivery status shall be tracked independently for each consumer.

Define the architectural approach without implementing the outbox tables or delivery endpoints.

---

## Business event architecture

Document the following initial event catalogue.

| Event | Publisher | Consumer |
|---|---|---|
| TenantUpdated | Tenancy | Finance, Notifications |
| ContractApproved | Tenancy | Finance |
| SigningRequested | Tenancy | Notifications |
| ContractSigned | Tenancy | Notifications |
| TenancyActivated | Tenancy | Finance |
| TenancyRenewed | Tenancy | Finance |
| TenancyTerminated | Tenancy | Finance |
| PaymentConfirmed | Finance | Relevant workflow consumers |
| ReceiptGenerated | Finance | Notifications |
| PaymentReminderRequested | Finance | Notifications |
| DepositRefunded | Finance | Notifications |

This is the initial event catalogue and may be expanded during detailed API and workflow design.

Each event should contain appropriate metadata, including:

- Event ID.
- Event type.
- Schema version.
- Source service.
- Occurrence timestamp.
- Correlation ID.
- Relevant entity identifiers.
- Necessary business payload.

Where appropriate, include aggregate versions or equivalent mechanisms to handle out-of-order events.

Avoid including unnecessary tenant identity information in event payloads.

Store event schema definitions under the proposed root `contracts/events/` directory during future implementation.

---

## Distributed transaction management

Use the Saga pattern for workflows spanning multiple service-owned databases.

Do not rely on distributed database transactions or cross-service foreign keys.

Each service shall commit its own local transactions independently.

Cross-service workflows shall use:

- Explicit workflow states.
- Durable business events.
- Idempotent commands.
- Retryable operations.
- Appropriate compensating actions.
- Manual intervention where required.

Failure handling requirements:

| Scenario | Required behaviour |
|---|---|
| Contract approved but financial setup fails | Retain the contract and retry financial setup |
| Payment confirmed but receipt generation fails | Preserve payment and retry receipt generation |
| Receipt generated but email delivery fails | Preserve receipt and retry delivery |
| Duplicate event received | Do not repeat the business operation |
| Financial Service unavailable | Display the relevant functionality as temporarily unavailable |
| Conflicting apartment tenancy | Reject the conflicting tenancy |
| Contract cancelled after payment | Record authorised financial adjustments or refunds |
| Invalid signature upload | Reject the upload and allow resubmission |

Compensating actions must not silently delete historical financial records.

The exact Saga orchestration or choreography strategy shall be finalised during detailed workflow design.

---

## Authentication and security architecture

### Browser authentication

Use:

- Django Allauth Headless.
- Django session authentication.
- Argon2id password hashing.
- TOTP-based MFA.
- Recovery codes.
- Secure and HttpOnly cookies.
- CSRF protection.
- Authentication rate limiting.

Do not store authentication JWTs in browser local storage.

### Gateway-to-service authentication

Use short-lived, signed internal credentials.

Internal credentials shall support appropriate:

- Issuer validation.
- Audience validation.
- Expiration validation.
- Signature verification.
- User identity.
- Relevant permission or scope information.

Prefer asymmetric signing so that downstream services can verify credentials without possessing the gateway's private signing key.

The exact token format, signing algorithm and key rotation mechanism shall be specified during detailed security design.

The gateway shall remove or overwrite untrusted client-supplied identity headers.

### Service-to-service authentication

Use scoped service credentials for internal communication and event delivery.

Services shall validate:

- Calling service identity.
- Appropriate service permissions.
- Credential validity.
- Requested operation authorisation.

Do not assume that being connected to the private Docker network is sufficient authentication.

### Tenant-facing access

Tenants shall not require permanent accounts.

Provide secure, expiring and purpose-specific links for:

- Contract review.
- Physical signing instructions.
- Signature page uploads.
- Electronic signing when approved.

Secure upload links shall be restricted to the relevant contract and authorised operation.

### Additional security requirements

- HTTPS for external communication.
- Private backend service networking.
- Private PostgreSQL access.
- Secure credential management.
- Authenticated external webhooks.
- File upload validation.
- Restricted document downloads.
- Sensitive information redaction in logs.
- Service-level audit logging.

Do not expose internal backend service ports directly to the public internet.

---

## Core business workflows

The following workflows describe the intended interactions.

### New tenant and tenancy agreement

1. Landlord authenticates.
2. Landlord registers the tenant.
3. Landlord selects an available apartment.
4. Tenancy Service generates the contract.
5. Landlord reviews and approves it.
6. Tenancy Service publishes ContractApproved.
7. Financial Service prepares the initial rent and deposit obligations.
8. Notification Service sends signing instructions.
9. Tenant submits the signed page.
10. Landlord reviews and verifies the signature.
11. Required payments are recorded and allocated.
12. Tenancy Service activates the tenancy when approved conditions are satisfied.
13. Financial Service establishes subsequent payment obligations.
14. Notification Service delivers applicable receipts and reminders.

Ensure that initial rent and deposit obligations can be recorded at signing rather than only after tenancy activation.

Exact activation prerequisites and exceptional circumstances shall remain consistent with the SRS.

### Payment confirmation and receipt generation

1. Landlord records an externally received payment.
2. Landlord selects the payment allocations.
3. Financial Service validates the allocations.
4. Financial Service confirms the payment atomically.
5. Outstanding balances are updated.
6. An outbox event is saved.
7. A background process generates the receipt.
8. ReceiptGenerated is delivered to Notification Service.
9. Notification Service retrieves the authorised receipt.
10. Brevo delivers the receipt.
11. Delivery status is recorded.

Email or document-generation failures must not invalidate a confirmed payment.

### Automated payment reminders

1. Cron triggers Financial Service management commands.
2. Financial Service evaluates applicable obligations.
3. Financial Service determines outstanding balances and payment timing.
4. Applicable reminder events are created.
5. Events are delivered to Notification Service.
6. Notification Service prepares the appropriate language template.
7. Relevant settlement information is revalidated where necessary.
8. Brevo sends the notification.
9. Delivery status is recorded.

Prevent unnecessary reminders for settled obligations.

### Physical contract signing

Document:

- Contract generation.
- Landlord approval.
- Tenant signing instructions.
- Secure upload link.
- Tenant upload of the scanned signed page.
- File validation.
- Landlord verification.
- Landlord signature completion.
- Archival of the complete agreement and signed pages.
- Tenancy activation.

### Security deposit refund

Document:

- Tenancy closure.
- Landlord's external property inspection.
- Recording approved deductions.
- Calculation of refundable balance.
- Recording the refund.
- Financial audit history.
- Relevant tenant notification.

---

## Document storage architecture

Use private service-owned storage on the VPS through persistent Docker volumes and Django's storage abstraction.

Proposed storage structure:

    private-storage/
    ├── tenancy/
    │   ├── templates/
    │   ├── generated-contracts/
    │   ├── historical-contracts/
    │   ├── signature-uploads/
    │   └── signed-contracts/
    └── finance/
        ├── receipts/
        ├── invoices/
        └── supporting-documents/

The Tenancy Service owns tenancy-related documents.

The Financial Service owns receipts and financial supporting documents.

The Notification Service shall retrieve authorised attachments through the owning service's API.

Do not give every service unrestricted access to every document directory.

Requirements:

- Private persistent storage.
- Authorised file access.
- Secure file upload validation.
- Historical document preservation.
- Unique file identifiers.
- Document integrity verification where appropriate.
- Protection against path traversal.
- Appropriate file size restrictions.
- No confidential document storage in Git.

Do not introduce Amazon S3, MinIO, external object storage or a dedicated document storage microservice during the MVP.

---

## Electronic signatures

Documenso remains the selected electronic signature platform.

The Property and Tenancy Service shall own its integration.

Prefer operating Documenso as a separate, unmodified Docker service communicating through supported APIs and webhooks.

Documenso shall have isolated credentials and its own database and storage where required.

Electronic signing must remain disabled for real tenancy agreements until production licensing, certificate requirements and Cameroonian legal compliance are established.

Physical signing and scanned signature uploads shall remain available independently.

Do not claim that Documenso Community Edition signatures are automatically legally equivalent to handwritten signatures in Cameroon.

---

## Repository architecture

Use a monorepo containing the frontend, all four services, technical interface contracts, infrastructure configuration and documentation.

The proposed structure is:

    Real-Estate-System/
    ├── frontend/
    │   ├── src/
    │   ├── tests/
    │   ├── package.json
    │   ├── package-lock.json
    │   └── Dockerfile
    ├── services/
    │   ├── identity/
    │   │   ├── apps/
    │   │   ├── config/
    │   │   ├── tests/
    │   │   ├── manage.py
    │   │   ├── pyproject.toml
    │   │   ├── uv.lock
    │   │   └── Dockerfile
    │   ├── tenancy/
    │   ├── finance/
    │   └── notifications/
    ├── contracts/
    │   ├── openapi/
    │   └── events/
    ├── infrastructure/
    │   ├── caddy/
    │   ├── postgres/
    │   ├── cron/
    │   └── monitoring/
    ├── docs/
    │   ├── SRS.md
    │   ├── ARCHITECTURE.md
    │   ├── DECISIONS.md
    │   ├── DATABASE.md
    │   └── API.md
    ├── .github/
    │   └── workflows/
    ├── compose.yaml
    ├── compose.prod.yaml
    ├── .env.example
    ├── .gitignore
    ├── AGENTS.md
    └── README.md

Each backend service shall follow an independent Django project structure.

Each service shall have:

- Its own configuration.
- Its own dependency declaration and lockfile.
- Its own Django applications.
- Its own migrations.
- Its own tests.
- Its own Docker image.
- Its own deployment configuration.
- Its own API documentation.

The root `contracts/` directory refers to technical API and event contracts, not tenant tenancy agreements.

This structure is proposed; application directories and files have not been created.

---

## Deployment architecture

Deploy the initial system on one Linux VPS.

Approved infrastructure:

- Ubuntu 24.04 LTS.
- Docker.
- Docker Compose.
- Caddy.
- Gunicorn.
- PostgreSQL 17.
- Persistent Docker volumes.
- Cron.
- UptimeRobot.

The final VPS provider and domain remain undecided.

### Proposed deployment components

- Caddy reverse proxy.
- React static production build.
- Identity and Gateway API container.
- Tenancy API container.
- Financial API container.
- Notification API container.
- Tenancy background worker.
- Financial background worker.
- Notification background worker.
- PostgreSQL container.
- Optional Documenso container.
- Persistent document volumes.

Background workers may reuse the respective service's Docker image rather than requiring separate application codebases.

Use Django management commands and Cron for scheduled processing.

Expose only the necessary public HTTP and HTTPS endpoints, with separately secured administrative access.

Use private Docker networks for internal communication.

### Initial VPS sizing estimates

| Resource | Minimum planning target | Recommended |
|---|---|---|
| CPU | 4 vCPU | 6 vCPU |
| RAM | 4 GB | 8–12 GB |
| Storage | 50 GB | 100–200 GB SSD |

These are planning estimates rather than validated minimum requirements.

Measure actual application resource consumption before selecting the production VPS.

Document that a single VPS and shared PostgreSQL instance remain infrastructure-level single points of failure.

Independent service deployment does not imply infrastructure-level high availability.

---

## API architecture

The approved interface baseline is REST contract-first with OpenAPI 3.0.3. Browser calls use the Identity and Gateway service under `/api/v1/`; private service interfaces use `/internal/v1/`. The gateway validates Django Allauth Headless sessions and CSRF, strips untrusted identity headers, and forwards scoped signed credentials; service-to-service requests also use scoped credentials. Tenant links are expiring and purpose-specific, uploads are validated and document downloads are authorized by the owning service.

Use drf-spectacular and Swagger UI for documentation and openapi-typescript for frontend types. Use standardized JSON errors, default pagination of 20 and maximum 100, and idempotency for sensitive and financial actions. Use HTTP polling for jobs, not WebSockets; transitions require explicit lifecycle actions. Financial confirmation and allocations remain atomic in Finance. Outboxes and durable inboxes support versioned HTTP events, at-least-once delivery, retries and deduplication; sagas coordinate cross-service workflows. Event schema definitions and API contracts are not yet present in the repository.

Use:

- Django REST Framework.
- drf-spectacular.
- OpenAPI.
- Swagger UI.
- Versioned REST APIs.

Each service shall maintain its own API specification.

Public APIs shall be accessible through the Identity and Gateway Service.

Internal service APIs and event ingestion endpoints shall not be publicly accessible.

Distinguish:

- Public application APIs.
- Internal service APIs.
- Internal event ingestion interfaces.
- External provider webhook endpoints.
- Tenant-facing purpose-specific endpoints.

Generate frontend TypeScript types with openapi-typescript. The approved general design does not establish individual endpoint or payload schemas; the detailed API specification and machine-readable contracts remain missing.

---

## Monitoring and observability

Use a lightweight monitoring approach appropriate for a solo developer.

Requirements:

- Structured application logs.
- Docker log rotation.
- Request correlation identifiers.
- Cross-service correlation identifiers.
- Internal background job monitoring.
- Failed event delivery monitoring.
- Email delivery monitoring.
- PostgreSQL health checks.
- Docker health checks.
- External uptime monitoring using UptimeRobot.

Each backend service shall expose appropriate internal health endpoints, such as:

    /health/live/
    /health/ready/

Liveness checks should indicate whether the application process is operational.

Readiness checks should indicate whether the service can perform its intended operations.

Public monitoring endpoints shall not expose sensitive diagnostics.

UptimeRobot shall monitor safe public-facing application endpoints.

Do not introduce Prometheus, Grafana, Elasticsearch or a complex observability stack during the MVP.

---

## Testing architecture

Use the previously approved testing stack.

Backend:

- pytest.
- pytest-django.
- Factory Boy.

Frontend:

- Vitest.
- React Testing Library.
- Playwright.

Testing requirements:

- Independent service unit tests.
- Independent service integration tests.
- Database transaction tests.
- API contract tests.
- Event schema tests.
- Inter-service integration tests.
- Authentication and authorisation tests.
- Idempotency tests.
- Event replay tests.
- Duplicate delivery tests.
- Distributed workflow failure tests.
- End-to-end business workflow tests.

Particularly important scenarios include:

- Payment confirmation with duplicate requests.
- Duplicate tenancy activation events.
- Out-of-order events.
- Failed inter-service requests.
- Notification delivery failures.
- Receipt generation failures.
- Partial workflow completion.
- Unauthorised cross-service requests.
- Invalid internal credentials.
- Conflicting tenancy periods.
- Financial data consistency.

Use fictional or anonymised test data.

---

## Development and CI/CD

The project is maintained by one developer.

Use:

- Git.
- Public GitHub repository; confidential business records, tenant data and secrets must remain outside Git.
- GitHub Actions.
- PyCharm.
- Codex.
- uv.
- npm.
- Ruff.
- ESLint.
- Prettier.

Use a simplified branching strategy:

- main
- feature/*
- fix/*
- docs/*

Each service should be independently testable, buildable and deployable.

GitHub Actions should support service-specific testing and image builds where practical.

Shared interface changes shall trigger relevant compatibility testing.

Do not introduce unnecessary shared Python business logic packages that tightly couple otherwise independent services.

Shared technical schemas and development conventions are acceptable.

---

## Proposed implementation order

The planned implementation sequence is:

### Phase 1 — Documentation and design

- Finalise architecture documentation.
- Design service-specific databases.
- Design cross-service data references.
- Define API specifications.
- Define business event schemas.
- Design UI/UX workflows.

### Phase 2 — Project foundation

- Initialise monorepo.
- Establish Docker development environment.
- Configure PostgreSQL databases and permissions.
- Establish testing and linting.
- Initialise React frontend.

### Phase 3 — Identity and Gateway Service

- User authentication.
- Session management.
- MFA.
- Permissions.
- Gateway routing.
- Internal authentication.

### Phase 4 — Property and Tenancy Service

- Property and apartment management.
- Tenant management.
- Historical tenant onboarding.
- Contract generation.
- Contract management.
- Physical signing workflows.
- Document storage.

### Phase 5 — Financial Service

- Financial obligations.
- Rental schedules.
- Communal charges.
- Manual payment recording.
- Payment allocation.
- Security deposits.
- Expenses.
- Receipts.
- Financial analytics.

### Phase 6 — Notification Service

- Brevo integration.
- Signing invitations.
- Receipt delivery.
- Scheduled reminders.
- Notification history.
- Delivery tracking.
- Retry processing.

### Phase 7 — Integration

- Connect frontend functionality.
- Complete inter-service communication.
- Implement transactional outbox workflows.
- Validate distributed workflows.
- Complete integration testing.

### Phase 8 — Production readiness

- Select VPS provider.
- Select domain.
- Configure deployment.
- Configure monitoring.
- Implement and test backups.
- Resolve applicable legal and production requirements.
- Conduct user acceptance testing.

Develop and test frontend functionality alongside each backend service where appropriate.

---


## Architectural trade-offs

Four services isolate ownership and deployments but add network failures, event consistency and operational overhead. A single VPS and PostgreSQL instance keep costs and operations manageable while creating shared failure domains. REST provides immediate responses but adds dependency availability concerns; asynchronous delivery improves resilience but requires idempotency and reconciliation. Local storage simplifies operations but requires tested recovery and access controls.

## Deferred decisions

VPS provider, domain, backup provider and policy, Documenso licensing and legal compliance, data protection jurisdiction, database schemas, API endpoints, event payload schemas, saga coordination, credential format and key rotation, performance benchmarks and resource limits remain open. Production backups and restoration testing are mandatory before real tenant or financial data. Initial tenancy activation prerequisites and exceptional handling must be confirmed against the SRS; do not assume payment confirmation alone establishes activation.

## References

See [architecture and database decision records](DECISIONS.md), [database design](DATABASE.md) and [SRS v1.0](SRS.md). The next milestone is detailed API specifications and inter-service interface design.

