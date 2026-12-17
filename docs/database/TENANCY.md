# Tenancy database


## Proposed field-level data dictionary

This is an implementation design, not an existing schema. All tables are owned by tenancy. Unless shown nullable, columns are NOT NULL; no database default is assumed except those listed below. FK deletion is RESTRICT/PROTECT unless noted. Local history and issued records are retained; lawful retention/deletion policies remain to be established. Text fields are limited as indicated; JSONB is not authoritative for financial amounts. All tables have UUID `id` primary key (Django UUIDField, generated application-side) and `created_at` timestamptz (DateTimeField, application creation time); explicit source IDs below are unique alternate keys, not cross-database foreign keys. Sensitive classification: personal names/contact, email, document metadata and rendered content are confidential; credentials, token hashes and identity numbers are restricted; financial values and audit metadata are confidential. Internal event payloads are data-minimised.

### `properties`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| name | varchar(255) / CharField | No | No default |
| address | varchar(255) / CharField | No | No default |
| city | varchar(255) / CharField | No | No default |
| country | varchar(255) / CharField | No | No default |
| description | text / TextField | Yes | No default |

### `property_facilities`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| property_id | uuid / ForeignKey | No | Local FK → properties.id; PROTECT |
| name | varchar(255) / CharField | No | No default |
| description | text / TextField | Yes | No default |

### `apartments`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| property_id | uuid / ForeignKey | No | Local FK → properties.id; PROTECT |
| reference | varchar(255) / CharField | No | No default |
| apartment_type | varchar(255) / CharField | No | No default |
| floor_description | varchar(255) / CharField | Yes | No default |
| bedrooms | integer / IntegerField | Yes | No default |
| bathrooms | integer / IntegerField | Yes | No default |
| guest_toilets | integer / IntegerField | Yes | No default |
| balconies | integer / IntegerField | Yes | No default |
| terraces | integer / IntegerField | Yes | No default |
| description | text / TextField | Yes | No default |

### `apartment_equipment`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| apartment_id | uuid / ForeignKey | No | Local FK → apartments.id; PROTECT |
| equipment_type | varchar(255) / CharField | No | No default |
| quantity | integer / IntegerField | Yes | No default |
| description | text / TextField | Yes | No default |

### `apartment_rent_prices`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| apartment_id | uuid / ForeignKey | No | Local FK → apartments.id; PROTECT |
| monthly_rent | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| effective_from | date / DateField | No | No default |
| effective_until | date / DateField | Yes | No default |
| recorded_by | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |

### `tenants`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| full_name | varchar(255) / CharField | No | No default |
| nationality | varchar(255) / CharField | No | No default |
| national_id_number | text / TextField | No | No default |
| national_id_issue_date | date / DateField | No | No default |
| national_id_issue_place | varchar(255) / CharField | No | No default |
| occupation | varchar(255) / CharField | No | No default |
| phone_number | varchar(255) / CharField | No | No default |
| email | varchar(255) / CharField | No | No default |
| preferred_language | varchar(2) / CharField | No | Application default 'fr'; fr/en check |
| archived_at | timestamptz / DateTimeField | Yes | No default |

### `tenancies`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| tenant_id | uuid / ForeignKey | No | Local FK → tenants.id; PROTECT |
| apartment_id | uuid / ForeignKey | No | Local FK → apartments.id; PROTECT |
| start_date | date / DateField | No | No default |
| actual_end_date | date / DateField | Yes | No default |
| status | varchar(255) / CharField | No | No default |
| occupancy_period | daterange / DateRangeField | Yes | Proposed persisted half-open commitment interval; null only before commitment |

### `tenancy_terms`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| tenancy_id | uuid / ForeignKey | No | Local FK → tenancies.id; PROTECT |
| start_date | date / DateField | No | No default |
| end_date_exclusive | date / DateField | No | No default |
| monthly_base_rent | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| monthly_communal_charge | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| required_security_deposit | bigint / BigIntegerField | No | No default; nonnegative; strict positivity as applicable |
| initial_advance_months | integer / IntegerField | No | No default |
| subsequent_payment_frequency | varchar(255) / CharField | No | No default |
| contractual_rule_version | varchar(255) / CharField | No | No default |
| source_contract_id | uuid / ForeignKey | Yes | Local FK → contracts.id; PROTECT |
| governing_contract_version_id | uuid / ForeignKey | Yes | Local FK → contract_versions.id; PROTECT; required for a committed term once its governing version is known |

### `contract_templates`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| template_family | varchar(255) / CharField | No | No default |
| name | varchar(255) / CharField | No | No default |
| language | varchar(2) / CharField | No | Application default 'fr'; fr/en check |
| version | integer / IntegerField | No | No default |
| document_id | uuid / ForeignKey | No | Local FK → documents.id; PROTECT |
| approval_status | varchar(255) / CharField | No | No default |
| approved_by | uuid / UUIDField | Yes | UUID reference; owner and validation in cross-service matrix |
| approved_at | timestamptz / DateTimeField | Yes | No default |

### `contracts`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| tenancy_term_id | uuid / ForeignKey | No | Local FK → tenancy_terms.id; PROTECT |
| contract_reference | varchar(255) / CharField | No | No default |
| template_id | uuid / ForeignKey | Yes | Local FK → contract_templates.id; PROTECT |
| status | varchar(255) / CharField | No | No default |
| approved_by | uuid / UUIDField | Yes | UUID reference; owner and validation in cross-service matrix |
| approved_at | timestamptz / DateTimeField | Yes | No default |

### `contract_versions`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| contract_id | uuid / ForeignKey | No | Local FK → contracts.id; PROTECT |
| version | integer / IntegerField | No | No default |
| contractual_snapshot | jsonb / JSONField | No | No default |
| generated_document_id | uuid / ForeignKey | No | Local FK → documents.id; PROTECT |
| created_by | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |

### `tenancy_lifecycle_events`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| tenancy_id | uuid / ForeignKey | No | Local FK → tenancies.id; PROTECT |
| event_type | varchar(255) / CharField | No | No default |
| effective_date | date / DateField | No | No default |
| actor_id | uuid / UUIDField | Yes | UUID reference; owner and validation in cross-service matrix |
| reason | text / TextField | Yes | No default |

### `termination_notices`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| tenancy_id | uuid / ForeignKey | No | Local FK → tenancies.id; PROTECT |
| notice_date | date / DateField | No | No default |
| effective_date | date / DateField | No | No default |
| delivered_by | varchar(255) / CharField | No | No default |
| document_id | uuid / ForeignKey | Yes | Local FK → documents.id; PROTECT |
| notes | text / TextField | Yes | No default |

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
| document_type | varchar(255) / CharField | No | No default |
| uploaded_by | uuid / UUIDField | Yes | UUID reference; owner and validation in cross-service matrix |

### `signing_requests`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| contract_version_id | uuid / ForeignKey | No | Local FK → contract_versions.id; PROTECT |
| signing_method | varchar(255) / CharField | No | No default |
| status | varchar(255) / CharField | No | No default |
| provider_reference | varchar(255) / CharField | Yes | No default |

### `signing_participants`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| signing_request_id | uuid / ForeignKey | No | Local FK → signing_requests.id; PROTECT |
| participant_role | varchar(255) / CharField | No | No default |
| participant_reference | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| status | varchar(255) / CharField | No | No default |
| signed_at | timestamptz / DateTimeField | Yes | No default |

### `signature_upload_tokens`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| participant_id | uuid / ForeignKey | No | Local FK → signing_participants.id; PROTECT |
| token_hash | varchar(255) / CharField | No | No default |
| expires_at | timestamptz / DateTimeField | No | No default |
| used_at | timestamptz / DateTimeField | Yes | No default |
| revoked_at | timestamptz / DateTimeField | Yes | No default |

### `signature_uploads`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| participant_id | uuid / ForeignKey | No | Local FK → signing_participants.id; PROTECT |
| document_id | uuid / ForeignKey | No | Local FK → documents.id; PROTECT |
| review_status | varchar(255) / CharField | No | No default |
| uploaded_at | timestamptz / DateTimeField | No | No default |

### `signature_verifications`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| upload_id | uuid / ForeignKey | No | Local FK → signature_uploads.id; PROTECT |
| verified_by | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| decision | varchar(255) / CharField | No | No default |
| comments | text / TextField | Yes | No default |
| reviewed_at | timestamptz / DateTimeField | No | No default |

### `signing_events`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| signing_request_id | uuid / ForeignKey | No | Local FK → signing_requests.id; PROTECT |
| event_type | varchar(255) / CharField | No | No default |
| provider_event_id | varchar(255) / CharField | Yes | No default |
| occurred_at | timestamptz / DateTimeField | No | No default |

### Integrity, indexes and lifecycle

Every local FK represents many child rows to one parent; a nullable FK makes the parent association optional. Index foreign keys and choose composite indexes described in the constraints below; avoid duplicating unique-index coverage. No cross-service UUID is a physical foreign key. Application services enforce permissions and history retention; do not cascade-delete financial, contract or audit history.

- Unique (property_id, reference), (template_family, language, version), contract_reference, (contract_id, version), storage_key and token_hash; provider event IDs unique when present per provider/request. Checks: nonnegative counts/amounts and size; end > start for half-open term and price ranges; expiry > creation.
- Proposed PostgreSQL `btree_gist` exclusions for price ranges per apartment and contractual ranges per tenancy. For occupancy use `occupancy_period` [start, end), with an unbounded end for ongoing occupancy, enforced for approved/reserved, active and ended commitments while excluding drafts/cancelled commitments. A check requires a nonempty lower-inclusive, upper-exclusive range for committed states; exact state mapping and end-date derivation remain pending. Keep an ended commitment's actual end exclusive and reconcile date semantics before implementation. Concurrent transactions must be tested. Commitments made before actual end must not retroactively erase history.
- Index tenancy (apartment_id, status, start_date), tenant and name search, contract and signing status, and date ranges. Preserve snapshots and document hashes. Hash single-use tokens; permit resubmission with a freshly issued expiring token after rejection, revoking or consuming prior tokens; review verifies page and landlord signature independently.
- Terms retain their governing contract version even on renewal without a new signed contract. The optional link accommodates drafts and historical imports; commitment requires a verified governing version or an explicitly recorded historical exception. Historical payment arrangements are represented by the versioned structured schedules in Finance, not replaced by current rules.

Acceptance scenarios: [database tests 1–7, 12, 27–29, 35–36](../DATABASE.md#database-acceptance-tests), particularly concurrent occupancy rejection, version preservation and token resubmission. The [tenancy ERD](ERD.md#tenancy-database) shows local FKs; the governing contract and term links form a nullable cycle resolved in staged writes.
> Design specification: implementation choices are proposed unless explicitly identified as approved. No schema has been deployed. Refer to the [ERD reference](ERD.md) and [database overview](../DATABASE.md).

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

Restrict access to identity information and encrypt sensitive fields; the encryption and key-management implementation remains a security design decision.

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

The proposed occupancy-state predicate and its remaining open mapping are described in the integrity section above.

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


