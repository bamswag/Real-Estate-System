# Shared infrastructure


## Proposed field-level data dictionary

This is an implementation design, not an existing schema. All tables are owned by the service whose database contains the table. Unless shown nullable, columns are NOT NULL; no database default is assumed except those listed below. FK deletion is RESTRICT/PROTECT unless noted. Local history and issued records are retained; lawful retention/deletion policies remain to be established. Text fields are limited as indicated; JSONB is not authoritative for financial amounts. All tables have UUID `id` primary key (Django UUIDField, generated application-side) and `created_at` timestamptz (DateTimeField, application creation time); explicit source IDs below are unique alternate keys, not cross-database foreign keys. Sensitive classification: personal names/contact, email, document metadata and rendered content are confidential; credentials, token hashes and identity numbers are restricted; financial values and audit metadata are confidential. Internal event payloads are data-minimised.

### `outbox_events`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| event_type | varchar(255) / CharField | No | No default |
| schema_version | integer / IntegerField | No | No default |
| aggregate_type | varchar(255) / CharField | No | No default |
| aggregate_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| aggregate_version | bigint / BigIntegerField | Yes | No default |
| payload | jsonb / JSONField | No | No default |
| correlation_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| causation_id | uuid / UUIDField | Yes | UUID reference; owner and validation in cross-service matrix |
| occurred_at | timestamptz / DateTimeField | No | No default |

### `outbox_deliveries`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| event_id | uuid / ForeignKey | No | Local FK → outbox_events.id; PROTECT |
| consumer_service | varchar(255) / CharField | No | No default |
| status | varchar(255) / CharField | No | No default |
| attempt_count | integer / IntegerField | No | No default |
| next_retry_at | timestamptz / DateTimeField | Yes | No default |
| processing_lease_until | timestamptz / DateTimeField | Yes | No default |
| delivered_at | timestamptz / DateTimeField | Yes | No default |
| last_error | text / TextField | Yes | No default |

### `inbox_events`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| source_service | varchar(255) / CharField | No | No default |
| event_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| event_type | varchar(255) / CharField | No | No default |
| schema_version | integer / IntegerField | No | No default |
| processing_status | varchar(255) / CharField | No | No default |
| received_at | timestamptz / DateTimeField | No | No default |
| processed_at | timestamptz / DateTimeField | Yes | No default |

### `idempotency_keys`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| idempotency_key | varchar(255) / CharField | No | No default |
| operation_scope | varchar(255) / CharField | No | No default |
| requester_reference | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| request_fingerprint | varchar(255) / CharField | No | No default |
| processing_status | varchar(255) / CharField | No | No default |
| result_reference | uuid / UUIDField | Yes | UUID reference; owner and validation in cross-service matrix |
| expires_at | timestamptz / DateTimeField | Yes | No default |

### `background_jobs`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| job_type | varchar(255) / CharField | No | No default |
| logical_job_key | varchar(255) / CharField | No | No default |
| payload | jsonb / JSONField | No | No default |
| status | varchar(255) / CharField | No | No default |
| attempt_count | integer / IntegerField | No | No default |
| next_attempt_at | timestamptz / DateTimeField | Yes | No default |
| processing_lease_until | timestamptz / DateTimeField | Yes | No default |
| completed_at | timestamptz / DateTimeField | Yes | No default |
| last_error | text / TextField | Yes | No default |

### `audit_logs`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| actor_type | varchar(255) / CharField | No | No default |
| actor_reference | uuid / UUIDField | Yes | UUID reference; owner and validation in cross-service matrix |
| action | varchar(255) / CharField | No | No default |
| entity_type | varchar(255) / CharField | No | No default |
| entity_reference | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| correlation_id | uuid / UUIDField | Yes | UUID reference; owner and validation in cross-service matrix |
| relevant_change_metadata | jsonb / JSONField | No | No default |
| occurred_at | timestamptz / DateTimeField | No | No default |

### `workflow_states`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| workflow_type | varchar(255) / CharField | No | No default |
| aggregate_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| state | varchar(255) / CharField | No | No default |
| version | bigint / BigIntegerField | No | No default |
| correlation_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| payload | jsonb / JSONField | No | No default |

### Integrity, indexes and lifecycle

Every local FK represents many child rows to one parent in that same service database; a nullable FK makes the parent association optional. Index foreign keys and choose composite indexes described in the constraints below; avoid duplicating unique-index coverage. No cross-service UUID is a physical foreign key. Application services enforce permissions and history retention; do not cascade-delete financial, contract or audit history.

- Unique (event_id, consumer_service) for deliveries, (source_service, event_id) for inbox, (requester_reference, operation_scope, idempotency_key) for requests and active logical_job_key in its scope. Conflicting fingerprints for the same key are rejected. Index pending deliveries/jobs by status and retry time and expired leases; partial indexes exclude terminal states.
- Commit business write with outbox, and inbox deduplication with consumer business write, in each local transaction. Acknowledge only durable acceptance/completion, track each consumer separately and handle at-least-once delivery. Lease, use row locks / SKIP LOCKED and recover expired work; delayed events compare aggregate/source versions and reconcile gaps rather than overwrite newer projections. Preserve logs without secrets.

Acceptance: [database tests 30–34, 37 and 40](../DATABASE.md#database-acceptance-tests). Each service owns its own instances of these proposed tables; the [shared ERD](ERD.md#shared-infrastructure) does not imply a central infrastructure database.
> Design specification: implementation choices are proposed unless explicitly identified as approved. No schema has been deployed. Refer to the [ERD reference](ERD.md) and [database overview](../DATABASE.md).

## Shared infrastructure tables

Each service shall maintain appropriate local infrastructure records where required.

### Transactional outbox

Table: `outbox_events`

Principal fields:

- id
- event_type
- schema_version
- aggregate_type
- aggregate_id
- aggregate_version
- payload
- correlation_id
- causation_id
- occurred_at
- created_at

The business operation and its associated outbox record must be committed in the same local database transaction.

### Outbox delivery tracking

Table: `outbox_deliveries`

Principal fields:

- id
- event_id
- consumer_service
- status
- attempt_count
- next_retry_at
- processing_lease_until
- delivered_at
- last_error

Track delivery independently for each consuming service.

Enforce uniqueness for each event and consumer combination.

### Inbox deduplication

Table: `inbox_events`

Principal fields:

- id
- source_service
- event_id
- event_type
- schema_version
- processing_status
- received_at
- processed_at

Prevent duplicate application of the same event.

Consumer-side deduplication and related local business changes must be transactionally consistent.

### Idempotency keys

Table: `idempotency_keys`

Principal fields:

- id
- idempotency_key
- operation_scope
- requester_reference
- request_fingerprint
- processing_status
- result_reference
- created_at
- expires_at

Reuse of an idempotency key with conflicting request contents must be rejected.

### Background jobs

Table: `background_jobs`

Principal fields:

- id
- job_type
- logical_job_key
- payload
- status
- attempt_count
- next_attempt_at
- processing_lease_until
- completed_at
- last_error
- created_at

Support:

- Cron-triggered Django management commands.
- Concurrent worker safety.
- Job locking.
- Retry processing.
- Expired processing lease recovery.
- Failed job visibility.
- Controlled manual replay.

### Audit records

Table: `audit_logs`

Principal fields:

- id
- actor_type
- actor_reference
- action
- entity_type
- entity_reference
- correlation_id
- relevant_change_metadata
- occurred_at

Audit records shall preserve significant administrative and financial actions.

Avoid recording passwords, MFA secrets, upload credentials or unnecessary national identity information in audit payloads.

Actor identifiers referencing the Identity Service shall be UUID references rather than cross-database foreign keys.

### Distributed workflow state

The proposed service-owned workflow_states records track partially completed distributed operations.

Do not introduce a separate orchestration database without approval.

The exact orchestration versus choreography strategy remains subject to detailed workflow design.

---


