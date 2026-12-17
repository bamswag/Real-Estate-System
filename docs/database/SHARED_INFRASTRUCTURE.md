# Shared infrastructure

> Draft design: field-level PostgreSQL/Django types, nullability, defaults, constraints, indexes and ERDs require completion and validation. Nothing has been implemented.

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

Propose service-owned Saga or workflow state records where required to track partially completed distributed operations.

Do not introduce a separate orchestration database without approval.

The exact orchestration versus choreography strategy remains subject to detailed workflow design.

---


