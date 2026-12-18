# DASSO — Property Management and Contract Automation System

## Project status

Requirements gathering and architectural planning. DASSO is intended as a private application for Résidence DASSO in Bali, Douala, Cameroon; its GitHub repository is public. One developer leads implementation with Asma responsible for business and data analysis. No application has been scaffolded. Requirements describe intended behaviour, not existing functionality. Approved technology selections remain subject to production and legal validation where stated.

## Table of contents

The [SRS v1.0](docs/SRS.md), [architecture specification](docs/ARCHITECTURE.md), [architecture decisions](docs/DECISIONS.md) and [database specification](docs/DATABASE.md) are the project design baselines. The database design is proposed and has not been implemented.

### Documentation index

- [Software requirements](docs/SRS.md), [architecture](docs/ARCHITECTURE.md), [decisions](docs/DECISIONS.md), and [database design](docs/DATABASE.md).
- [Database ERDs](docs/database/ERD.md), [identity](docs/database/IDENTITY.md), [tenancy](docs/database/TENANCY.md), [finance](docs/database/FINANCE.md), [notifications](docs/database/NOTIFICATIONS.md), [shared infrastructure](docs/database/SHARED_INFRASTRUCTURE.md), and [cross-service references](docs/database/CROSS_SERVICE_REFERENCES.md).
- [Project roadmap](docs/PROJECT_ROADMAP.md), [technical checklist](docs/PERSONAL_DEVELOPMENT_CHECKLIST.md), and [Asma's business checklist](docs/ASMA_WORK_CHECKLIST.md).
- [Project chat workflow](docs/WORKFLOW.md) and [agent instructions](AGENTS.md).

Missing artifacts: `docs/API.md`, supporting API documentation, OpenAPI contracts, event schemas and `AGENTS.md`. Their absence does not invalidate the approved high-level API choices; T01 must track the gaps before implementation.

Known SRS drift outside this reconciliation's edit scope: the SRS describes frontend API type generation as recommended and the GitHub repository as private. The latest approved API baseline selects openapi-typescript, and the repository is now public.

- [Project overview](#project-overview)
- [Property information](#property-information)
- [Confirmed business rules](#confirmed-business-rules)
- [MVP functional requirements](#mvp-functional-requirements)
- [Financial information and projections](#financial-information-and-projections)
- [Features excluded from the MVP](#features-excluded-from-the-mvp)
- [Approved technology stack](#approved-technology-stack)
- [System architecture](#system-architecture)
- [Proposed repository structure](#proposed-repository-structure)
- [Preliminary database design](#preliminary-database-design)
- [Internationalisation](#internationalisation)
- [Security and data protection](#security-and-data-protection)
- [Development conventions](#development-conventions)
- [Testing strategy](#testing-strategy)
- [Git and collaboration workflow](#git-and-collaboration-workflow)
- [Development roadmap](#development-roadmap)
- [Outstanding decisions and known inconsistencies](#outstanding-decisions-and-known-inconsistencies)
- [Getting started](#getting-started)
- [Deployment](#deployment)
- [Licensing and ownership](#licensing-and-ownership)
- [Project maintenance and future Codex sessions](#project-maintenance-and-future-codex-sessions)

## Project overview

DASSO is a private, bilingual real estate property management web application being developed for the landlord of Résidence DASSO, a residential apartment building located in Bali, Douala, Cameroon.

The primary purpose is to automate the creation, physical signing workflow and management of tenancy agreements. Electronic signing is selected but remains gated for production until legal and technical approval.

The application will also centralise property and tenant information, track rental payments, manage communal charges, record expenses, automate payment reminders and visualise the financial performance of the property.

The system should significantly reduce the landlord's administrative workload and reliance on manually edited Word documents, spreadsheets and manual financial calculations.

The initial release will focus exclusively on managing Résidence DASSO.

However, the architecture should remain extensible so that additional properties and functionality can be introduced in future releases without requiring a complete rewrite.

### Project objectives

- Automate tenancy agreement generation.
- Enable electronic signatures for landlords and tenants.
- Centralise tenant and apartment information.
- Track tenancy periods and contract history.
- Automatically calculate contractual financial obligations.
- Track rent, communal charges and security deposits independently.
- Allow manual recording and confirmation of payments.
- Automatically generate electronic payment receipts.
- Automatically notify tenants and landlords about upcoming and overdue payments.
- Track recurring and one-off property expenses.
- Visualise income, expenditure, cash flow and profitability.
- Provide a secure and responsive landlord dashboard.
- Support English and French.
- Maintain accurate historical and financial records.
- Provide reliable audit trails and backups.

---

## Property information

### Résidence DASSO

Location: Bali, Douala, Cameroon.

The residential building contains eight apartments.

All monetary values are denominated in Central African CFA francs, using the ISO currency code XAF and the local notation FCFA.

### Apartment inventory

| Apartment | Type | Bedrooms | Monthly base rent |
|---|---|---:|---:|
| A1 | Apartment | 2 | 550,000 FCFA |
| A2 | Apartment | 2 | 550,000 FCFA |
| A3 | Apartment | 2 | 550,000 FCFA |
| A4 | Apartment | 2 | 550,000 FCFA |
| B1 | One-bedroom studio | 1 | 350,000 FCFA |
| B2 | Duplex | 3 | 750,000 FCFA |
| B3 | Duplex | 3 | 750,000 FCFA |
| B4 | One-bedroom studio | 1 | 400,000 FCFA |

These are the latest supplied rental prices. Use them as the standard base rental prices for new agreements, excluding communal charges.

Historical signed agreements may contain different rental amounts.

### Apartment specifications

#### A1, A2, A3 and A4

Each apartment contains:

- Two bedrooms.
- One living room.
- One kitchen.
- Two bathrooms/toilets.
- One guest toilet.
- Two balconies.
- Split-unit air conditioning.
- Water heater.
- TV cabling, according to the contract description.

The apartments are located on the left side of the building:

- A1: First level.
- A2: Second level.
- A3: Third level.
- A4: Fourth level.

#### B1

Located on the right side of the ground floor.

Contains:

- One bedroom.
- One living room.
- One kitchen.
- One bathroom/toilet.
- One guest toilet.
- Two terraces.
- Split-unit air conditioning.
- Water heater.

#### B2 and B3

Three-bedroom duplex apartments located on the right side of the building.

Each contains:

- Three bedrooms.
- One living room.
- One kitchen.
- One small storage room.
- Three bathrooms/toilets.
- One guest toilet.
- Balconies.
- Split-unit air conditioning.
- Water heater.
- TV cabling, according to the B2 contract.

The landlord's descriptions take precedence for new agreements over conflicting historical contracts. The numerical B2 balcony count and exact floor arrangement require confirmation; do not invent them.

#### B4

Located on the right side of the fifth level.

Has the same general configuration as B1.

### Shared facilities and infrastructure

- Swimming pool.
- Garden.
- Large shared rooftop terrace.
- Covered parking.
- Uncovered parking.
- CCTV surveillance.
- Security guardhouse.
- Day and night security personnel.
- Backup electricity generator.
- Borehole water supply.
- Staff toilet.
- Small courtyard office.
- Rooftop toilet.
- Rooftop machinery room.

Apartment specifications and rental prices must be stored as structured database records rather than permanently hardcoded into frontend components or contract templates.

---

## Confirmed business rules

### Tenancy agreements

The existing French tenancy agreements establish the following standard contractual terms:

- Standard contract duration is one year.
- Contracts are automatically renewable for successive one-year periods unless appropriate notice is provided.
- Termination notice must generally be provided at least three months before the current contract period expires.
- Apartments are intended for residential use.
- Subletting requires written landlord approval.
- Property modifications are subject to contractual restrictions and landlord approval.
- Landlord visits require at least 48 hours' written notice and an explanation of the purpose.
- Tenants are responsible for their individual electricity and water subscriptions and consumption.
- Tenants are responsible for applicable registration fees and occupancy-related taxes under the existing agreements.
- Tenants are required to maintain the insurance specified in their agreement.
- Rent may be reviewed every three years under the existing contractual provisions.
- Security deposits are refundable at the end of the tenancy following a property condition inspection.

Existing contracts also contain default, termination, security and dispute-resolution provisions.

These provisions must not be silently rewritten or interpreted as independently verified legal requirements.

Approved contract wording must be reviewed by an appropriate Cameroonian legal professional before production use.

Do not automate eviction or legal termination decisions.

Ordinary payment reminder emails are not substitutes for formal legal notices.

### Rental payments

The standard rental payment arrangement is:

- Six months' base rent payable upfront upon signing.
- Subsequent rental payments are made quarterly in advance.
- Subsequent quarterly rent is payable by the fifth day, according to the existing contracts.
- Rental prices and payment frequencies are not individually negotiable by tenants.

The landlord may update official apartment prices when appropriate.

However, changes to apartment prices must never silently alter the financial terms of an existing signed agreement.

Quarterly rent is billed on the first and due by the fifth, even for mid-month tenancies. For a January 15 start, the initial period ends July 14; the next period begins July 15, is billed July 1 and is due July 5.

### Communal charges

The confirmed current business rules are:

- Each tenant pays 50,000 FCFA in communal charges every month.
- Communal charges are separate from base rent.
- Communal charges are collected monthly.
- Charges are normally due on the first of each month. For a move-in after the first, the full initial monthly charge is due on the move-in date. The full charge also applies to a final partial month.
- Communal charges must have their own payment schedule, balance and payment history.

Communal charges contribute towards maintaining shared facilities, building security and shared water and electricity infrastructure.

They do not cover individual tenant utility consumption.

Some historical contracts state that communal charges are collected six months upfront and quarterly thereafter. One historical contract also includes communal charges in the quoted rent.

The newly confirmed business practice takes precedence for new agreements, subject to approval of updated contract wording.

Historical signed agreements must remain unchanged.

Proposed updated French clause:

"Chaque locataire devra contribuer à la prise en charge des dépenses communes à hauteur de 50 000 FCFA (cinquante mille francs CFA) par mois. Cette contribution est payable mensuellement, séparément du loyer."

This wording is provisional until formally approved.

### Security deposits

The standard tenancy contracts specify a security deposit equivalent to two months' monthly rent.

The approved calculation for new agreements is:

`security_deposit = monthly_base_rent * 2`

Communal charges are excluded.

Final standardised contract wording still requires landlord approval.

| Apartment | Security deposit | Six months' advance rent |
|---|---:|---:|
| A1 | 1,100,000 | 3,300,000 |
| A2 | 1,100,000 | 3,300,000 |
| A3 | 1,100,000 | 3,300,000 |
| A4 | 1,100,000 | 3,300,000 |
| B1 | 700,000 | 2,100,000 |
| B2 | 1,500,000 | 4,500,000 |
| B3 | 1,500,000 | 4,500,000 |
| B4 | 800,000 | 2,400,000 |

All amounts are in FCFA.

Security deposits must be treated as refundable liabilities, not rental income or profit.

The system should support recording deposit refunds and approved deductions with an appropriate audit trail.

Property condition inspections will be conducted outside the application during the initial release.

---

## MVP functional requirements

### Authentication and account management

Provide secure authentication for the landlord.

Requirements include:

- Secure login and logout.
- Password management.
- Two-factor authentication.
- Secure session management.
- Backend-enforced permissions.
- Login rate limiting.
- Account security monitoring.

The initial application is landlord-facing.

A full tenant account system and tenant dashboard are not part of the initial release.

Additional administrative roles may be supported later.

### Landlord dashboard

Provide a central overview of the property, including:

- Total number of apartments.
- Occupied apartments.
- Vacant apartments.
- Occupancy percentage.
- Active tenancy agreements.
- Contracts awaiting signatures.
- Upcoming rental payments.
- Upcoming communal payments.
- Outstanding and overdue payments.
- Expected income.
- Received income.
- Recorded expenses.
- Operating surplus or profit indicators.
- Recent financial transactions.
- Upcoming contract renewal deadlines.
- Notifications requiring attention.

Dashboard figures must originate from actual database records rather than hardcoded demonstration data in production.

### Apartment management

The landlord must be able to:

- View all eight apartments.
- View apartment specifications.
- View rental prices.
- View occupancy status.
- View the current tenant.
- View historical tenants and tenancy agreements.
- Update official rental prices for future agreements.
- View apartment-specific payment and expense records.

The system must prevent overlapping active tenancies for the same apartment.

### Tenant management

The landlord must be able to register, view and manage tenants.

Each tenancy has one primary tenant during the MVP. Tenant records are archived rather than permanently deleted where history must be preserved, subject to lawful retention requirements. Preserve official rental price history, and retain the same tenancy identifier through renewals.

Existing occupants can be onboarded with original tenancy dates, signed agreements, historical payments, deposits, obligations and opening balances. Historical entries must not trigger duplicate receipts or reminders or require replacement contracts. The detailed import workflow remains to be designed.

Tenant information should include relevant fields such as:

- Full name.
- Nationality.
- Identification document type.
- Identification document number.
- Identification issue date.
- Identification issue location.
- Occupation.
- Telephone number.
- Email address.
- Preferred language.
- Associated tenancy agreements.
- Payment history.
- Outstanding financial obligations.

Only collect personal information necessary for legitimate property management and contractual purposes.

Tenant records must not be permanently deleted in a manner that destroys required contractual or financial history.

### Contract automation

Contract automation is the primary feature of the application.

The landlord should be able to:

1. Register or select a tenant.
2. Select an available apartment.
3. Enter the tenancy start date.
4. Automatically retrieve the standard rental price.
5. Automatically calculate the security deposit.
6. Automatically calculate the initial advance rent.
7. Calculate subsequent payment obligations.
8. Generate a tenancy agreement from an approved template.
9. Preview and approve the generated agreement.
10. Send the agreement for physical signing or approved electronic signing.
11. Store the completed signed agreement.
12. Activate the tenancy and associated financial obligations.

The contract generator must support:

- Unique contract references.
- Landlord information.
- Tenant information.
- Apartment specifications.
- Contract start and end dates.
- Rental amounts.
- Rental amounts written in words.
- Security deposit calculations.
- Communal charges.
- Approved contractual clauses.
- Template versioning.
- PDF generation.
- Document storage.
- Contract history.

The system must preserve the exact terms and document version associated with each signed agreement.

Changes to contract templates must never alter existing signed contracts.

Historical tenancy agreements should be importable or recordable without requiring tenants to sign replacement contracts unnecessarily.

### Physical and electronic signatures

Physical signing and secure, expiring tenant upload links for scanned signed pages are MVP requirements. The landlord verifies the uploaded page and records their own signature. Preserve the generated agreement and signed pages, allow resubmissions and do not treat an upload alone as a fully executed agreement. Physical signing operates independently of Documenso.

Electronic signing is selected for development and testing, with production use gated by legal and technical approval.

Both the landlord and tenant must be able to review and electronically sign the relevant agreement.

Tenants should initially access signing functionality through secure email links rather than permanent user accounts.

Signing requirements:

- Secure, expiring signing links.
- Appropriate signer identity verification.
- Full document preview.
- Explicit consent to electronic signing.
- Support for multiple signers.
- Signing timestamps.
- Signing status tracking.
- Document integrity verification.
- Cryptographic document hashes.
- Signing audit trails.
- Protection against document modification after signing.
- Secure storage of completed agreements.
- Delivery of the completed agreement to both parties.

Documenso is the selected signing platform, preferably self-hosted with Docker Compose. Integrate its supported APIs and webhooks through a signing provider abstraction so tenancy management is not tightly coupled to it.

Do not implement a custom electronic signature mechanism solely by placing an image of a signature onto a PDF.

Electronic signing remains disabled for real production agreements until licensing, API availability, certificate requirements and compliance with Cameroonian electronic signature law are verified. Self-hosting does not establish legal compliance. Fictional agreements may be used for development.

### Financial obligation management

The backend must automatically generate and track financial obligations associated with tenancy agreements.

There are three primary obligation categories:

- Rent.
- Communal charges.
- Security deposits.

Each financial obligation should contain relevant information such as:

- Associated tenant.
- Associated tenancy agreement.
- Associated apartment.
- Obligation category.
- Amount due.
- Due date.
- Period covered.
- Amount settled.
- Outstanding amount.
- Payment status.

Settlement and timing are independent: settlement is unpaid, partially paid or fully paid; timing is upcoming, due or overdue. An obligation can be partially paid and overdue. Cancellations and adjustments must be traceable.

The system must calculate these statuses consistently based on confirmed payments, allocations, due dates and approved adjustments.

### Manual payment recording

The initial release will not process payments through the website.

Tenants will continue paying through external methods.

The landlord will manually record and confirm received payments.

Supported payment methods may include:

- Cash.
- Bank transfer.
- MTN Mobile Money.
- Orange Money.
- Cheque.
- Other external payment methods.

Recording Mobile Money as a payment method does not imply integration with a Mobile Money payment API.

Each payment record should include:

- Unique payment reference.
- Tenant.
- Associated tenancy.
- Amount received.
- Actual payment date.
- Recording date.
- Payment method.
- External transaction reference where available.
- Payment confirmation status.
- User who recorded the payment.
- Supporting evidence where appropriate.
- Notes.

The system should support:

- Full payments.
- Partial payments.
- Advance payments.
- Overpayments.
- Unallocated credit.
- Payments covering multiple obligations.
- Multiple payments settling a single obligation.
- Payment corrections and reversals with audit trails.

Payment obligations and actual payment transactions must be separate database entities.

A payment allocation mechanism must associate received money with one or more financial obligations.

The landlord selects allocations; no category is automatically prioritised. Allocations cannot exceed available funds, and unallocated funds remain identifiable as credit.

Use atomic transactions within data ownership boundaries and a designed cross-service consistency strategy to prevent inconsistent balances.

### Electronic receipts

Tenants must automatically receive electronic receipts by email after the landlord confirms a payment.

Each receipt should include:

- Unique receipt reference.
- Landlord or property information.
- Tenant information.
- Apartment reference.
- Payment date.
- Amount received.
- Payment method.
- Payment category.
- Period covered.
- Allocation breakdown.
- Relevant remaining outstanding balance.

Receipts should be generated as PDF documents.

Store an immutable record of each issued receipt.

Corrections and reversals must be traceable rather than silently editing or deleting an existing receipt.

Do not issue duplicate receipts when a background task is retried.

A receipt confirms money actually received. It must not represent an unpaid obligation as a completed payment.

### Automated email notifications

Automatically notify tenants and the landlord about:

- Upcoming rental payments.
- Upcoming communal charge payments.
- Payments currently due.
- Missing or overdue payments.
- Partial payments and remaining balances.
- Payment confirmations.
- Electronic receipts.
- Contract signing requests.
- Completed electronic signatures.

Proposed additional notifications:

- Upcoming contract renewal deadlines.
- Expiring signing links.
- Failed email deliveries requiring attention.

Approved rent reminder intervals, relative to the payment deadline:

| Event | Tenant | Landlord |
|---|---|---|
| Rent due in 30 days | Yes | Optional |
| Rent due in 7 days | Yes | Yes |
| Rent due in 1 day | Yes | Optional |
| Rent due today | Yes | Yes |
| Rent overdue by 1 day | Yes | Yes |
| Rent overdue by 7 days | Yes | Yes |
| Rent overdue by 30 days | Yes | Yes |

These rent intervals are approved; the separate communal reminder schedule remains undecided.

Communal charge reminders should have an independent schedule.

Every notification should use current financial records and actual outstanding balances.

Once an obligation is fully settled, unnecessary payment reminders must stop.

Implement:

- Notification history.
- Email delivery status where available.
- Retry handling.
- Duplicate prevention.
- Idempotent background jobs.
- Language-specific email templates.
- Configurable reminder intervals.

All scheduled business operations must use the `Africa/Douala` timezone.

### Expense management

Expense tracking is a confirmed MVP requirement.

The landlord should be able to record one-off and recurring expenses.

Expense records should support:

- Expense category.
- Description.
- Amount.
- Expense date.
- Payment status.
- Supplier or service provider.
- Associated property or apartment.
- Payment method.
- Supporting receipts or invoices.
- Recurrence frequency where applicable.
- Notes.

The landlord should be able to create additional expense categories.

Recording recurring expense budgets must not automatically mark those expenses as paid.

### Financial analytics and profit visualisation

Financial visualisation is a confirmed MVP requirement. Shared property expenses are recorded once and allocated equally across all eight apartments for apartment-level reporting; directly attributable expenses are assigned to the relevant apartment. Do not double count the original expense.

The application should provide:

- Monthly income reports.
- Annual income reports.
- Monthly expense reports.
- Annual expense reports.
- Income versus expenses.
- Cash flow visualisation.
- Operating profit or surplus trends.
- Expected versus received income.
- Outstanding rental balances.
- Outstanding communal charges.
- Expense category breakdowns.
- Apartment-specific revenue.
- Apartment-specific financial performance where expense allocation permits.
- Occupancy analysis.
- Communal charge income versus associated expenses.
- Budget versus actual expenses.

Proposed report filters:

- Date range.
- Month.
- Year.
- Apartment.
- Expense category.
- Payment category.
- Payment status.

Financial report exports may be considered after the core reporting functionality is implemented.

---

## Financial information and projections

### Potential rental income

At full occupancy, using the latest standard rental prices:

| Category | Monthly amount | Annual amount |
|---|---:|---:|
| Base rental income | 4,450,000 | 53,400,000 |
| Communal charges | 400,000 | 4,800,000 |
| Total potential revenue | 4,850,000 | 58,200,000 |

All amounts are in FCFA.

### Supplied operating expenses

The landlord has supplied the following estimated operating expenses:

| Expense | Cost | Frequency | Annual equivalent |
|---|---:|---|---:|
| Air conditioning servicing | 400,000 | Annually | 400,000 |
| Generator fuel and maintenance | 800,000 | Annual estimate | 800,000 |
| Gardening, swimming pool maintenance, cleaning and security personnel combined | 1,900,000 | Annual estimate | 1,900,000 |
| General building maintenance | 3,000,000 | Every two years | 1,500,000 |
| Total | | | 4,600,000 |

The individual costs of gardening, pool maintenance, cleaning and security personnel have not been supplied separately.

Do not invent individual expense amounts.

### Projected financial performance

| Metric | Annual amount |
|---|---:|
| Potential rental income | 53,400,000 |
| Potential communal charge income | 4,800,000 |
| Potential total revenue | 58,200,000 |
| Listed annualised operating expenses | 4,600,000 |
| Estimated operating surplus | 53,600,000 |

Additional projections:

- Average monthly operating expenses: approximately 383,333 FCFA.
- Average monthly operating surplus: approximately 4,466,667 FCFA.
- Estimated operating surplus margin: approximately 92.1%.
- Potential annual communal charge surplus: 200,000 FCFA, assuming all listed expenses are allocated to communal charges.

These figures are projections, not actual recorded financial results.

They assume full occupancy, full payment, current quoted rental prices and no additional expenses.

They exclude taxes, vacancies, unexpected repairs, financing costs and other unreported expenses.

Do not describe these projections as verified net profit.

### Important accounting rules

The application must distinguish between:

- Expected income.
- Actual payments received.
- Earned rental income for a particular accounting period.
- Outstanding financial obligations.
- Advance rent.
- Refundable security deposits.
- Actual expenses.
- Unpaid expenses.
- Budgeted expenses.
- Operating cash flow.
- Operating surplus or profit.

For example:

If a tenant pays six months' rent upfront for apartment B2, the landlord receives 4,500,000 FCFA immediately.

However, that payment represents six months of rental income at 750,000 FCFA per month.

The application must not incorrectly present the entire payment as earned rental income for the month in which it was received.

Similarly, general building maintenance costing 3,000,000 FCFA every two years should be distinguishable from its monthly budgeting equivalent of 125,000 FCFA.

Cash flow reports and period-based profitability reports must be presented separately.

Refundable security deposits must not be counted as revenue or profit.

Use integer FCFA amounts or another explicitly defined exact monetary representation. Never use floating-point arithmetic for financial calculations.

---

## Features excluded from the MVP

The following features are explicitly outside the scope of the initial release:

- Online payment processing.
- Stripe integration.
- Flutterwave integration.
- CamPay integration.
- Fapshi integration.
- Mobile Money payment gateway integration.
- Automated bank transaction reconciliation.
- Full tenant dashboard.
- Permanent tenant accounts.
- Digital property inspection reports.
- Maintenance scheduling and work-order management.
- Public-facing property marketplace.
- Management of additional properties.

Manual expense tracking may include maintenance-related expenses even though maintenance scheduling is excluded.

Electronic signing and tenant-facing email communications remain included.

Do not implement excluded features without developer approval.

---

## Approved technology stack

Use the following technology stack as the project's technical baseline.

### Frontend

| Component | Technology |
|---|---|
| Framework | React |
| Language | TypeScript |
| Build tool | Vite |
| Runtime | Node.js 24 LTS |
| Dependencies | npm and package-lock.json |
| Styling | Tailwind CSS |
| Component library | shadcn/ui |
| Icons | Lucide React |
| Routing | React Router |
| API state management | TanStack Query |
| Form management | React Hook Form |
| Form validation | Zod |
| Data visualisation | Recharts |
| Internationalisation | i18next and react-i18next |
| Unit testing | Vitest |
| Component testing | React Testing Library |
| End-to-end testing | Playwright |
| Linting | ESLint |
| Formatting | Prettier |

Use a responsive and accessible component-based frontend architecture.

The frontend will primarily be a private landlord management dashboard.

Server-side rendering and advanced SEO are unnecessary for the initial release.

Use Vite rather than Next.js.

Financial calculations and authoritative business logic must reside in the backend.

Frontend calculations may be used for previews but must never be trusted as authoritative financial records.

### Backend

| Component | Technology |
|---|---|
| Programming language | Python 3.13 |
| Dependency and Python version management | uv, pyproject.toml and uv.lock |
| Framework | Django 5.2 LTS |
| REST API | Django REST Framework |
| ORM | Django ORM |
| Authentication | Custom Django user model, Django Allauth Headless and database-backed Django sessions |
| Password hashing | Argon2id |
| Two-factor authentication | TOTP-based MFA and recovery codes |
| Internationalisation | Django gettext |
| Production application server | Gunicorn |
| Testing | pytest and pytest-django |
| Test data generation | Factory Boy |
| Linting and formatting | Ruff |

The existing Python 3.12 virtual environment will be replaced when project initialisation is authorised. Public registration, social login and JWT authentication are excluded from the MVP.

### Database

- PostgreSQL 17.
- Django ORM.
- Django migrations.
- Relational database architecture.
- Database-level constraints.
- Atomic transactions.
- Appropriate indexes.
- Exact monetary representations.

### Document generation

| Purpose | Technology |
|---|---|
| Word contract generation | docxtpl |
| DOCX to PDF conversion | LibreOffice Headless |
| PDF receipt generation | WeasyPrint |
| Monetary amounts in words | num2words or an appropriately tested equivalent |
| Electronic signatures | Documenso, preferably self-hosted with Docker Compose; production validation pending |
| Document storage | Private local VPS storage through Django's storage abstraction and persistent Docker volumes |

Preserve the approved French tenancy agreement structure.

Contract templates must be versioned and stored securely.

Keep contracts, receipts and supporting documents outside publicly accessible directories; authorise each download. External object storage is excluded from the initial release.

Do not store real tenant identity documents or signed contracts in source control.

### Email and background tasks

| Component | Technology |
|---|---|
| Transactional email | Brevo |
| Email integration | Brevo REST API |
| Scheduled tasks | Cron |
| Background commands | Django management commands |
| Job queue | PostgreSQL transactional outbox with database-backed locking |
| Email templates | Django templates |

Use idempotent processing, retries, delivery failure handling, duplicate prevention and failed job monitoring. Record provider message identifiers, notification history and delivery status where available. Configure SPF, DKIM and DMARC during production deployment.

Do not introduce Celery or Redis into the core MVP without explicit authorisation. Third-party services may have their own dependencies.

### Infrastructure and deployment

| Component | Technology |
|---|---|
| Hosting | VPS |
| Operating system | Ubuntu 24.04 LTS |
| Containerisation | Docker |
| Container orchestration | Docker Compose |
| Reverse proxy | Caddy |
| HTTPS | Caddy-managed TLS certificates |
| Backend application server | Gunicorn |
| Frontend serving | Static Vite production build |
| Database hosting | Self-hosted PostgreSQL |
| Backups | Mandatory backup and disaster recovery; strategy and provider deferred to deployment planning |
| Version control | Git |
| Repository hosting | GitHub |
| CI/CD | GitHub Actions |

Hosting remains provider-independent; no VPS provider has been selected. Contabo, Hetzner and suitable Cameroon-based providers are candidates, assessed for affordability, reliability, resources and applicable data protection compliance. Do not purchase or configure a production server yet.

Proposed VPS sizing:

- Minimum planning target: 4 vCPU, 4 GB RAM and 50 GB storage.
- Recommended planning target: 6 vCPU, 8–12 GB RAM and 100–200 GB SSD.

These are initial sizing estimates, not benchmarked requirements.

The GitHub repository is public by owner request. Keep business records, tenant data and secrets out of Git and use a separate private workspace for confidential material.

Do not invent a GitHub remote URL, deployment domain or production credentials.

---

## System architecture

Use independently deployable microservices with clear business responsibilities, explicit interfaces and data ownership. Services must not directly modify another service's data. Handle failures and duplicate requests or events, and maintain financial consistency and auditability. Kubernetes and additional message brokers are not approved.

The application should consist of:

1. React frontend.
2. Four Django REST services, including the Identity and Gateway entry point.
3. Four service-owned PostgreSQL databases on one initial instance.
4. Document generation subsystem.
5. Electronic signing integration.
6. Scheduled background task subsystem.
7. Transactional email integration.
8. Private document storage.
9. Backup and recovery subsystem.

The frontend and backend should preferably operate under the same production domain to simplify authentication, cookies and CSRF protection.

Caddy should serve the static frontend and route application API requests to Identity and Gateway, which routes to private services. Gunicorn serves the Django services.

PostgreSQL must not be exposed publicly.

Brevo will handle external transactional email delivery.

Prefer self-hosting Documenso as an additional Compose service, subject to production validation. Use a provider abstraction and supported APIs and webhooks.

Four core Django services are approved: **identity** provides authentication and gateway routing; **tenancy** owns properties, tenants, contracts and signing; **finance** owns obligations, payments, deposits, expenses and receipts; **notifications** owns email delivery and history. Each has a separate owned PostgreSQL database and credentials on one initial instance. Services use authenticated REST for synchronous calls and transactional outboxes with HTTP events for at-least-once asynchronous delivery. Sagas coordinate cross-service workflows; exact coordination remains to be designed. No service may directly access another service's database.

---


See the [architecture specification](docs/ARCHITECTURE.md) for service, data ownership, communication and deployment diagrams.

## Proposed repository structure

Use a monorepo approach containing both frontend and backend code.

The proposed monorepo contains `frontend/`, independent `services/identity/`, `services/tenancy/`, `services/finance/` and `services/notifications/`, technical interface schemas under `contracts/`, `infrastructure/` and `docs/`. Each service has its own configuration, dependencies, lockfile, migrations, tests, image and API documentation. See the [proposed structure](docs/ARCHITECTURE.md#repository-architecture). These application structures have not been created yet.

The existing `.venv` directory is a local development environment and must not be committed to version control.

This directory structure is a proposal and may be refined during implementation.

---

## Preliminary database design

The final database schema will be designed in a separate task.

However, the anticipated entities include:

| Entity | Responsibility |
|---|---|
| User | Landlord authentication and permissions |
| Property | Building information |
| Apartment | Rental unit and specifications |
| Tenant | Tenant identity and contact information |
| ContractTemplate | Versioned approved contract templates |
| TenancyContract | Contractual terms and dates |
| ContractDocument | Generated and signed documents |
| SignatureRequest | Signing workflow and status |
| SignatureEvent | Signing audit records |
| PaymentObligation | Expected financial payments |
| Payment | Actual money received |
| PaymentAllocation | Allocation of payments to obligations |
| Receipt | Issued electronic receipt |
| DepositTransaction | Security deposit movements |
| ExpenseCategory | Expense classification |
| Expense | Actual or incurred property expenditure |
| RecurringExpenseBudget | Expected recurring expense information |
| Notification | Email notification records |
| NotificationJob | Background notification processing |
| AuditLog | Important administrative and financial actions |

These are preliminary entities and not final approved database models.

Important design principles:

- Use relational integrity and foreign keys within each service database; cross-service references use UUIDs, not cross-database foreign keys.
- Preserve historical contractual terms.
- Prevent overlapping active tenancies.
- Separate obligations from actual transactions.
- Support partial and combined payments.
- Preserve financial auditability.
- Ensure receipt uniqueness.
- Use database transactions for financial writes.
- Prevent duplicate scheduled obligations.
- Prevent duplicate notifications and receipts.
- Avoid destructive deletion of financial records.

Do not implement database models or migrations during the README task.

---

## Internationalisation

The application must support English and French.

French is the approved default application language, with an English language switcher.

Use:

- i18next for frontend translation management.
- Django gettext for backend translations.
- JavaScript Intl for appropriate date and currency formatting.
- Language-specific email templates.
- Language-specific receipt templates.
- Separately approved contract templates where multiple legal document languages are offered.

Each tenant should have a preferred communication language.

Do not automatically translate legal contractual provisions without approval.

Default business currency: XAF/FCFA.

Business timezone: Africa/Douala.

Store timezone-aware timestamps consistently and display them in the appropriate local timezone.

---

## Security and data protection

The application will process sensitive personal information, financial records and legally significant documents.

Security must be considered a core architectural requirement rather than a later enhancement.

Implement or plan for:

- HTTPS throughout production.
- Custom Django user model, Allauth Headless and database-backed session authentication.
- Secure and HttpOnly cookies.
- CSRF protection.
- Argon2id password hashing.
- TOTP-based two-factor authentication and recovery codes for the landlord.
- Login rate limiting.
- Backend-enforced permissions.
- Server-side input validation.
- Secure file upload validation.
- Private document access.
- Expiring signing links.
- Appropriate token security.
- Cryptographic document integrity verification.
- Signed and verified integration webhooks.
- Secure secrets management.
- Database transaction integrity.
- Financial and administrative audit logs.
- Database network isolation.
- Backup and disaster recovery; final strategy and provider are pending deployment planning.
- Backup restoration testing.
- Regular dependency updates.
- Firewall configuration.
- SSH key authentication.
- Security monitoring.
- Appropriate personal data retention policies.

Never commit:

- API keys.
- Passwords.
- Production credentials.
- Environment secret files.
- Real tenant identification information.
- Signed tenancy agreements.
- Database dumps.
- Private signing certificates.
- Backup encryption keys.

Use fictional or anonymised data for development and testing.

Review applicable Cameroonian personal data protection and electronic signature requirements before production deployment of the selected infrastructure and signing platform.

Do not assume that storing sensitive data outside Cameroon is automatically compliant.

---

## Development conventions

Follow maintainable software engineering practices.

### General principles

- Keep the architecture simple and appropriate for the current scale.
- Avoid unnecessary abstractions and dependencies.
- Follow separation of concerns.
- Use descriptive names.
- Use type annotations where appropriate.
- Document non-obvious business rules.
- Avoid duplicated business logic.
- Keep business logic out of presentation components.
- Never trust client-side validation alone.
- Preserve backward compatibility with historical financial records.
- Write automated tests for critical business logic.

### Backend conventions

- Organise Django applications by business domain.
- Keep views and serializers focused on API responsibilities.
- Place complex business operations in appropriate service functions or domain modules.
- Use database transactions for financial operations.
- Manage Python 3.13 and backend dependencies with uv, pyproject.toml and uv.lock.
- Apply consistent API validation and error responses.
- Use Django migrations for schema changes.
- Do not modify production database schemas manually.

### Frontend conventions

- Organise functionality by feature.
- Manage frontend dependencies with npm and package-lock.json.
- Prefer reusable UI components.
- Use TypeScript types consistently.
- Use TanStack Query for server state.
- Use React Hook Form and Zod for forms.
- Avoid unnecessary global state.
- Provide loading, empty and error states.
- Ensure responsive layouts.
- Follow accessible interface design.
- Avoid hardcoding user-facing text outside translation files.

### API conventions

- Use a consistent REST API structure.
- Prefer versioned API routes such as `/api/v1/`.
- Use appropriate HTTP status codes.
- Enforce authentication and permissions at the backend.
- Provide consistent validation errors.
- Document endpoints and request/response schemas.
- Use contract-first OpenAPI 3.0.3, drf-spectacular, Swagger UI and openapi-typescript. Public API routes use `/api/v1/`; internal interfaces use `/internal/v1/`. Standardize JSON errors, paginate at 20 by default (maximum 100), use idempotency for sensitive and financial operations, and use HTTP polling and explicit lifecycle actions. Detailed schemas and contracts remain missing.

The approved API baseline is recorded; detailed endpoint and event schemas still need to be documented.

---

## Testing strategy

Use automated testing throughout development.

Backend testing:

- pytest.
- pytest-django.
- Factory Boy.

Frontend testing:

- Vitest.
- React Testing Library.

End-to-end testing:

- Playwright.

Critical test scenarios include:

- Contract generation.
- Contract template versioning.
- Security deposit calculations.
- Initial six-month rent calculations.
- Quarterly rent obligations.
- Monthly communal charge obligations.
- Contract renewal handling.
- Prevention of overlapping tenancies.
- Partial payments.
- Full payments.
- Overpayments.
- Payment allocations.
- Payment reversals.
- Deposit refunds.
- Receipt generation.
- Duplicate receipt prevention.
- Duplicate notification prevention.
- Overdue payment detection.
- Financial reporting accuracy.
- Permission enforcement.
- Secure document access.
- English and French translation behaviour.

Tests must not use actual tenant identity information or production credentials.

---

## Git and collaboration workflow

The sole developer uses Git and GitHub, with code review practices for changes.

Proposed branching strategy:

- `main`: Stable production-ready code.
- `feature/*`: New functionality.
- `fix/*`: Bug fixes.
- `docs/*`: Documentation changes.

Example branch names:

- `feature/tenant-management`
- `feature/contract-generation`
- `feature/payment-tracking`
- `feature/financial-dashboard`
- `fix/payment-allocation`
- `docs/database-design`

Use pull requests for reviewing and integrating changes into main; a permanent develop branch is not required.

Follow Conventional Commits where practical.

Examples:

- `feat: implement tenant registration`
- `fix: correct quarterly rent calculation`
- `docs: update project architecture`
- `test: add payment allocation tests`
- `refactor: simplify notification service`

Use GitHub Actions for automated testing, linting and eventual deployment.

Do not automatically initialise a remote repository, commit changes or push code during the current task.

---

## Development roadmap

Document the following proposed development phases.

### Phase 1 — Requirements and documentation

- Finalise README.
- Software Requirements Specification completed: [SRS v1.0](docs/SRS.md).
- Architecture and database design documentation completed. Next: API specification and inter-service interface design.
- Confirm unresolved business rules.
- Design service-specific database schemas and ERDs.
- Define API specification.
- Design user interface and workflows.

### Phase 2 — Project foundation

- Initialise Django backend.
- Initialise React frontend.
- Configure PostgreSQL.
- Configure Docker development environment.
- Configure authentication.
- Establish testing and linting.
- Configure internationalisation.

### Phase 3 — Property and tenant management

- Create property and apartment functionality.
- Populate the eight initial apartment records.
- Implement tenant management.
- Implement occupancy tracking.

### Phase 4 — Contract automation

- Implement tenancy agreements.
- Implement contract templates.
- Implement Word document generation.
- Implement PDF conversion.
- Implement document storage.
- Integrate Documenso through the signing abstraction; validate production requirements before deployment.

### Phase 5 — Financial management

- Implement payment obligations.
- Implement rental payment schedules.
- Implement monthly communal charges.
- Implement security deposit tracking.
- Implement manual payments.
- Implement payment allocation.
- Implement electronic receipts.
- Implement expense management.

### Phase 6 — Automated notifications

- Integrate transactional email delivery.
- Implement scheduled background tasks.
- Implement upcoming payment reminders.
- Implement overdue payment reminders.
- Implement payment confirmation emails.
- Implement signing notifications.
- Implement notification history and retry handling.

### Phase 7 — Financial analytics

- Implement dashboard metrics.
- Implement income and expense reports.
- Implement cash flow visualisation.
- Implement profit visualisation.
- Implement outstanding payment reports.
- Implement communal charge financial analysis.

### Phase 8 — Testing and production deployment

- Complete integration testing.
- Complete security testing.
- Verify financial calculations.
- Conduct landlord user acceptance testing.
- Configure VPS.
- Configure production deployment.
- Configure HTTPS.
- Configure backups.
- Verify backup restoration.
- Configure operational monitoring.

### Future releases

- Tenant dashboard.
- Tenant accounts.
- Online payments.
- Mobile Money integrations.
- Automated payment reconciliation.
- Digital property condition reports.
- Maintenance scheduling.
- Management of additional properties.
- Additional reporting and export features.

---

## Outstanding decisions and known inconsistencies

Maintain a dedicated section in the README for unresolved matters.

These currently include:

1. Final VPS hosting provider and server location.
2. Production domain name.
3. Documenso deployment details and production readiness.
4. Electronic signature licensing and certificate requirements.
5. Electronic signature compliance in Cameroon.
6. Personal data storage and cross-border transfer requirements.
7. Final approved French contract wording.
8. Communal reminder schedule and detailed historical data import workflow.
9. Existing tenant occupancy and payment information.
10. B2 floor layout and the numerical balcony count in the landlord's description.
11. Detailed saga coordination, event schemas, API contracts, internal credential format and key rotation.
12. Accounting policies, rounding of shared expense allocations, and communal charges on same-month turnover between different tenants.
13. Final data retention and backup strategy and provider.

Known historical contract inconsistencies include:

- Some agreements specify communal charges separately, while one B2 agreement includes them in the stated rent.
- One B2 agreement states 700,000 FCFA numerically but 750,000 FCFA in words.
- Older B1 and B2 agreements contain rental amounts different from the latest supplied prices.
- Historical communal charge payment schedules differ from the newly confirmed monthly collection arrangement.
- Some templates contain old contract dates.
- Article 13 is duplicated in the supplied tenancy agreement structure.
- The property condition report references a potentially incorrect contract article.
- Some apartment specifications differ between the property description and the contracts.

Do not silently resolve these issues through assumptions.

---


## Getting started

### Prerequisites

Anticipated tools include PyCharm, Git, Python 3.13, uv, Node.js, npm, Docker and Docker Compose. PostgreSQL and document conversion dependencies will be specified during implementation. The current Python 3.12 environment will be replaced when initialisation is authorised.

### Installation and local development

Pending project scaffolding. No working installation commands are available yet. The local `.venv` is not to be committed.

### Environment configuration

Pending implementation. Document required variables and provide a safe example without credentials when configuration is implemented. Never commit secrets or real tenant data.

### Running the application

Pending implementation; no runnable application or services exist yet. Update this section with verified commands as the project develops.

### Testing

The planned tools and critical scenarios are described in the testing strategy above. Commands are pending implementation.

## Deployment

Production deployment is planned for a provider-independent Ubuntu 24.04 LTS VPS using Docker Compose, Caddy, Gunicorn and private PostgreSQL. The provider, domain, data location and final backup strategy remain undecided. Backup and disaster recovery are mandatory: real tenant and financial information must not enter production until backups and restoration procedures are operational and tested.

Use structured application logs, Docker log rotation, internal background job monitoring, application health endpoints and UptimeRobot for external uptime monitoring. Do not expose confidential personal or financial information in logs or health endpoints. A complex observability stack is outside the MVP. Deployment and monitoring instructions remain pending implementation.

## Licensing and ownership

The application is intended for private use, while the source repository is public. Licensing and ownership arrangements have not yet been finalised; no open-source licence is assigned.

## Project maintenance and future Codex sessions

Read this README before substantial development. Respect confirmed requirements and the approved architecture; seek approval before introducing frameworks, infrastructure or expanding the MVP. Do not invent missing business rules; flag conflicts explicitly. Protect tenant and financial data, preserve existing functionality, test critical behaviour and update documentation when decisions or implementation change. Keep this README aligned with actual status, prefer maintainable solutions and never present projections as actual results. Detailed specifications may later move to `docs/` and be linked here.

