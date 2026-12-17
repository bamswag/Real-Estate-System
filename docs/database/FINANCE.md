# Finance database


## Proposed field-level data dictionary

This is an implementation design, not an existing schema. All tables are owned by finance. Unless shown nullable, columns are NOT NULL; no database default is assumed except those listed below. FK deletion is RESTRICT/PROTECT unless noted. Local history and issued records are retained; lawful retention/deletion policies remain to be established. Text fields are limited as indicated; JSONB is not authoritative for financial amounts. All tables have UUID `id` primary key (Django UUIDField, generated application-side) and `created_at` timestamptz (DateTimeField, application creation time); explicit source IDs below are unique alternate keys, not cross-database foreign keys. Sensitive classification: personal names/contact, email, document metadata and rendered content are confidential; credentials, token hashes and identity numbers are restricted; financial values and audit metadata are confidential. Internal event payloads are data-minimised.

### `property_references`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| property_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| source_version | bigint / BigIntegerField | No | No default |
| updated_at | timestamptz / DateTimeField | No | No default |

### `apartment_references`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| apartment_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| property_id | uuid / ForeignKey | No | Local FK → property_references.property_id; PROTECT |
| reference | varchar(255) / CharField | No | No default |
| source_version | bigint / BigIntegerField | No | No default |
| updated_at | timestamptz / DateTimeField | No | No default |

### `tenant_references`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| tenant_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| display_name | varchar(255) / CharField | No | No default |
| preferred_language | varchar(2) / CharField | No | Application default 'fr'; fr/en check |
| source_version | bigint / BigIntegerField | No | No default |
| updated_at | timestamptz / DateTimeField | No | No default |

### `tenancy_references`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| tenancy_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| tenant_id | uuid / ForeignKey | No | Local FK → tenant_references.tenant_id; PROTECT |
| apartment_id | uuid / ForeignKey | No | Local FK → apartment_references.apartment_id; PROTECT |
| property_id | uuid / ForeignKey | No | Local FK → property_references.property_id; PROTECT |
| tenancy_status | varchar(255) / CharField | No | No default |
| source_version | bigint / BigIntegerField | No | No default |
| updated_at | timestamptz / DateTimeField | No | No default |

### `tenancy_term_references`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| term_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| tenancy_id | uuid / ForeignKey | No | Local FK → tenancy_references.tenancy_id; PROTECT |
| period_start | date / DateField | No | No default |
| period_end_exclusive | date / DateField | No | No default |
| contractual_payment_terms | jsonb / JSONField | No | No default |
| source_version | bigint / BigIntegerField | No | No default |
| updated_at | timestamptz / DateTimeField | No | No default |

### `billing_schedules`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| tenancy_id | uuid / ForeignKey | No | Local FK → tenancy_references.tenancy_id; PROTECT |
| tenancy_term_id | uuid / ForeignKey | Yes | Local FK → tenancy_term_references.term_id; PROTECT |
| payment_category | varchar(255) / CharField | No | No default |
| amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| frequency | varchar(255) / CharField | No | No default |
| start_date | date / DateField | No | No default |
| end_date_exclusive | date / DateField | Yes | No default |
| status | varchar(255) / CharField | No | No default |

### `payment_obligations`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| schedule_id | uuid / ForeignKey | Yes | Local FK → billing_schedules.id; PROTECT |
| tenancy_id | uuid / ForeignKey | No | Local FK → tenancy_references.tenancy_id; PROTECT |
| tenancy_term_id | uuid / ForeignKey | Yes | Local FK → tenancy_term_references.term_id; PROTECT |
| category | varchar(255) / CharField | No | No default |
| amount_due | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| billing_date | date / DateField | No | No default |
| due_date | date / DateField | No | No default |
| period_start | date / DateField | Yes | No default |
| period_end_exclusive | date / DateField | Yes | No default |
| source_type | varchar(255) / CharField | No | No default |
| generation_key | varchar(255) / CharField | No | No default |

### `obligation_adjustments`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| obligation_id | uuid / ForeignKey | No | Local FK → payment_obligations.id; PROTECT |
| adjustment_amount | bigint / BigIntegerField | No | No default; signed amount |
| adjustment_type | varchar(255) / CharField | No | No default |
| reason | text / TextField | No | No default |
| approved_by | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |

### `payment_methods`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| name | varchar(255) / CharField | No | No default |
| is_active | boolean / BooleanField | No | Application default true |

### `payments`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| payment_reference | varchar(255) / CharField | No | No default |
| tenancy_id | uuid / ForeignKey | No | Local FK → tenancy_references.tenancy_id; PROTECT |
| amount_received | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| payment_date | date / DateField | No | No default |
| recorded_at | timestamptz / DateTimeField | No | No default |
| payment_method_id | uuid / ForeignKey | No | Local FK → payment_methods.id; PROTECT |
| external_transaction_reference | varchar(255) / CharField | Yes | No default |
| status | varchar(255) / CharField | No | No default |
| recorded_by | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| confirmed_by | uuid / UUIDField | Yes | UUID reference; owner and validation in cross-service matrix |
| confirmed_at | timestamptz / DateTimeField | Yes | No default |
| source_type | varchar(255) / CharField | No | No default |
| notes | text / TextField | Yes | No default |

### `payment_allocations`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| payment_id | uuid / ForeignKey | No | Local FK → payments.id; PROTECT |
| obligation_id | uuid / ForeignKey | No | Local FK → payment_obligations.id; PROTECT |
| allocated_amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| allocated_by | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |

### `payment_reversals`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| payment_id | uuid / ForeignKey | No | Local FK → payments.id; PROTECT |
| reversal_amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| reason | text / TextField | No | No default |
| reversed_by | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| reversed_at | timestamptz / DateTimeField | No | No default |

### `allocation_reversals`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| allocation_id | uuid / ForeignKey | No | Local FK → payment_allocations.id; PROTECT |
| reversal_amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| reason | text / TextField | No | No default |
| reversed_by | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| reversed_at | timestamptz / DateTimeField | No | No default |

### `security_deposits`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| tenancy_id | uuid / ForeignKey | No | Local FK → tenancy_references.tenancy_id; PROTECT |
| obligation_id | uuid / ForeignKey | No | Local FK → payment_obligations.id; PROTECT |
| required_amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| status | varchar(255) / CharField | No | No default |

### `deposit_transactions`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| deposit_id | uuid / ForeignKey | No | Local FK → security_deposits.id; PROTECT |
| source_allocation_id | uuid / ForeignKey | Yes | Local FK → payment_allocations.id; PROTECT |
| transaction_type | varchar(255) / CharField | No | No default |
| amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| reason | text / TextField | Yes | No default |
| transaction_date | date / DateField | No | No default |
| recorded_by | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| reverses_id | uuid / ForeignKey | Yes | Local FK → deposit_transactions.id; PROTECT |

### `deposit_documents`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| deposit_transaction_id | uuid / ForeignKey | No | Local FK → deposit_transactions.id; PROTECT |
| document_id | uuid / ForeignKey | No | Local FK → documents.id; PROTECT |

### `expense_categories`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| name | varchar(255) / CharField | No | No default |
| description | text / TextField | Yes | No default |

### `expenses`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| property_id | uuid / ForeignKey | No | Local FK → property_references.property_id; PROTECT |
| apartment_id | uuid / ForeignKey | Yes | Local FK → apartment_references.apartment_id; PROTECT |
| category_id | uuid / ForeignKey | No | Local FK → expense_categories.id; PROTECT |
| description | text / TextField | No | No default |
| amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| expense_date | date / DateField | No | No default |
| supplier | varchar(255) / CharField | Yes | No default |
| allocation_type | varchar(255) / CharField | No | No default |

### `expense_payments`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| expense_id | uuid / ForeignKey | No | Local FK → expenses.id; PROTECT |
| amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| payment_date | date / DateField | No | No default |
| payment_method_id | uuid / ForeignKey | No | Local FK → payment_methods.id; PROTECT |

### `expense_allocations`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| expense_id | uuid / ForeignKey | No | Local FK → expenses.id; PROTECT |
| apartment_id | uuid / ForeignKey | No | Local FK → apartment_references.apartment_id; PROTECT |
| allocated_amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |

### `recurring_expense_budgets`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| category_id | uuid / ForeignKey | No | Local FK → expense_categories.id; PROTECT |
| amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| frequency | varchar(255) / CharField | No | No default |
| effective_from | date / DateField | No | No default |
| effective_until | date / DateField | Yes | No default |

### `expense_documents`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| expense_id | uuid / ForeignKey | No | Local FK → expenses.id; PROTECT |
| document_id | uuid / ForeignKey | No | Local FK → documents.id; PROTECT |

### `expense_adjustments`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| expense_id | uuid / ForeignKey | No | Local FK → expenses.id; PROTECT |
| amount | bigint / BigIntegerField | No | No default; signed amount |
| reason | text / TextField | No | No default |
| actor_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |

### `documents`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| storage_key | varchar(255) / CharField | No | No default |
| original_filename | varchar(255) / CharField | No | No default |
| mime_type | varchar(255) / CharField | No | No default |
| file_size | bigint / BigIntegerField | No | No default |
| sha256_hash | varchar(255) / CharField | No | No default |

### `receipts`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| payment_id | uuid / ForeignKey | No | Local FK → payments.id; PROTECT |
| receipt_number | varchar(255) / CharField | No | No default |
| total_amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| issued_at | timestamptz / DateTimeField | No | No default |
| document_id | uuid / ForeignKey | No | Local FK → documents.id; PROTECT |
| status | varchar(255) / CharField | No | No default |
| kind | varchar(255) / CharField | No | No default |
| snapshot | jsonb / JSONField | No | No default |

### `receipt_line_items`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| receipt_id | uuid / ForeignKey | No | Local FK → receipts.id; PROTECT |
| obligation_id | uuid / ForeignKey | Yes | Local FK → payment_obligations.id; PROTECT |
| category | varchar(255) / CharField | No | No default |
| amount | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| period_start | date / DateField | Yes | No default |
| period_end_exclusive | date / DateField | Yes | No default |

### `receipt_corrections`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| original_receipt_id | uuid / ForeignKey | No | Local FK → receipts.id; PROTECT |
| replacement_receipt_id | uuid / ForeignKey | Yes | Local FK → receipts.id; PROTECT |
| reason | text / TextField | No | No default |

### `import_batches`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| cutover_date | date / DateField | No | No default |
| source_type | varchar(255) / CharField | No | No default |
| status | varchar(255) / CharField | No | No default |
| created_by | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |

### `opening_balances`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| batch_id | uuid / ForeignKey | No | Local FK → import_batches.id; PROTECT |
| tenancy_id | uuid / ForeignKey | No | Local FK → tenancy_references.tenancy_id; PROTECT |
| category | varchar(255) / CharField | No | No default |
| amount | bigint / BigIntegerField | No | No default; signed amount |
| as_of | date / DateField | No | No default |
| source_reference | varchar(255) / CharField | Yes | No default |

### Integrity, indexes and lifecycle

Every local FK represents many child rows to one parent; a nullable FK makes the parent association optional. Index foreign keys and choose composite indexes described in the constraints below; avoid duplicating unique-index coverage. No cross-service UUID is a physical foreign key. Application services enforce permissions and history retention; do not cascade-delete financial, contract or audit history.

- Unique external identifiers in each reference table; unique payment_reference, generation_key, receipt_number and one original receipt per payment using a partial unique index WHERE kind = 'ORIGINAL'. Unique (expense_id, apartment_id); unique (batch_id, tenancy_id, category, as_of) is a proposed opening-position guard. Confirm date ranges, positive payments/allocations/reversals, nonzero adjustments and nonnegative obligations; deposit periods may both be null. Obligations for rent/communal periods require both dates and end > start.
- Generation keys include tenancy, category, coverage and schedule identity, stable across retries and renewal; explicitly reconcile legitimate adjustments. Lock payment, obligations and deposits in deterministic UUID order inside one transaction, validate same-tenancy allocations, net effective amounts and limits, then write allocations, deposit movements, idempotency and outbox. CHECK constraints alone cannot protect multi-row sums. Reversals are positive magnitudes; signed adjustments add to the obligation; reversing an allocation decreases its effective amount. Prevent reversing a payment while unreversed allocations would exceed its remaining funds.
- Deposit balance = effective receipts minus deductions and refunds, with reversals tied to original transactions; deposit cash is counted once at payment, never as rental profit. Expense allocation is reporting only: proposed deterministic remainder distributes floor(amount/8) to each and one extra FCFA to the first remainder apartments sorted by stable apartment UUID; allocations sum to the original and include vacancies. Property totals count only the original expense.
- Issued receipt snapshot is immutable and reconciles receipt lines plus unallocated credit to payment; subsequent corrections create traceable replacement records, never another original. Confirmed payment survives receipt/email failure. Detailed import vs cutover opening balances must be reconciled by mutually exclusive coverage per tenancy/category/cutover, guarded transactionally; the exact operator workflow remains open.
- Index obligations (due_date, tenancy_id), payment (tenancy_id, payment_date), expenses (expense_date, category_id), and receipt/deposit lookup. Timing and settlement statuses are derived, not indexed as mutable stored columns. No stored independently editable balance or profit. Partial-month earned-income allocation and rounding await approval.

Acceptance scenarios: [database tests 6–28 and 38–39](../DATABASE.md#database-acceptance-tests), including concurrent allocations, no duplicate initial obligations, deposit limits and receipt immutability. See the [finance ERD](ERD.md#finance-database). External projection IDs are unique alternate keys; local ForeignKey fields use Django `to_field` to reference them and must not be confused with cross-database FKs.
> Design specification: implementation choices are proposed unless explicitly identified as approved. No schema has been deployed. Refer to the [ERD reference](ERD.md) and [database overview](../DATABASE.md).

## Financial database

Database: `dasso_finance`

The Financial Service is the authoritative source for monetary obligations, transactions, allocations, deposits, expenses, receipts and financial reporting.

Financial operations shall remain within one service-owned database.

### Cross-service reference tables

#### tenancy_references

Principal fields:

- tenancy_id
- tenant_id
- apartment_id
- property_id
- tenancy_status
- source_version
- updated_at

#### tenancy_term_references

Principal fields:

- term_id
- tenancy_id
- period_start
- period_end_exclusive
- contractual_payment_terms
- source_version

#### apartment_references

Maintain necessary apartment identifiers, property membership and stable reporting references.

#### tenant_references

Maintain only the minimum tenant information needed for financial operations and receipt generation.

Do not replicate national identity information into the Financial Service unless a specific approved requirement makes it necessary.

The proposed local foreign keys are specified in the field-level dictionary above.

These tables are local projections of Tenancy Service information, not independent authoritative tenant or apartment records.

### Billing tables

#### billing_schedules

Principal fields:

- id
- tenancy_id
- tenancy_term_id
- payment_category
- amount
- frequency
- start_date
- end_date_exclusive
- status

#### payment_obligations

Principal fields:

- id
- schedule_id
- tenancy_id
- tenancy_term_id
- category
- amount_due
- billing_date
- due_date
- period_start
- period_end_exclusive
- source_type
- created_at

Payment categories:

- RENT
  - COMMUNAL_CHARGE
- SECURITY_DEPOSIT

Billing dates, payment deadlines and coverage periods must remain separate.

Deposit obligations do not need artificial rental coverage periods.

Coverage dates are nullable for deposits and required together for rental and communal obligations.

#### obligation_adjustments

Principal fields:

- id
- obligation_id
- adjustment_amount
- adjustment_type
- reason
- approved_by
- created_at

Adjustments shall preserve historical financial records.

Do not directly overwrite confirmed historical amounts.

### Approved billing rules

Initial rent:

`monthly_base_rent × 6`

Subsequent quarterly rent:

`monthly_base_rent × 3`

Security deposit:

`monthly_base_rent × 2`

Monthly communal charge:

`50,000 FCFA`

Initial advance rent and security deposits are payable at signing.

Subsequent quarterly rent is billed on the first day of the relevant payment month and payable by the fifth.

Communal charges:

- Are separate from rent.
- Are normally due on the first day of each month.
- Are charged in full for the initial partial month.
- Are due on the move-in date when the tenancy begins after the first.
- Are charged in full for the final partial month.

Prevent duplicate monthly communal obligations during automatic renewals.

### Standard financial amounts

| Apartment | Monthly rent | Initial rent | Quarterly rent | Deposit |
|---|---:|---:|---:|---:|
| A1 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 |
| A2 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 |
| A3 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 |
| A4 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 |
| B1 | 350,000 | 2,100,000 | 1,050,000 | 700,000 |
| B2 | 750,000 | 4,500,000 | 2,250,000 | 1,500,000 |
| B3 | 750,000 | 4,500,000 | 2,250,000 | 1,500,000 |
| B4 | 400,000 | 2,400,000 | 1,200,000 | 800,000 |

All amounts are in FCFA.

### Mid-month billing example

For a B2 tenant moving in on 15 January 2027:

- Initial rent: 4,500,000 FCFA, payable at signing.
- Security deposit: 1,500,000 FCFA, payable at signing.
- Initial rental coverage: 15 January through 14 July.
- First communal charge: 50,000 FCFA, payable on 15 January.
- Subsequent communal charges: payable on the first of each month.
- Next quarterly rental bill: 1 July.
- Quarterly payment deadline: 5 July.
- Quarterly rental coverage: 15 July through 14 October.
- Following quarterly rental bill: 1 October.
- Following quarterly deadline: 5 October.

If the tenant leaves on 14 January 2028, the final January communal charge is still the full 50,000 FCFA.

This results in thirteen chargeable calendar months across the twelve-month mid-month tenancy, assuming continuous occupancy and full initial and final partial-month charges.

Do not generate a duplicate January charge if the same tenancy renews.

The detailed rules for same-month apartment turnover between different tenants and calendar anniversaries involving the 29th, 30th and 31st shall be explicitly documented as outstanding edge-case decisions if not already approved.

Use half-open date ranges internally where appropriate to avoid overlapping coverage periods.

---

## Payments and allocations

### Payment tables

#### payments

Principal fields:

- id
- payment_reference
- tenancy_id
- amount_received
- payment_date
- recorded_at
- payment_method_id
- external_transaction_reference
- status
- recorded_by
- confirmed_by
- confirmed_at
- source_type
- notes

Distinguish the actual payment date from the application recording date.

#### payment_methods

Principal fields:

- id
- name
- is_active

Initial categories:

- Cash.
- Bank transfer.
- MTN Mobile Money.
- Orange Money.
- Cheque.
- Other.

These are manual recording methods, not payment integrations.

#### payment_allocations

Principal fields:

- id
- payment_id
- obligation_id
- allocated_amount
- allocated_by
- created_at

#### payment_reversals

Principal fields:

- id
- payment_id
- reversal_amount
- reason
- reversed_by
- reversed_at

#### allocation_reversals

Principal fields:

- id
- allocation_id
- reversal_amount
- reason
- reversed_by
- reversed_at

### Payment relationships

Support:

- One payment settling multiple obligations.
- Multiple payments settling one obligation.
- Partial payments.
- Full payments.
- Advance payments.
- Overpayments.
- Unallocated credit.
- Audited corrections and reversals.

The landlord manually chooses allocations.

Do not automatically prioritise rent, communal charges or security deposits.

### Financial calculations

Outstanding obligation:

`original obligation amount + net approved adjustments − net confirmed allocations`

Available payment credit:

`confirmed payment amount − payment reversals − net effective allocations`

The proposed adjustment and reversal sign conventions are specified in the integrity section above.

Distinguish settlement status from timing status.

Settlement status:

- UNPAID
- PARTIALLY_PAID
- FULLY_PAID

Timing status:

- UPCOMING
- DUE
- OVERDUE

An obligation may simultaneously be partially paid and overdue.

Derive balances and timing statuses from authoritative records rather than introducing independently editable totals.

### Transaction integrity

Payment confirmation, allocations, relevant deposit movements and corresponding outbox events must be transactionally consistent.

Use:

- Django transaction.atomic.
- PostgreSQL row-level locking.
- Consistent lock acquisition ordering.
- Database uniqueness constraints.
- Idempotency keys.
- Appropriate transaction isolation.

Enforce:

- Payment amounts must be positive.
- Allocation amounts must be positive.
- Allocations cannot exceed available confirmed funds.
- Allocations cannot exceed the applicable outstanding obligation.
- Payments cannot settle unrelated tenancy obligations.
- Reversals cannot exceed the amount available for reversal.
- Duplicate confirmation requests cannot double-count a payment.
- Financial corrections must preserve historical records.

Do not claim that ordinary PostgreSQL CHECK constraints can independently enforce aggregate limits spanning multiple rows.

Document the required transaction-level enforcement.

---

## Security deposit management

### Tables

#### security_deposits

Principal fields:

- id
- tenancy_id
- obligation_id
- required_amount
- status
- created_at

#### deposit_transactions

Principal fields:

- id
- deposit_id
- source_allocation_id
- transaction_type
- amount
- reason
- transaction_date
- recorded_by
- created_at

Transaction types:

- RECEIPT
- DEDUCTION
- REFUND
- REVERSAL

#### deposit_documents

Principal fields:

- id
- deposit_transaction_id
- document_id

### Deposit rules

Security deposits are refundable liabilities.

The held balance shall derive from effective deposit receipts, deductions, refunds and reversals.

Refunds and deductions must not exceed available funds held.

Deposit receipts shall be associated with confirmed payment allocations where applicable.

Avoid counting a deposit payment and its corresponding deposit transaction as two separate cash receipts.

Refundable deposits must not increase rental income or operating profit.

Approved deductions must be accounted for separately according to their purpose.

Example:

- Deposit received: 1,500,000 FCFA.
- Approved damage deduction: 250,000 FCFA.
- Refund paid: 1,250,000 FCFA.
- Remaining held balance: 0 FCFA.

---

## Expense management

### Tables

| Table | Principal fields |
|---|---|
| expense_categories | id, name, description |
| expenses | id, property_id, apartment_id, category_id, description, amount, expense_date, supplier, allocation_type |
| expense_payments | id, expense_id, amount, payment_date, payment_method_id |
| expense_allocations | id, expense_id, apartment_id, allocated_amount |
| recurring_expense_budgets | id, category_id, amount, frequency, effective_from, effective_until |
| expense_documents | id, expense_id, document_id |

Provide an audited correction or reversal mechanism for confirmed expense transactions.

### Expense allocation

Allocation types:

- SHARED
- DIRECT

Shared expenses are divided equally among all eight apartments, including vacant apartments.

Direct expenses are attributed to the applicable individual apartment.

Example:

A shared expense of 200,000 FCFA produces eight apartment-level allocations of 25,000 FCFA each.

The original expense is counted only once in property-wide financial reports.

Apartment-level allocations are reporting allocations, not additional cash transactions.

The proposed deterministic remainder allocation algorithm is specified in the integrity section above.

Ensure that all allocated amounts sum exactly to the original expense.

Recurring expense budgets must remain separate from actual expenses and actual expense payments.

---

## Electronic receipts

### Tables

| Table | Principal fields |
|---|---|
| receipts | id, payment_id, receipt_number, total_amount, issued_at, document_id, status |
| receipt_line_items | id, receipt_id, obligation_id, category, amount, coverage_period |
| receipt_corrections | id, original_receipt_id, replacement_receipt_id, reason |
| documents | id, storage_key, original_filename, mime_type, file_size, sha256_hash |

### Receipt requirements

Receipts shall preserve snapshots of:

- Tenant name.
- Property and apartment reference.
- Payment amount.
- Actual payment date.
- Payment method.
- Payment allocations.
- Unallocated credit where applicable.
- Relevant outstanding balances.

Receipt line items and any unallocated credit must reconcile to the total amount received.

Issued receipts shall not change automatically when:

- A tenant updates their details.
- A payment is subsequently reallocated.
- A financial adjustment is recorded.
- A contract changes.

Use traceable receipt correction or replacement workflows where necessary.

Prevent duplicate original receipts for the same confirmed payment while allowing explicitly authorised correction documents.

Receipt generation failures must not invalidate confirmed payments.

Email delivery failures must not invalidate receipts.

---

## Financial reporting design

Financial reports shall initially be calculated using authoritative financial records and appropriate database queries.

Do not introduce independently editable tables for:

- Monthly profit.
- Annual profit.
- Total income.
- Total outstanding balance.
- Total expenses.

Views or reporting projections may be proposed where justified, provided their derivation and refresh behaviour are documented.

Distinguish:

- Expected income.
- Confirmed cash receipts.
- Earned rental income.
- Advance rental payments.
- Outstanding obligations.
- Refundable security deposits.
- Incurred expenses.
- Paid expenses.
- Budgeted expenses.
- Operating cash flow.
- Operating surplus.

### Supplied financial projections

| Category | Monthly (FCFA) | Annual (FCFA) |
|---|---:|---:|
| Base rental income | 4,450,000 | 53,400,000 |
| Communal charges | 400,000 | 4,800,000 |
| Potential total revenue | 4,850,000 | 58,200,000 |

Annualised estimated expenses:

- Air conditioning servicing: 400,000 FCFA.
- Generator fuel and maintenance: 800,000 FCFA.
- Gardening, pool maintenance, cleaning and security combined: 1,900,000 FCFA.
- General maintenance: 3,000,000 FCFA every two years, equivalent to 1,500,000 FCFA annually.

Total annualised expenses: 4,600,000 FCFA.

Estimated operating surplus: 53,600,000 FCFA annually.

These figures are projections under full occupancy and collection assumptions, not verified actual financial records or statutory net profit.

Do not seed these projections as actual transactions.

### Reporting accuracy

An advance payment of 4,500,000 FCFA for six months' rent shall:

- Appear as cash received on the actual payment date.
- Be attributed to the appropriate rental coverage periods for earned-income reporting.

Reporting treatment of partial calendar months and exact FCFA rounding remain detailed accounting decisions.

---

## Historical tenant onboarding

The database must support importing existing tenant and financial records.

Support:

- Existing tenants.
- Original tenancy commencement dates.
- Existing signed agreements.
- Historical rental prices.
- Historical communal charge arrangements.
- Historical payment obligations.
- Previously received payments.
- Existing security deposits.
- Outstanding balances.
- Opening financial positions.

The proposed import_batches and opening_balances records capture cutover and reconciliation metadata.

Distinguish historical records from newly generated records.

Historical payments must not automatically trigger new receipts or duplicate reminders.

Opening balances must not duplicate already imported obligations and transactions.

Document two possible onboarding approaches:

1. Detailed historical transaction import.
2. Reconciled opening balances at an explicit cutover date.

Identify how the system prevents these approaches from double-counting the same financial history.

Do not invent actual occupancy or existing tenant financial information.

---


