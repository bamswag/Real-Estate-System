# Tenancy database

> Draft design: field-level PostgreSQL/Django types, nullability, defaults, constraints, indexes and ERDs require completion and validation. Nothing has been implemented.

## Property and Tenancy database

Database: `dasso_tenancy`

This database is the authoritative source for properties, apartments, rental price history, tenants, tenancy relationships, contracts and signing information.

### Property and apartment tables

#### properties

Fields shall include:

- id
- name
- address
- city
- country
- description
- created_at
- updated_at

Initially, the database shall contain Résidence DASSO.

#### property_facilities

Fields shall include:

- id
- property_id
- name
- description

#### apartments

Fields shall include:

- id
- property_id
- reference
- apartment_type
- floor_description
- bedrooms
- bathrooms
- guest_toilets
- balconies
- terraces
- description
- created_at
- updated_at

The apartment reference shall be unique within its property.

Use the landlord's approved descriptions as the authoritative source of apartment specifications.

Do not invent missing apartment specifications.

#### apartment_equipment

Fields shall include:

- id
- apartment_id
- equipment_type
- quantity
- description

#### apartment_rent_prices

Fields shall include:

- id
- apartment_id
- monthly_rent
- effective_from
- effective_until
- recorded_by
- created_at

Preserve historical official rental prices.

Prevent overlapping effective price periods for the same apartment.

Updating an apartment's current official price must not alter existing signed tenancy terms.

### Initial apartment inventory

| Apartment | Type | Bedrooms | Monthly base rent |
|---|---|---:|---:|
| A1 | Apartment | 2 | 550,000 |
| A2 | Apartment | 2 | 550,000 |
| A3 | Apartment | 2 | 550,000 |
| A4 | Apartment | 2 | 550,000 |
| B1 | One-bedroom studio | 1 | 350,000 |
| B2 | Duplex | 3 | 750,000 |
| B3 | Duplex | 3 | 750,000 |
| B4 | One-bedroom studio | 1 | 400,000 |

All amounts are in FCFA and exclude communal charges.

Document these as initial seed data.

Do not create or execute seed commands during this task.

### Tenant records

Table: `tenants`

Approved tenant information:

| Field | Proposed type |
|---|---|
| id | UUID |
| full_name | VARCHAR |
| nationality | VARCHAR |
| national_id_number | Protected text |
| national_id_issue_date | DATE |
| national_id_issue_place | VARCHAR |
| occupation | VARCHAR |
| phone_number | VARCHAR |
| email | VARCHAR |
| preferred_language | VARCHAR |
| created_at | TIMESTAMPTZ |
| updated_at | TIMESTAMPTZ |
| archived_at | TIMESTAMPTZ |

Preferred language shall support French and English, with French as the default.

National identity numbers and telephone numbers must be represented as text, not integers.

Do not require copies of identity cards.

Do not assume that tenant email addresses must be globally unique, since different tenants may legitimately share contact details.

Define an appropriate encryption and access-control approach for sensitive identity information.

The exact encryption and key-management implementation remains a security design decision.

Tenant archival must not remove:

- Historical tenancies.
- Signed contracts.
- Payment history.
- Security deposit history.
- Outstanding financial obligations.

Current occupancy shall be derived from relevant tenancy records.

### Tenancies and contractual periods

Separate continuous tenancy relationships from annual contractual periods and document versions.

#### tenancies

Principal fields:

- id
- tenant_id
- apartment_id
- start_date
- actual_end_date
- status
- created_at
- updated_at

One tenancy shall have one primary tenant during the MVP.

A tenant may have multiple historical tenancies.

An apartment may have multiple historical tenancies but must not have overlapping occupancy commitments.

#### tenancy_terms

Principal fields:

- id
- tenancy_id
- start_date
- end_date_exclusive
- monthly_base_rent
- monthly_communal_charge
- required_security_deposit
- initial_advance_months
- subsequent_payment_frequency
- contractual_rule_version
- source_contract_id where appropriate

Each tenancy may have multiple contractual periods.

Standard contractual periods last one year.

Renewals shall preserve the original tenancy identifier.

Automatic annual renewal must not automatically generate another initial six-month payment or duplicate security deposit.

Where an agreement renews without a newly signed document, preserve its connection to the original governing contract.

Historical terms may differ from current standard rules.

Document how historical payment schedules and fee arrangements can be represented without applying current rules retroactively.

### Contract records and templates

#### contract_templates

Principal fields:

- id
- template_family
- name
- language
- version
- document_id
- approval_status
- approved_by
- approved_at

#### contracts

Principal fields:

- id
- tenancy_term_id
- contract_reference
- template_id
- status
- approved_by
- approved_at
- created_at
- updated_at

#### contract_versions

Principal fields:

- id
- contract_id
- version
- contractual_snapshot
- generated_document_id
- created_at
- created_by

The contractual snapshot shall preserve:

- Relevant landlord information.
- Tenant information.
- Apartment specifications.
- Contractual dates.
- Rental amounts.
- Communal charges.
- Security deposit amount.
- Payment rules.
- Applicable contractual clauses.
- Template version.

Approved and signed contractual snapshots must not be silently overwritten.

Draft versions may be revised through controlled versioning.

Document any necessary distinction between a contract's originally approved version and subsequently signed version.

#### tenancy_lifecycle_events

Principal fields:

- id
- tenancy_id
- event_type
- effective_date
- actor_id
- reason
- created_at

Support events relating to activation, renewal, termination, cancellation and closure.

#### termination_notices

Include a proposed logical entity or equivalent documented approach for recording externally delivered termination notices, notice dates, effective dates and supporting evidence.

Do not automate legal notices or eviction.

### Tenancy constraints

Document:

- Unique apartment references within each property.
- Unique contract references.
- Unique contract template versions within each family and language.
- Valid tenancy and contractual dates.
- Non-overlapping committed occupancy periods for the same apartment.
- Non-overlapping contractual periods within a tenancy.
- Non-overlapping official rental price periods.
- Appropriate immutability of approved and signed records.

Use PostgreSQL date ranges and exclusion constraints where appropriate.

Document the proposed use of the btree_gist extension for combining apartment identifiers with date range exclusion constraints.

Define which tenancy states participate in occupancy conflict detection.

Do not treat ordinary unapproved drafts as occupied apartments.

Ensure concurrency cannot allow two conflicting tenancy commitments to succeed.

---

## Contract signing and document storage

All tenancy-related documents are owned by the Tenancy Service.

### Document tables

#### documents

Principal fields:

- id
- storage_key
- original_filename
- mime_type
- file_size
- sha256_hash
- document_type
- uploaded_by
- created_at

Document contents shall be stored in private persistent VPS storage.

The database shall contain metadata and storage references rather than public file URLs.

### Signing tables

| Table | Principal fields |
|---|---|
| signing_requests | id, contract_version_id, signing_method, status, provider_reference |
| signing_participants | id, signing_request_id, participant_role, participant_reference, status, signed_at |
| signature_upload_tokens | id, participant_id, token_hash, expires_at, used_at, revoked_at |
| signature_uploads | id, participant_id, document_id, review_status, uploaded_at |
| signature_verifications | id, upload_id, verified_by, decision, comments, reviewed_at |
| signing_events | id, signing_request_id, event_type, provider_event_id, occurred_at |

Signing methods:

- PHYSICAL
- ELECTRONIC

Physical signing is an approved production MVP feature.

Electronic signing through Documenso shall remain disabled for real agreements until production licensing and legal requirements are resolved.

### Physical signing integrity

The database shall support:

- The exact contract version sent to the tenant.
- Secure, expiring tenant upload links.
- Tenant-uploaded scanned or photographed signature pages.
- Rejected uploads and resubmissions.
- Landlord verification records.
- Landlord signature completion.
- Preservation of original generated documents.
- Preservation of uploaded signed pages.
- Archival of the complete executed agreement.

A tenant-uploaded signature page alone shall not automatically mark the contract fully executed.

Store only hashed upload credentials where practical.

Tokens shall be limited to the relevant contract, participant and permitted operation.

Document how resubmission is supported without permitting unlimited or unauthorised token reuse.

---


