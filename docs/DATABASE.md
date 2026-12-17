# DASSO database specification

Version 1.0 design baseline. Business decisions marked approved are requirements; field layouts, exclusion implementation, and operational mechanisms are proposed designs subject to implementation validation. No physical databases or migrations have been created.

## Contents

[Identity](database/IDENTITY.md) · [Tenancy](database/TENANCY.md) · [Finance](database/FINANCE.md) · [Notifications](database/NOTIFICATIONS.md) · [Infrastructure](database/SHARED_INFRASTRUCTURE.md) · [Cross-service references](database/CROSS_SERVICE_REFERENCES.md) · [ERDs](database/ERD.md)

## Ownership, migration and financial integrity

Identity owns accounts and authentication; Tenancy owns property, tenant and contractual records; Finance owns obligations, cash transactions, allocations, deposits, expenses and receipts; Notifications owns delivery records. Each service has independent Django migrations, database role and access restricted to its own database. Deploy migrations per owner with tested backup and rollback procedures; do not assume rollback can erase issued financial or legal history. Documenso's storage and credentials are separate from the four core databases.

Finance stores whole FCFA as BIGINT and preserves original records and immutable snapshots. The financial transaction and outbox event commit locally together; cross-service steps are eventually consistent. Forecasts remain clearly labelled and are not seeded as actual transactions. Charge initial rent and deposit at signing, retain the tenancy identifier on renewal and do not recreate initial obligations. For the January 15 example, the January 2027–January 2028 occupancy incurs 13 full calendar-month communal charges, with the first due on move-in and no duplicate charge for a continuous renewal.

## Approved database architecture

DASSO uses the Database-per-Service pattern.

Initially, one PostgreSQL 17 instance shall host four logically independent databases.

| Microservice | Database |
|---|---|
| Identity and Gateway Service | dasso_identity |
| Property and Tenancy Service | dasso_tenancy |
| Financial Service | dasso_finance |
| Notification Service | dasso_notifications |

Each service shall have:

- Its own database.
- Its own database credentials.
- Its own database schema.
- Independent Django migrations.
- Independent database access permissions.
- Authoritative ownership of its business data.

Services must not directly query or modify another service's database.

Use:

- Ordinary foreign keys within individual databases.
- UUID references across service boundaries.
- REST APIs for synchronous communication.
- Transactional outbox and HTTP event delivery for asynchronous communication.
- Saga-based coordination for distributed business workflows.

Do not introduce cross-database foreign keys, shared unrestricted database access or distributed SQL transactions.

Documenso shall maintain separate database credentials and storage as required by its supported deployment configuration.

Documenso is not one of the four core DASSO databases.

---

## Approved database decisions

The following decisions have been explicitly approved by the developer.

| Decision ID | Decision |
|---|---|
| DB-TBD-001 | Support one primary tenant per tenancy agreement during the MVP. |
| DB-TBD-002 | Archive tenant records rather than permanently deleting relevant historical records, subject to lawful retention requirements. |
| DB-TBD-003 | Preserve official apartment rental price history. |
| DB-TBD-004 | Retain the same tenancy record when an agreement renews. |
| DB-TBD-005 | If a tenant moves in after the first day of the month, the initial communal charge is due on their move-in date. |
| DB-TBD-006 | Charge the full 50,000 FCFA communal charge for the tenant's final partial month. |

Additional previously approved requirements:

- The landlord manually allocates payments.
- Historical tenant and payment records can be imported.
- Shared expenses are divided equally among all eight apartments.
- Individual apartment expenses are attributed directly to that apartment.
- Security deposit refunds and deductions must be recorded.
- Physical contract signing and scanned signature uploads are supported.
- Electronic signatures through Documenso remain restricted from production until approved.
- French is the default application language.
- English is supported.
- Tenant identity information required by the original contracts and tenant email addresses are collected.

Update relevant existing documentation to reflect these decisions.

---

## Database design conventions

Use the following conventions throughout the database specification.

| Item | Standard |
|---|---|
| Business entity primary keys | UUID |
| Cross-service identifiers | UUID |
| Database naming | snake_case |
| Monetary amounts | BIGINT representing whole FCFA |
| Currency | XAF |
| Calendar dates | DATE |
| Timestamps | TIMESTAMP WITH TIME ZONE |
| Timestamp storage | UTC |
| Business timezone | Africa/Douala |
| Flexible structured metadata | JSONB where appropriate |
| Database migrations | Django migrations |
| Creation timestamp | created_at |
| Modification timestamp | updated_at where applicable |
| Archival timestamp | archived_at where applicable |

Framework-managed tables may retain their required native primary key types and naming conventions.

Do not unnecessarily replace Django or Django Allauth's established database models.

Use relational tables for authoritative business records. Do not use JSONB as a substitute for properly structured financial or relational data.

For every proposed table, document:

- Table name.
- Owning microservice.
- Purpose.
- Field name.
- PostgreSQL data type.
- Corresponding Django field type.
- Primary key.
- Foreign key.
- Cross-service reference where applicable.
- Nullability.
- Default value.
- Unique constraints.
- Check constraints.
- Exclusion constraints where applicable.
- Indexes.
- Relationship cardinality.
- Deletion and archival behaviour.
- Sensitive data classification.
- Important business rules.

Clearly distinguish approved requirements from proposed implementation-level choices.

---

## Database constraints and indexes

Create a detailed constraint catalogue for all four databases.

At minimum, document:

- Primary key constraints.
- Local foreign key constraints.
- Unique constraints.
- Composite unique constraints.
- Positive monetary amount checks.
- Valid date range checks.
- Tenancy overlap exclusion constraints.
- Rental price history exclusion constraints.
- Contract version uniqueness.
- Receipt uniqueness.
- Obligation generation uniqueness.
- Event deduplication constraints.
- Notification logical key uniqueness.
- Background job uniqueness where applicable.

Index design for frequently queried fields includes:

### Identity

- Normalised login email.
- Relevant account status fields.
- Audit timestamps.

### Tenancy

- Property and apartment references.
- Tenant search fields.
- Contract references.
- Tenancy commencement and closure dates.
- Contract status.
- Signing request status.
- Price effective periods.

### Finance

- Tenancy references.
- Obligation due dates.
- Payment dates.
- Payment status.
- Expense dates and categories.
- Receipt references.
- Deposit references.

### Notifications

- Scheduled notification dates.
- Processing status.
- Provider message references.
- Delivery attempt history.

### Infrastructure

- Outbox retry dates.
- Pending event delivery status.
- Inbox event identifiers.
- Background job availability.
- Processing lease expiry.

Prefer appropriate composite and partial indexes for common query patterns.

Avoid redundant indexes already provided by primary keys and uniqueness constraints.

Document any performance assumptions.

---

## Data security and lifecycle management

Security and lifecycle requirements include:

- Service-specific database roles.
- Least-privilege permissions.
- Private database network access.
- Sensitive field classification.
- Protection of tenant identity information.
- Secure credential management.
- Auditable administrative actions.
- Restricted access to document metadata.
- Controlled record archival.
- Appropriate retention considerations.
- Restricted financial record deletion.
- Backup and recovery requirements.

The detailed backup strategy remains deferred.

Operational and tested backups are mandatory before introducing real tenant and financial records into production.

Detailed data protection and hosting jurisdiction decisions remain deferred.

Do not claim that the application is legally compliant solely because security controls are documented.

Use anonymised or fictional examples throughout the documentation.

---

## Database acceptance tests

The following planned database-level and application-level tests use fictional data. They have not been implemented.

1. Duplicate apartment reference rejection.
2. Concurrent overlapping tenancy rejection.
3. Preservation of historical rental prices.
4. Prevention of overlapping price periods.
5. Tenancy renewal retaining the original tenancy identifier.
6. Prevention of duplicate initial rent on renewal.
7. Prevention of duplicate security deposits on renewal.
8. Correct initial six-month rent calculations.
9. Correct quarterly rent calculations.
10. Correct initial partial-month communal charge.
11. Correct final partial-month communal charge.
12. Prevention of duplicate communal charges during continuous tenancy renewals.
13. Partial payment allocation.
14. Full payment allocation.
15. One payment covering multiple obligations.
16. Multiple payments settling one obligation.
17. Prevention of excessive allocations.
18. Concurrent payment allocation safety.
19. Unallocated credit handling.
20. Payment reversal handling.
21. Security deposit refund limits.
22. Security deposit deduction limits.
23. Shared expense allocation.
24. Whole FCFA rounding reconciliation.
25. Prevention of duplicate original receipts.
26. Preservation of issued receipt snapshots.
27. Historical tenant onboarding.
28. Opening balance reconciliation.
29. Tenant archival preserving required history.
30. Duplicate outbox event delivery.
31. Consumer-side event deduplication.
32. Out-of-order event handling.
33. Failed job retry.
34. Concurrent worker safety.
35. Invalid signature upload token rejection.
36. Preservation of signed contract versions.
37. Unauthorised cross-service database access rejection.
38. Deposit exclusion from rental revenue.
39. Separation of advance cash receipts and earned income.
40. Database persistence after container restarts.

Traceability (test numbers refer to the list above):

| Tests | SRS references |
|---|---|
| 1–4 | FR-PROP-001, BR-007 |
| 5–7, 12 | FR-CON-001, FR-BILL-001, BR-001, BR-002, BR-005 |
| 8–9 | FR-BILL-001, BR-002, BR-003 |
| 10–11 | FR-BILL-001, BR-004 |
| 13–20 | FR-PAY-001, FR-ALLOC-001 |
| 21–22, 38 | FR-DEP-001, BR-005 |
| 23–24 | FR-EXP-001, FR-FIN-001, BR-008 |
| 25–26 | FR-REC-001 |
| 27–29 | FR-HIST-001, FR-TEN-001 |
| 30–34 | NFR-002, FR-NOT-001 |
| 35–36 | FR-SIGN-001, FR-CON-001 |
| 37, 40 | NFR-001, NFR-002 |
| 39 | FR-FIN-001, BR-002 |

---

## Outstanding detailed design decisions

The approved database architecture shall not be reopened unnecessarily.

However, explicitly document genuine remaining implementation details, including:

- Exact end-of-month date calculation for tenancy anniversaries.
- Communal charge treatment when different tenants occupy the same apartment within the same calendar month.
- Exact earned-income allocation and rounding across partial calendar months.
- Exact historical opening balance reconciliation workflow.
- Detailed activation prerequisites.
- Exact contract, tenancy and financial state transitions.
- Sensitive field encryption and key management.
- Detailed Saga coordination.
- Final event payload schemas.
- Document retention and lawful deletion policies.
- Backup and restoration implementation.
- PostgreSQL resource configuration.
- Final database performance benchmarks.

Where a technical recommendation is necessary, label it as proposed rather than claiming it has received explicit approval.

Do not introduce new business rules silently.

---


