# Finance database

> Draft design: field-level PostgreSQL/Django types, nullability, defaults, constraints, indexes and ERDs require completion and validation. Nothing has been implemented.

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

Define local foreign keys between local reference records and financial records where appropriate.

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

Define appropriate nullability for category-specific fields.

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

Define exact adjustment and reversal sign conventions.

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

Where a shared expense cannot be divided exactly into whole FCFA amounts, propose a deterministic remainder allocation algorithm.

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

Define the reporting treatment of partial calendar months and exact FCFA rounding as detailed accounting design decisions where not already approved.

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

Propose appropriate import batch and reconciliation metadata.

Distinguish historical records from newly generated records.

Historical payments must not automatically trigger new receipts or duplicate reminders.

Opening balances must not duplicate already imported obligations and transactions.

Document two possible onboarding approaches:

1. Detailed historical transaction import.
2. Reconciled opening balances at an explicit cutover date.

Identify how the system prevents these approaches from double-counting the same financial history.

Do not invent actual occupancy or existing tenant financial information.

---


