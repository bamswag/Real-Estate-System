# DASSO — Software Requirements Specification

## Document control

Version 1.0 · Status: approved functional requirements; production decisions deferred · Owner: project developer · Property: Résidence DASSO, Bali, Douala, Cameroon. Implementation has not started. This specification supersedes conflicting older README statements.

## Table of contents

[Introduction](#introduction) · [Overall system description](#overall-system-description) · [User roles](#user-roles) · [Property information](#property-information) · [Business rules](#approved-business-rules) · [Functional requirements](#functional-requirements) · [Non-functional requirements](#non-functional-requirements) · [Financial requirements](#financial-requirements) · [Technology constraints](#technology-constraints) · [Workflows](#system-workflows) · [MVP scope](#mvp-scope-and-exclusions) · [Acceptance tests](#user-acceptance-tests) · [Traceability](#requirements-traceability) · [Decisions](#approved-and-deferred-decisions)

## Purpose and scope

Define testable MVP requirements for a private bilingual property management system for one eight-apartment building, and provide a baseline for subsequent architecture, database and API design.

## Definitions and terminology

An **obligation** is an amount due for a coverage period; a **payment** is money received; an **allocation** applies payment credit to an obligation. **Billing date**, **due date** and **coverage period** are distinct. A **deposit** is a refundable liability. XAF is the ISO currency code; FCFA is the local notation.

## Project background

The landlord currently relies on manually maintained documents and financial calculations. DASSO is intended to reduce this workload while preserving historical agreements and records.

## Introduction

DASSO is a private, bilingual property management web application designed for the landlord of Résidence DASSO, an eight-apartment residential building in Cameroon.

Its primary purpose is to automate tenancy agreement generation and management while simplifying tenant administration and financial management.

The system shall provide:

- Apartment management.
- Tenant management.
- Automated tenancy agreement generation.
- Physical contract signing and scanned signature uploads.
- Electronic signing, subject to legal and production approval.
- Rental payment tracking.
- Communal charge tracking.
- Security deposit management.
- Manual payment recording.
- Automated electronic receipts.
- Automated payment reminders.
- Expense management.
- Financial analytics and profit visualisation.
- Secure document storage.
- English and French language support.

The initial release shall manage only Résidence DASSO, while allowing future expansion.

---

## Overall system description

The approved architecture is **microservices architecture**.

Architectural requirements:

- Services shall have clearly defined business responsibilities.
- Services shall be independently deployable.
- Services shall communicate through explicitly defined interfaces.
- Each service shall have clear ownership of its business data.
- Services shall not directly modify another service's owned data.
- Financial operations shall remain consistent and auditable across service boundaries.
- Inter-service failures shall be handled appropriately.
- Duplicate requests and events shall be handled idempotently.
- Service health shall be observable.
- Services shall support containerised deployment using Docker Compose.
- Infrastructure shall remain appropriate for a solo developer and the initial workload of eight apartments.

Avoid unnecessarily creating a separate microservice for every database entity or minor feature.

The approved architecture has four services: Identity and Gateway, Tenancy, Finance and Notifications. Each owns a separate database on one initial PostgreSQL instance. REST provides synchronous communication; transactional outboxes and authenticated HTTP provide at-least-once event delivery, and sagas coordinate cross-service workflows. See [architecture](ARCHITECTURE.md) and [decision records](DECISIONS.md). Detailed schemas, interfaces, token format and saga coordination remain open.

Detailed schemas, interfaces and coordination mechanisms remain for subsequent design.

Kubernetes, Redis, Celery and additional message brokers are not approved components of the initial stack.

Do not introduce them without explicit approval.

---

## User roles

### Landlord

The primary authenticated user.

Responsibilities include:

- Managing apartments.
- Registering tenants.
- Generating tenancy agreements.
- Reviewing uploaded signed contracts.
- Recording and confirming payments.
- Allocating payments.
- Managing security deposits.
- Recording expenses.
- Reviewing financial reports.
- Monitoring notifications.

### Tenant

An external user who interacts with the system through email communications and secure, purpose-specific links.

Tenants shall be able to:

- Receive tenancy agreements.
- Receive signing instructions.
- Upload scanned signed contract pages.
- Electronically sign agreements when legally approved.
- Receive payment reminders.
- Receive electronic receipts.
- Receive relevant tenancy communications.

Tenants shall not require permanent accounts or a full tenant dashboard during the MVP.

### Developer

Responsible for authorised technical administration, development, maintenance and deployment.

The system is being developed by one developer, not two.

---

## Property information

### Apartment inventory

| Apartment | Type | Bedrooms | Monthly base rent (FCFA) |
|---|---|---:|---:|
| A1 | Apartment | 2 | 550,000 |
| A2 | Apartment | 2 | 550,000 |
| A3 | Apartment | 2 | 550,000 |
| A4 | Apartment | 2 | 550,000 |
| B1 | One-bedroom studio | 1 | 350,000 |
| B2 | Duplex | 3 | 750,000 |
| B3 | Duplex | 3 | 750,000 |
| B4 | One-bedroom studio | 1 | 400,000 |

All prices exclude communal charges.

Use the landlord's supplied apartment descriptions as the authoritative source for new agreements.

Where historical contract descriptions conflict with the landlord's descriptions, use the landlord's descriptions for future agreements.

For example, B2 shall use the landlord's stated balcony count rather than the conflicting historical contract description.

Do not invent property specifications that have not been supplied.

### Shared facilities

Preserve the existing documented facilities, including:

- Swimming pool.
- Garden.
- Shared rooftop terrace.
- Covered and uncovered parking.
- Security guardhouse.
- CCTV.
- Backup electricity generator.
- Borehole water supply.
- Staff facilities.
- Courtyard office.
- Rooftop facilities.

Apartment information shall be maintained as structured application data.

---

## Approved business rules

### BR-001 — Tenancy agreements

- Standard tenancy duration is one year.
- Tenancies renew for successive one-year periods unless appropriate termination notice is provided.
- Termination notice must generally be provided at least three months before the current tenancy period expires.
- Apartments are intended for residential use.
- Subletting requires written landlord approval.
- Unauthorised property modifications are prohibited.
- Landlord visits require at least 48 hours' written notice and an explanation of their purpose.
- Tenants are responsible for their individual water and electricity consumption.
- Tenants are responsible for applicable contract registration fees and occupancy-related taxes under the approved agreement.
- Tenants are responsible for the insurance specified in their agreement.
- Tenants must comply with the contractual property restoration and repainting requirements when leaving.
- Rent may be reviewed every three years according to the existing contractual provisions.
- Security deposit refunds follow an appropriate property condition inspection.

Preserve additional applicable contractual provisions already documented in the README.

Do not automate eviction, legal termination or formal legal notices.

Ordinary automated email reminders are not substitutes for legally required notices.

### BR-002 — Initial rental payments

Tenants shall pay six months' base rent upfront when signing their agreement.

Formula:

`initial_advance_rent = monthly_base_rent × 6`

### BR-003 — Subsequent rental payments

After the initial six-month period, rent shall be payable quarterly in advance.

Formula:

`quarterly_rent = monthly_base_rent × 3`

Approved billing rules:

- Quarterly rent shall be billed on the first day of the relevant payment month.
- The payment deadline shall be the fifth day of that month.
- Payments shall become overdue after the payment deadline if an outstanding amount remains.
- This rule applies even when a tenancy originally began halfway through a month.

Example:

A tenant begins their tenancy on January 15.

Their initial six-month rental period covers January 15 through July 14.

Their next quarterly rental payment shall be billed on July 1 and payable by July 5.

That payment covers the next contractual rental period beginning July 15.

Do not confuse billing dates, payment deadlines and rental coverage periods.

### BR-004 — Communal charges

- Every occupied apartment incurs a monthly communal charge of 50,000 FCFA.
- Communal charges are separate from base rent.
- Communal charges shall be billed monthly.
- Communal charges are normally payable on the first. For a move-in after the first, the full initial charge is due on the move-in date.
- A full 50,000 FCFA communal charge applies even when a tenant moves in halfway through the month.
- Communal charges shall not be prorated for partial initial months.
- The full charge also applies to the final partial month; avoid duplicating the charge when a continuous tenancy renews.
- Communal charges shall have independent obligations, payment allocations, balances and histories.
- Individual tenant water and electricity consumption is excluded.

The current approved monthly communal charge arrangement supersedes the historical six-month and quarterly communal charge wording for new agreements.

Historical signed agreements must remain unchanged.

### BR-005 — Security deposits

The security deposit shall equal two months' base rent, excluding communal charges.

Formula:

`security_deposit = monthly_base_rent × 2`

Security deposits shall be tracked as refundable liabilities rather than rental revenue.

The landlord shall be able to record:

- Deposits received.
- Amounts held.
- Approved deductions.
- Reasons for deductions.
- Amounts refunded.
- Outstanding refundable balances.
- Supporting notes or evidence.

Property condition inspections shall continue to take place outside the application during the MVP.

### BR-006 — Standard financial amounts

| Apartment | Monthly rent | Initial advance rent | Quarterly rent | Security deposit |
|---|---:|---:|---:|---:|
| A1 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 |
| A2 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 |
| A3 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 |
| A4 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 |
| B1 | 350,000 | 2,100,000 | 1,050,000 | 700,000 |
| B2 | 750,000 | 4,500,000 | 2,250,000 | 1,500,000 |
| B3 | 750,000 | 4,500,000 | 2,250,000 | 1,500,000 |
| B4 | 400,000 | 2,400,000 | 1,200,000 | 800,000 |

All amounts are in FCFA and exclude communal charges.

### BR-007 — Rental price changes

- Rental prices and standard payment frequencies are not individually negotiable.
- The landlord may update official apartment prices for future agreements.
- Price changes shall never silently modify historical or active signed contractual terms.
- Preserve official apartment rental price history.

### BR-008 — Shared expense allocation

Shared building expenses shall be divided equally among all eight apartments for apartment-level profitability calculations.

Formula:

`allocated_shared_expense = shared_expense ÷ 8`

Example:

A swimming pool maintenance expense of 200,000 FCFA results in an allocated expense of 25,000 FCFA per apartment.

The original expense shall be recorded once at the property level.

Apartment-level allocations are reporting allocations and must not cause the original expense to be counted multiple times.

Expenses directly attributable to an individual apartment shall be allocated to that apartment.

---


## Functional requirements

### FR-AUTH-001 — Authentication and account security

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

The system shall support:

- Secure landlord login and logout.
- Password recovery.
- Django session-based authentication.
- Django Allauth Headless.
- TOTP-based two-factor authentication.
- Recovery codes.
- Argon2id password hashing.
- Secure and HttpOnly session cookies.
- CSRF protection.
- Login rate limiting.
- Backend-enforced permissions.
- Restricted account creation.

Public registration, social authentication and browser-stored JWT authentication are not required.

The gateway uses short-lived signed internal credentials, and services use scoped service credentials. Exact token format, signing algorithm and key rotation remain to be specified.

### FR-DASH-001 — Landlord dashboard

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

Display:

- Total apartments.
- Occupied apartments.
- Vacant apartments.
- Occupancy percentage.
- Active tenancy agreements.
- Contracts awaiting action.
- Upcoming rental payments.
- Upcoming communal charge payments.
- Outstanding balances.
- Overdue payments.
- Expected income.
- Actual payments received.
- Expenses.
- Operating surplus.
- Recent transactions.
- Upcoming contract renewal deadlines.
- Notification and background job failures.

All financial metrics must originate from actual application records or clearly labelled projections.

### FR-PROP-001 — Apartment management

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

The landlord shall be able to:

- View all apartments.
- View apartment descriptions and specifications.
- View official rental prices.
- View occupancy status.
- View the current tenant.
- View tenancy history.
- Update approved property descriptions.
- Update rental prices for future contracts.
- View apartment-specific financial performance.

Prevent overlapping active tenancy periods for the same apartment.

### FR-TEN-001 — Tenant management

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

The landlord shall be able to register, view, search and update tenants.

One primary tenant is supported per tenancy during the MVP. Archive tenant records while preserving required history, subject to lawful retention. Retain the same tenancy identifier through renewals without duplicating initial rent or deposits.

Approved tenant information includes:

- Full name.
- Nationality.
- National identity card number (CNI).
- Identity card issuance date.
- Identity card issuance location.
- Occupation.
- Telephone number.
- Email address.
- Preferred communication language.

The identity information is required by the existing tenancy agreement structure.

Collect only the approved information necessary for contractual and property management purposes.

Do not assume that collecting identity card numbers requires uploading copies of identity cards.

Maintain:

- Tenancy history.
- Contract history.
- Payment history.
- Outstanding balances.
- Security deposit records.

Preserve relevant historical information after a tenant leaves.

### FR-HIST-001 — Existing tenant and historical data management

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

The landlord shall be able to onboard tenants who already occupy apartments before DASSO launches.

Support:

- Registering existing tenants.
- Associating existing tenants with occupied apartments.
- Recording original tenancy commencement dates.
- Uploading existing signed tenancy agreements.
- Recording historical rental payments.
- Recording historical communal charge payments.
- Recording existing security deposits.
- Recording outstanding obligations.
- Recording opening financial balances.

Existing tenants shall not be required to sign new contracts solely because the management system is being introduced.

Historical data entry must not duplicate transactions or incorrectly trigger new payment receipts and reminders.

Distinguish between historical records and newly received payments.

The detailed historical import workflow shall be designed subsequently.

### FR-CON-001 — Contract generation

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

The system shall:

- Generate tenancy agreements using approved templates.
- Automatically populate landlord information.
- Automatically populate tenant information.
- Automatically populate apartment information.
- Generate unique contract references.
- Calculate tenancy dates.
- Populate approved rental amounts.
- Calculate initial advance rent.
- Calculate quarterly rent.
- Calculate security deposits.
- Populate monthly communal charges.
- Convert monetary amounts into appropriate French words.
- Provide a contract preview.
- Allow landlord approval.
- Generate downloadable PDF documents.
- Maintain contract template versions.
- Preserve historical contractual terms.
- Track contract lifecycle status.
- Track renewal and expiry dates.

The approved template for future agreements shall reflect:

1. The landlord's current rental prices.
2. Six months' initial advance rent.
3. Quarterly subsequent rent payable by the fifth.
4. Monthly communal charges normally payable on the first, with the initial mid-month charge due on move-in.
5. Security deposits calculated using two months' base rent.
6. The landlord's current apartment descriptions.
7. Corrected duplicate Article 13 numbering, including subsequent numbering and references where necessary.

The final revised legal wording remains subject to landlord approval.

Do not alter existing signed agreements.

### FR-SIGN-001 — Physical contract signing

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

Physical signing and scanned signature uploads are approved MVP requirements.

The workflow shall support:

1. The landlord generates the tenancy agreement.
2. The landlord reviews and approves the agreement.
3. The tenant receives an email containing the agreement and signing instructions.
4. The tenant prints and physically signs the required contract page.
5. The tenant scans or photographs the signed page.
6. The tenant uploads the signed page through a secure link.
7. The landlord reviews and verifies the uploaded document.
8. The landlord completes or records their own required signature.
9. The system archives the complete agreement and associated signed pages.
10. The tenancy becomes eligible for activation.

Requirements:

- Tenants shall not require permanent accounts.
- Upload links shall be secure and time-limited.
- Uploaded documents shall be associated with the correct contract and template version.
- Uploaded files shall be validated.
- The original generated contract shall be preserved.
- Uploaded signature pages shall be preserved.
- The landlord shall verify the uploaded signature before approving the contract.
- An uploaded signature page alone shall not automatically establish that the agreement is fully executed.
- Rejected or incorrect uploads shall support resubmission.
- Signed records shall not be silently overwritten.

The application shall preserve sufficient information to associate the signed page with the complete agreement reviewed by the tenant.

The precise upload and document assembly implementation shall be designed subsequently.

### FR-ESIGN-001 — Electronic signatures

Priority: MVP development; production use gated. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

Documenso remains the selected electronic signature technology.

Electronic signing requirements include:

- Landlord and tenant signing.
- Secure signing links.
- Document preview.
- Signer verification.
- Explicit signing consent.
- Signing status tracking.
- Signing timestamps.
- Available signing audit evidence.
- Document integrity verification.
- Verified completion events.
- Secure archival of signed documents.
- Delivery of completed contracts to both parties.

However:

- Standard Documenso Community Edition signatures are not guaranteed to have the same statutory legal standing as handwritten signatures in Cameroon.
- The applicable certificate and electronic signature requirements remain unresolved.
- Production licensing and integration capabilities require verification.
- Do not claim that self-hosting Documenso establishes legal compliance.
- Electronic signing shall remain disabled for real production tenancy agreements until the required legal and technical validation has been completed.
- Physical signing shall remain available independently of Documenso.
- Development and testing may use fictional agreements.

Use an appropriate configuration mechanism to control electronic signing availability.

Do not allow unresolved electronic signature compliance to block the other MVP functionality.

### FR-BILL-001 — Payment obligation management

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

Generate and maintain separate financial obligations for:

- Initial advance rent.
- Subsequent quarterly rent.
- Monthly communal charges.
- Security deposits.

Each obligation shall identify:

- Associated tenant.
- Associated tenancy.
- Payment category.
- Amount.
- Billing date.
- Due date.
- Coverage period.
- Confirmed allocated amount.
- Outstanding balance.
- Settlement status.
- Timing status.

Settlement statuses:

- Unpaid.
- Partially paid.
- Fully paid.

Timing statuses:

- Upcoming.
- Due.
- Overdue.

These statuses shall be independent where appropriate.

An obligation can be both partially paid and overdue.

Support authorised corrections and adjustments.

Prevent duplicate obligations.

### FR-PAY-001 — Manual payment recording

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

The initial release shall not collect money directly.

The landlord shall manually record externally received payments.

Supported payment methods may include:

- Cash.
- Bank transfer.
- MTN Mobile Money.
- Orange Money.
- Cheque.
- Other external payment methods.

These are payment recording categories, not payment gateway integrations.

Record:

- Payment reference.
- Tenant.
- Associated tenancy.
- Amount received.
- Actual payment date.
- Recording date.
- Payment method.
- External transaction reference, where available.
- Confirmation status.
- Notes.
- Supporting evidence, where appropriate.

Support:

- Partial payments.
- Full payments.
- Advance payments.
- Overpayments.
- Unallocated credit.
- Multiple payments against one obligation.
- One payment covering multiple obligations.
- Audited corrections and reversals.

### FR-ALLOC-001 — Manual payment allocation

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

The landlord shall decide how received money is allocated.

Do not automatically prioritise rent, communal charges or security deposits without landlord selection.

Example:

A tenant owes:

- Rent: 550,000 FCFA.
- Communal charges: 50,000 FCFA.

The tenant pays 300,000 FCFA.

The landlord may allocate:

- All 300,000 FCFA towards rent; or
- 250,000 FCFA towards rent and 50,000 FCFA towards communal charges.

The system shall validate the allocation and calculate the remaining balances.

Payment allocations must not exceed the available payment amount.

Unallocated amounts shall remain identifiable as credit.

Financial confirmation and allocation operations shall maintain transaction consistency and auditability.

### FR-REC-001 — Electronic receipts

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

Automatically generate and email PDF receipts after confirmation of newly received payments.

Receipts shall contain:

- Unique receipt reference.
- Landlord or property information.
- Tenant information.
- Apartment reference.
- Payment date.
- Amount received.
- Payment method.
- Payment allocation breakdown.
- Relevant payment coverage periods.
- Applicable outstanding balances.

Requirements:

- Receipts shall reflect money actually received.
- Receipt references shall be unique.
- Issued receipts shall be preserved.
- Duplicate background processing shall not issue duplicate receipts.
- Payment reversals and receipt corrections shall remain traceable.
- Failed email delivery shall not invalidate confirmed financial transactions.
- Failed receipt delivery shall be retryable.

### FR-NOT-001 — Automated email notifications

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

Automatically notify tenants and the landlord regarding:

- Upcoming rental payments.
- Due rental payments.
- Overdue rental payments.
- Upcoming communal charges.
- Due communal charges.
- Overdue communal charges.
- Remaining outstanding balances.
- Confirmed payments.
- Electronic receipts.
- Contract signing instructions.
- Relevant contract status updates.

Approved rental reminder schedule:

| Event | Tenant | Landlord |
|---|---|---|
| 30 days before payment deadline | Yes | Optional |
| 7 days before payment deadline | Yes | Yes |
| 1 day before payment deadline | Yes | Optional |
| Payment deadline | Yes | Yes |
| 1 day overdue | Yes | Yes |
| 7 days overdue | Yes | Yes |
| 30 days overdue | Yes | Yes |

Communal charges shall use an independent monthly notification schedule.

Notification configuration shall support separate reminder intervals for rent and communal charges.

Do not invent an approved communal reminder schedule if one has not been explicitly established.

Requirements:

- Use accurate outstanding balances.
- Stop unnecessary reminders after settlement.
- Maintain notification history.
- Record delivery status where available.
- Support retry processing.
- Prevent duplicate notifications.
- Support English and French communications.
- Use the recipient's preferred language.

Use the `Africa/Douala` timezone for business scheduling.

### FR-EXP-001 — Expense management

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

The landlord shall be able to record:

- One-off expenses.
- Recurring expense budgets.
- Paid expenses.
- Unpaid expenses.
- Property-level expenses.
- Apartment-specific expenses.

Support:

- Expense amount.
- Expense category.
- Description.
- Expense date.
- Payment status.
- Payment method.
- Supplier.
- Supporting invoices or receipts.
- Notes.

Initial expense categories include:

- Air conditioning servicing.
- Generator fuel.
- Generator maintenance.
- Gardening.
- Swimming pool maintenance.
- Cleaning.
- Security personnel.
- General building maintenance.
- Other expenses.

Allow the landlord to create additional categories.

Shared expenses shall be allocated equally among all eight apartments for individual profitability reporting.

Recurring budgets shall not automatically become actual paid expenses.

### FR-DEP-001 — Security deposit management

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

The landlord shall be able to:

- Record received security deposits.
- View deposits held for each tenant.
- Record approved deductions.
- Specify deduction reasons.
- Record partial or full refunds.
- View remaining refundable balances.
- Review historical deposit transactions.

Prevent refunds and deductions exceeding the available deposit balance.

Deposits shall not be counted as rental income or operating profit.

### FR-FIN-001 — Financial analytics

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

Provide:

- Monthly income reports.
- Annual income reports.
- Monthly expense reports.
- Annual expense reports.
- Expected versus received income.
- Earned rental income.
- Cash flow reports.
- Operating surplus.
- Operating margin.
- Outstanding rental balances.
- Outstanding communal charge balances.
- Expense category breakdowns.
- Apartment-specific income.
- Apartment-specific expenses.
- Apartment-specific profitability.
- Communal charge income versus associated expenses.
- Occupancy analysis.
- Budget versus actual expense comparisons.

Support appropriate date, apartment and category filters.

Financial visualisation shall use actual stored records.

Clearly distinguish forecasts, budgets and projections from actual financial performance.

### FR-DOC-001 — Document management

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

Securely store:

- Contract templates.
- Generated tenancy agreements.
- Uploaded historical contracts.
- Scanned signature pages.
- Completed signed contracts.
- Electronic receipts.
- Expense invoices.
- Approved supporting documents.

Use private local VPS storage and persistent Docker volumes.

Enforce authorisation before document access.

Do not expose sensitive documents through publicly accessible directories.

Preserve historical document versions.

### FR-I18N-001 — Internationalisation

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

- French shall be the default application language.
- English shall be available through a language switcher.
- Core functionality shall be equivalent in both languages.
- Emails shall use the recipient's preferred communication language.
- Receipts shall support approved language templates.
- Contract wording shall use approved legal templates.
- Do not automatically translate legal clauses without approval.

Currency: XAF, displayed appropriately as FCFA.

Business timezone: `Africa/Douala`.

### FR-AUD-001 — Audit logging

Priority: MVP. Acceptance: the behaviours and constraints listed below are demonstrated with fictional data; see the related UAT cases.

Record significant actions including:

- Tenant record changes.
- Contract generation.
- Contract approval.
- Signature uploads.
- Signature verification.
- Contract activation.
- Payment confirmation.
- Payment allocations.
- Payment corrections and reversals.
- Deposit deductions and refunds.
- Significant expense adjustments.
- Administrative actions.

Each event shall identify the responsible user or system process and timestamp.

Protect audit records against unauthorised modification.

---

## Non-functional requirements

### NFR-001 — Security

Acceptance: verify the controls and behaviours below; performance targets remain to be established.

Require:

- HTTPS in production.
- Secure session management.
- MFA.
- Argon2id password hashing.
- Backend-enforced permissions.
- Input validation.
- CSRF protection.
- Login rate limiting.
- Secure file upload validation.
- Private document access.
- Secure integration credentials.
- Verified integration webhooks.
- Appropriate inter-service authentication and authorisation.
- Database network isolation.
- Sensitive information redaction from logs.

Never commit real tenant information, contracts, passwords or production credentials to Git.

### NFR-002 — Reliability

Acceptance: verify the controls and behaviours below; performance targets remain to be established.

Require:

- Idempotent background processing.
- Retry handling.
- Duplicate transaction prevention.
- Duplicate receipt prevention.
- Duplicate notification prevention.
- Financial transaction consistency.
- Appropriate inter-service failure handling.
- Persistent business data across deployments.
- Traceable processing failures.

Do not allow external email or signature provider failures to corrupt financial or tenancy records.

### NFR-003 — Performance

Acceptance: verify the controls and behaviours below; performance targets remain to be established.

The application shall remain responsive under the expected initial workload.

Contract generation, receipt generation and notification delivery shall not unnecessarily block unrelated landlord activities.

Final measurable performance targets shall be established during architecture and deployment testing.

### NFR-004 — Usability

Acceptance: verify the controls and behaviours below; performance targets remain to be established.

Require:

- Responsive desktop, tablet and mobile layouts.
- Clear French and English interfaces.
- Understandable validation feedback.
- Loading, empty and error states.
- Clear financial labels.
- Confirmation for important irreversible actions.
- Accessible navigation.
- Consistent interface components.

### NFR-005 — Maintainability

Acceptance: verify the controls and behaviours below; performance targets remain to be established.

Require:

- Clear microservice responsibilities.
- Explicit inter-service interfaces.
- Consistent coding conventions.
- Dependency lockfiles.
- Automated testing.
- Versioned database migrations.
- Documented APIs.
- Maintainable deployment configuration.
- Minimal unnecessary infrastructure complexity.

### NFR-006 — Monitoring

Acceptance: verify the controls and behaviours below; performance targets remain to be established.

Use UptimeRobot for external availability monitoring.

Provide:

- Structured logs.
- Health endpoints.
- Internal job monitoring.
- Container log rotation.
- Appropriate service availability checks.
- Failed operation visibility.

Do not publicly expose confidential service diagnostics or tenant information through health endpoints.

### NFR-007 — Backup and disaster recovery

Acceptance: verify the controls and behaviours below; performance targets remain to be established.

The backup provider and detailed recovery strategy are deferred until deployment planning.

However, operational and tested backups are mandatory before real tenant and financial records are introduced into production.

### NFR-008 — Privacy and legal requirements

Acceptance: verify the controls and behaviours below; performance targets remain to be established.

Detailed data protection and hosting jurisdiction decisions are deferred.

Do not allow this deferral to remove basic security and confidentiality requirements.

Do not claim that the application complies with all applicable laws merely because the technology stack has been approved.

---

## Financial requirements

### 8.1 Potential revenue

At full occupancy and full collection:

| Category | Monthly (FCFA) | Annual (FCFA) |
|---|---:|---:|
| Base rent | 4,450,000 | 53,400,000 |
| Communal charges | 400,000 | 4,800,000 |
| Total potential revenue | 4,850,000 | 58,200,000 |

### 8.2 Supplied operating expenses

| Expense | Cost (FCFA) | Frequency | Annual equivalent |
|---|---:|---|---:|
| Air conditioning servicing | 400,000 | Annually | 400,000 |
| Generator fuel and maintenance | 800,000 | Annual estimate | 800,000 |
| Gardening, pool maintenance, cleaning and security combined | 1,900,000 | Annual estimate | 1,900,000 |
| General building maintenance | 3,000,000 | Every two years | 1,500,000 |
| Total | | | 4,600,000 |

Do not invent individual costs within the combined expense estimate.

### 8.3 Projected operating performance

- Annual potential revenue: 58,200,000 FCFA.
- Annualised operating expenses: 4,600,000 FCFA.
- Estimated annual operating surplus: 53,600,000 FCFA.
- Estimated average monthly operating surplus: approximately 4,466,667 FCFA.
- Estimated operating margin: approximately 92.1%.

These projections assume full occupancy, full collection and the supplied operating expenses.

They exclude unreported expenses, taxes, financing costs and unexpected repairs.

Do not present these projections as verified net profit.

### 8.4 Accounting requirements

Distinguish between:

- Expected income.
- Actual money received.
- Earned income.
- Advance rental payments.
- Outstanding financial obligations.
- Refundable security deposits.
- Paid expenses.
- Unpaid expenses.
- Budgeted expenses.
- Operating cash flow.
- Operating surplus.

Example:

A B2 tenant pays 4,500,000 FCFA upfront for six months.

The full amount is recorded as a cash receipt on the actual payment date.

However, earned rental income shall be attributed to the appropriate six-month rental period.

Do not classify the entire advance payment as earned income for the month in which it was received.

Use exact monetary representations rather than floating-point arithmetic.

Prevent duplicate financial records, double counting and inconsistent allocations.

---

## Technology constraints

### Frontend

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

### Backend

- Python 3.13.
- Django 5.2 LTS.
- Django REST Framework.
- Django ORM.
- Django Allauth Headless.
- Django gettext.
- TOTP-based MFA.
- Argon2id.
- Gunicorn.
- uv.
- pyproject.toml.
- uv.lock.

### Database and automation

- PostgreSQL 17.
- Cron.
- Django management commands.
- PostgreSQL transactional outbox.
- Database-backed job locking.
- Idempotent job processing.
- Retry handling.
- Failed job monitoring.

Each of the four services owns its own database, credentials and migrations. Services producing events use local transactional outboxes; delivery tracking is per consumer.

Do not assume all microservices share unrestricted access to a single database.

### API documentation

- drf-spectacular.
- OpenAPI.
- Swagger UI.

Generated frontend API types remain a recommended implementation approach.

### Document generation

- docxtpl.
- LibreOffice Headless.
- WeasyPrint.
- num2words or an appropriately tested equivalent.
- Documenso, subject to production validation.
- Private local VPS document storage.

### Transactional email

- Brevo REST API.
- Delivery tracking where available.
- Notification history.
- Retry handling.
- SPF, DKIM and DMARC configuration during deployment.

### Infrastructure

- Microservices architecture.
- Linux VPS.
- Ubuntu 24.04 LTS.
- Docker.
- Docker Compose.
- Caddy.
- HTTPS.
- Persistent Docker volumes.
- Structured application logs.
- Docker log rotation.
- Application health endpoints.
- Internal background job monitoring.
- UptimeRobot for external uptime monitoring.

The final VPS provider and domain name are not yet selected.

Do not introduce additional infrastructure without approval.

### Development and testing

- PyCharm.
- Codex.
- Git.
- Private GitHub repository.
- GitHub Actions.
- pytest.
- pytest-django.
- Factory Boy.
- Vitest.
- React Testing Library.
- Playwright.
- Ruff.
- ESLint.
- Prettier.

Use a simple solo-developer Git workflow:

- main
- feature/*
- fix/*
- docs/*

A permanent develop branch is unnecessary.

---

## MVP scope and exclusions

The following are excluded from the initial release:

- Online payment gateways.
- Automated Mobile Money collections.
- Automated bank reconciliation.
- Permanent tenant accounts.
- Full tenant dashboard.
- Digital property inspections.
- Maintenance scheduling.
- Maintenance work orders.
- Public property marketplace.
- Management of multiple properties.
- Kubernetes.
- Celery.
- Redis for core DASSO background processing.

Physical signing and tenant signature uploads are explicitly included.

Electronic signing may be developed and tested but shall remain restricted from live use pending approval.

Recording maintenance expenses remains within scope.

---

## System workflows

These logical workflows show business steps, not service boundaries.

```mermaid
flowchart LR
  A[Register tenant] --> B[Select apartment] --> C[Generate and review contract]
  D[Send physical agreement] --> E[Tenant signs and uploads] --> F[Landlord verifies and archives]
  G[Executed agreement] --> H[Activate tenancy] --> I[Generate obligations]
  J[Active tenancy] --> K[Bill rent and communal charges] --> L[Track due dates]
  M[Record payment] --> N[Confirm payment] --> O[Landlord allocates funds]
  P[New confirmed payment] --> Q[Generate unique receipt] --> R[Email and retry delivery]
  S[Check outstanding balance] --> T[Check reminder schedule] --> U[Notify and record status]
  V[External inspection] --> W[Record approved deduction] --> X[Record refund and balance]
  Y[Register existing tenant] --> Z[Record historical contract and balances] --> AA[Review without duplicate notices]
  AB[Record property expense once] --> AC[Allocate equally to eight apartments] --> AD[Financial reports]
```

### Tenant registration and contract generation

Register tenant → Select apartment → Generate agreement → Landlord preview

### Physical signing

Send agreement → Tenant signs and uploads → Landlord verifies → Archive signed pages

### Tenancy activation

Agreement complete → Verify execution → Activate tenancy → Generate obligations

### Billing

Active tenancy → Generate rent obligations → Generate communal obligations → Track due dates

### Manual payment allocation

Record payment → Confirm receipt → Landlord selects allocations → Update balances

### Electronic receipts

Confirmed new payment → Generate unique receipt → Email receipt → Retry delivery if needed

### Payment reminders

Check outstanding balance → Check schedule → Send reminder → Record delivery

### Deposit refund and deductions

Inspection outside system → Approve deduction → Record refund → Update held balance

### Historical onboarding

Register existing tenant → Record original contract → Enter historical payments and balances → Review

### Expense allocation and reporting

Record expense once → Allocate shared amount across eight apartments → Calculate reports
## User acceptance tests

Use fictional data. Each case requires the system and relevant test environment to be available; additional preconditions are listed below.

| ID | Requirement | Preconditions | User action | Expected result |
|---|---|---|---|---|
| UAT-001 | FR-AUTH-001 | Valid landlord account and MFA enrolled | Log in with password and TOTP, then log out | Access is granted and session ends on logout |
| UAT-002 | FR-TEN-001 | Landlord signed in | Register fictional tenant with approved details | Tenant is searchable with supplied details |
| UAT-003 | FR-HIST-001 | Fictional historical records available | Onboard existing tenant, contract, payments, deposit and balances | History is preserved without duplicate receipt or reminder |
| UAT-004 | FR-CON-001 | Tenant and vacant apartment exist | Generate and preview agreement | Correct template, parties and terms are shown |
| UAT-005 | FR-CON-001 | B2 selected | Generate agreement | Initial rent is 4,500,000 FCFA |
| UAT-006 | FR-BILL-001 | B2 tenancy exists | Calculate quarterly rent | Amount is 2,250,000 FCFA |
| UAT-007 | FR-BILL-001 | Quarterly period approaching | Generate obligation | Billing date is first and due date fifth |
| UAT-008 | FR-BILL-001 | Tenancy starts January 15 | Generate next quarterly obligation | Billed July 1, due July 5, coverage starts July 15 |
| UAT-009 | FR-BILL-001 | Tenancy starts mid-month | Generate initial communal charge | Full 50,000 FCFA is due |
| UAT-010 | FR-DEP-001 | B2 selected | Calculate deposit | Deposit is 1,500,000 FCFA excluding communal charges |
| UAT-011 | FR-PROP-001 | Active tenancy exists | Create overlapping tenancy for same apartment | Overlap is rejected |
| UAT-012 | FR-SIGN-001 | Approved fictional contract exists | Send physical signing instructions | Tenant receives agreement and instructions |
| UAT-013 | FR-SIGN-001 | Valid time-limited link exists | Upload signed page | Validated page is associated with correct contract |
| UAT-014 | FR-SIGN-001 | Uploaded page awaits review | Verify upload and record landlord signature | Approval is recorded; incomplete execution is not assumed |
| UAT-015 | FR-ESIGN-001 | Production legal or technical validation incomplete | Attempt electronic signing | Feature remains disabled; physical signing remains available |
| UAT-016 | FR-PAY-001 | Outstanding obligation exists | Record partial payment | Confirmed payment and remaining balance are correct |
| UAT-017 | FR-PAY-001 | Outstanding obligation exists | Record full payment | Confirmed payment settles the obligation |
| UAT-018 | FR-ALLOC-001 | Rent 550,000 and charges 50,000 outstanding | Record 300,000 and allocate 250,000 to rent and 50,000 to charges | Balances are 300,000 and zero |
| UAT-019 | FR-ALLOC-001 | Confirmed payment exceeds selected allocation | Allocate part of payment | Remaining amount is identifiable as credit |
| UAT-020 | FR-REC-001 | New payment confirmed | Process receipt | One PDF receipt reflects received money and allocations |
| UAT-021 | FR-REC-001 | Receipt already issued | Retry receipt job | No duplicate receipt is issued |
| UAT-022 | FR-NOT-001 | Unpaid obligation is one day overdue | Run reminder processing | Tenant and landlord are notified with current balance |
| UAT-023 | FR-NOT-001 | Obligation fully settled | Run reminder processing | No unnecessary payment reminder is sent |
| UAT-024 | FR-NOT-001 | Email provider fails | Process notification and retry | Failure is visible and retryable; financial record remains intact |
| UAT-025 | FR-DEP-001 | Deposit balance exists | Record approved deduction with reason | Held balance decreases with audit record |
| UAT-026 | FR-DEP-001 | Deposit balance exists | Record partial refund | Refund and remaining balance are recorded; excess is rejected |
| UAT-027 | FR-EXP-001 | Landlord signed in | Record paid property expense | Expense is stored once with correct status |
| UAT-028 | FR-EXP-001 | 200,000 FCFA shared expense exists | Run apartment report | 25,000 FCFA is allocated to each of eight apartments without duplicating property expense |
| UAT-029 | FR-FIN-001 | Apartment income and expenses exist | View apartment profitability | Direct and allocated shared expenses are reflected correctly |
| UAT-030 | FR-FIN-001 | B2 six-month advance is received | View cash and earned income | Cash is recorded on receipt; earned income follows coverage period |
| UAT-031 | FR-DEP-001 | Deposit received | View operating profit | Deposit is excluded from revenue and profit |
| UAT-032 | FR-I18N-001 | Landlord signed in | Switch French to English | Core functionality and interface are available in selected language |
| UAT-033 | FR-DOC-001 | Unauthorised requester | Request private contract | Access is denied |
| UAT-034 | FR-CON-001 | Signed agreement exists | Change current apartment price | Signed terms and document remain unchanged |
| UAT-035 | FR-NOT-001 | Job already processed | Retry the same job | No duplicate financial record, receipt or notification is created |
| UAT-036 | FR-FIN-001 | A dependent service is unavailable | Process a financial operation and recover | Failure is visible and retried safely without financial corruption |

## Requirements traceability

| Requirement | Acceptance tests |
|---|---|
| FR-AUTH-001 | UAT-001 |
| FR-DASH-001 | Verification of listed acceptance criteria during integration testing |
| FR-PROP-001 | UAT-011 |
| FR-TEN-001 | UAT-002 |
| FR-HIST-001 | UAT-003 |
| FR-CON-001 | UAT-004, UAT-005, UAT-034 |
| FR-SIGN-001 | UAT-012, UAT-013, UAT-014 |
| FR-ESIGN-001 | UAT-015 |
| FR-BILL-001 | UAT-006, UAT-007, UAT-008, UAT-009 |
| FR-PAY-001 | UAT-016, UAT-017 |
| FR-ALLOC-001 | UAT-018, UAT-019 |
| FR-REC-001 | UAT-020, UAT-021 |
| FR-NOT-001 | UAT-022, UAT-023, UAT-024, UAT-035 |
| FR-EXP-001 | UAT-027, UAT-028 |
| FR-DEP-001 | UAT-010, UAT-025, UAT-026, UAT-031 |
| FR-FIN-001 | UAT-029, UAT-030, UAT-036 |
| FR-DOC-001 | UAT-033 |
| FR-I18N-001 | UAT-032 |
| FR-AUD-001 | Verification of listed acceptance criteria during integration testing |

## Approved and deferred decisions

The following table supersedes the unresolved decisions in earlier documentation.

| ID | Decision | Status |
|---|---|---|
| TBD-001 | Collect contract-required tenant information, including identity information and email addresses. | Approved |
| TBD-002 | Update future contract templates to reflect current prices, monthly communal charges and corrected article numbering. | Approved; final legal wording requires landlord approval |
| TBD-003 | Security deposit equals two months' base rent, excluding communal charges. | Approved |
| TBD-004 | Communal charges are normally due on the first; an initial mid-month charge is due on move-in. | Approved |
| TBD-005 | Quarterly rent billed on the first and payable by the fifth, including mid-month tenancies. | Approved |
| TBD-006 | Full communal charge applies regardless of the initial move-in date. | Approved |
| TBD-007 | Physical signing with tenant-uploaded scanned signature pages and landlord verification. | Approved |
| TBD-008 | Documenso production licensing, certificates and electronic signature compliance. | Deferred |
| TBD-009 | Proposed rental payment reminder intervals. | Approved |
| TBD-010 | Existing tenant registration, historical contracts, previous payments and outstanding balances. | Approved |
| TBD-011 | Use the landlord's apartment descriptions. | Approved |
| TBD-012 | Divide shared expenses equally among all eight apartments. | Approved |
| TBD-013 | Production VPS provider. | Deferred |
| TBD-014 | Production domain name. | Deferred |
| TBD-015 | Backup and recovery strategy. | Deferred |
| TBD-016 | UptimeRobot for external uptime monitoring. | Approved |
| TBD-017 | Detailed data protection and hosting jurisdiction decisions. | Deferred |
| TBD-018 | French as the default language, with English available. | Approved |
| TBD-019 | drf-spectacular, OpenAPI and Swagger UI. | Approved |
| TBD-020 | Security deposit refund and deduction tracking. | Approved |
| TBD-021 | Landlord-controlled manual payment allocation. | Approved |

Additionally:

- Microservices architecture is approved.
- Python 3.13 is approved.
- The project has one developer.
- Documenso is the selected electronic signing technology.
- Brevo is the selected transactional email provider.
- Documents shall be stored privately on the local VPS.
- Cron, Django management commands and PostgreSQL transactional outbox are approved.

Do not reopen approved decisions without a specific reason.

If genuine ambiguities remain, document them separately rather than silently inventing business rules.

---


## External interface requirements

The landlord uses a responsive bilingual browser interface. Tenants receive emails and use secure purpose-specific links for uploads or approved electronic signing. Brevo REST API delivers transactional email; Documenso APIs and verified webhooks support gated electronic signing. The gateway routes requests using signed internal credentials; detailed interface contracts and failure handling will be specified during API and workflow design.

## Security requirements

Apply NFR-001 and the authentication, document and audit requirements above. Protect secrets, validate uploads, authorise downloads, isolate databases and redact confidential data from logs and health endpoints. Production use of real data requires operational, tested backups and restoration.

## Acceptance criteria

MVP acceptance requires the applicable functional requirements and the UAT cases below to pass with fictional data. Electronic signing for real production agreements additionally requires legal, licensing, certificate and integration validation. Performance thresholds and detailed distributed failure tests remain to be defined.

## Dependencies and assumptions

The supplied landlord descriptions govern new agreements, but the numerical B2 balcony count is not present in the available documents and must be obtained before it is populated. Exact rounding for shared expenses not divisible by eight, same-month turnover between different tenants, and allocation or receipt changes after confirmation remain to be specified. Do not infer legal compliance from these requirements.

## Requirements change management

Record proposed changes with rationale, affected requirement IDs, acceptance tests and approval status. The project owner approves business and scope changes; update this SRS, the README and traceability when decisions change. Preserve existing signed agreements.

## Document approval status

Functional decisions in this specification are approved as supplied. Legal contract wording, electronic signing production readiness and the deferred decisions above still require the relevant approvals. No separate signed approval record is asserted.

