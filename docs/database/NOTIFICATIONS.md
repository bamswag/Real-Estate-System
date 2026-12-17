# Notifications database


## Proposed field-level data dictionary

This is an implementation design, not an existing schema. All tables are owned by notifications. Unless shown nullable, columns are NOT NULL; no database default is assumed except those listed below. FK deletion is RESTRICT/PROTECT unless noted. Local history and issued records are retained; lawful retention/deletion policies remain to be established. Text fields are limited as indicated; JSONB is not authoritative for financial amounts. All tables have UUID `id` primary key (Django UUIDField, generated application-side) and `created_at` timestamptz (DateTimeField, application creation time); explicit source IDs below are unique alternate keys, not cross-database foreign keys. Sensitive classification: personal names/contact, email, document metadata and rendered content are confidential; credentials, token hashes and identity numbers are restricted; financial values and audit metadata are confidential. Internal event payloads are data-minimised.

### `notification_templates`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| event_type | varchar(255) / CharField | No | No default |
| language | varchar(2) / CharField | No | Application default 'fr'; fr/en check |
| version | integer / IntegerField | No | No default |
| subject | varchar(255) / CharField | No | No default |
| body | text / TextField | No | No default |
| is_active | boolean / BooleanField | No | Application default true |

### `notifications`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| source_event_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| notification_type | varchar(255) / CharField | No | No default |
| recipient_reference | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| recipient_type | varchar(255) / CharField | No | No default |
| recipient_email | varchar(255) / CharField | No | No default |
| template_id | uuid / ForeignKey | No | Local FK → notification_templates.id; PROTECT |
| rendered_subject | varchar(255) / CharField | No | No default |
| rendered_body | text / TextField | No | No default |
| logical_notification_key | varchar(255) / CharField | No | No default |
| status | varchar(255) / CharField | No | No default |
| scheduled_at | timestamptz / DateTimeField | Yes | No default |
| sent_at | timestamptz / DateTimeField | Yes | No default |

### `notification_attachments`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| notification_id | uuid / ForeignKey | No | Local FK → notifications.id; PROTECT |
| source_service | varchar(255) / CharField | No | No default |
| document_id | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |

### `delivery_attempts`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| notification_id | uuid / ForeignKey | No | Local FK → notifications.id; PROTECT |
| attempt_number | integer / IntegerField | No | No default |
| attempted_at | timestamptz / DateTimeField | No | No default |
| result | varchar(255) / CharField | No | No default |
| provider_message_id | varchar(255) / CharField | Yes | No default |
| error_code | varchar(255) / CharField | Yes | No default |
| sanitised_error_details | text / TextField | Yes | No default |

### `email_delivery_events`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| notification_id | uuid / ForeignKey | No | Local FK → notifications.id; PROTECT |
| provider_message_id | varchar(255) / CharField | Yes | No default |
| provider_event_reference | varchar(255) / CharField | Yes | No default |
| event_type | varchar(255) / CharField | No | No default |
| occurred_at | timestamptz / DateTimeField | No | No default |
| received_at | timestamptz / DateTimeField | No | No default |

### `notification_preferences`

| Field | PostgreSQL / Django | Nullable | Default / relationship |
|---|---|---|---|
| id | uuid / UUIDField | No | PK; application-generated UUID |
| created_at | timestamptz / DateTimeField | No | Application creation time |
| recipient_reference | uuid / UUIDField | No | UUID reference; owner and validation in cross-service matrix |
| recipient_type | varchar(255) / CharField | No | No default |
| preferred_language | varchar(2) / CharField | No | Application default 'fr'; fr/en check |
| applicable_preferences | jsonb / JSONField | No | No default |

### Integrity, indexes and lifecycle

Every local FK represents many child rows to one parent; a nullable FK makes the parent association optional. Index foreign keys and choose composite indexes described in the constraints below; avoid duplicating unique-index coverage. No cross-service UUID is a physical foreign key. Application services enforce permissions and history retention; do not cascade-delete financial, contract or audit history.

- Unique (event_type, language, version), logical_notification_key, (notification_id, attempt_number), and provider event reference when supplied and scoped to provider. Index (status, scheduled_at), provider_message_id and attempt history. PENDING, SCHEDULED, PROCESSING, SENT, DELIVERED, FAILED, RETRY_PENDING, BOUNCED and CANCELLED distinguish provider acceptance from delivery.
- Tenant identity and language originate in Tenancy; landlord identity/language in Identity. Preferences are projections/notification settings, not independent authorities. Attachments reference owner service document UUIDs and are retrieved over authorised APIs. Revalidate settlement through Finance before a reminder where appropriate. Ambiguous send outcome must be recorded and reconciled with provider identifiers before retry; exactly-once external email cannot be guaranteed.

Acceptance scenarios: [database tests 30–34](../DATABASE.md#database-acceptance-tests) and SRS UAT-021–024 cover deduplication, delivery failure and stopping reminders. The [notification ERD](ERD.md#notifications-database) shows local delivery relationships.
> Design specification: implementation choices are proposed unless explicitly identified as approved. No schema has been deployed. Refer to the [ERD reference](ERD.md) and [database overview](../DATABASE.md).

## Notification database

Database: `dasso_notifications`

The Notification Service owns outbound communications, delivery records and notification processing history.

### Tables

#### notification_templates

Principal fields:

- id
- event_type
- language
- version
- subject
- body
- is_active

#### notifications

Principal fields:

- id
- source_event_id
- notification_type
- recipient_reference
- recipient_type
- recipient_email
- template_id
- rendered_subject
- rendered_body
- logical_notification_key
- status
- scheduled_at
- sent_at
- created_at

#### notification_attachments

Principal fields:

- id
- notification_id
- source_service
- document_id

#### delivery_attempts

Principal fields:

- id
- notification_id
- attempt_number
- attempted_at
- result
- provider_message_id
- error_code
- sanitised_error_details

#### email_delivery_events

Principal fields:

- id
- notification_id
- provider_message_id
- provider_event_reference where available
- event_type
- occurred_at
- received_at

#### notification_preferences

Principal fields:

- id
- recipient_reference
- recipient_type
- preferred_language
- applicable_preferences

Distinguish authoritative user language preferences from locally projected or notification-specific settings.

### Notification lifecycle

The proposed lifecycle distinguishes:

- Pending.
- Scheduled.
- Processing.
- Sent.
- Delivered.
- Failed.
- Retry pending.
- Bounced.
- Cancelled.

Distinguish successful submission to Brevo from confirmed delivery to the recipient.

Allow for multiple delivery attempts and provider events.

Prevent duplicate logical notification creation.

### Notification business rules

- The Financial Service owns outstanding balances and overdue detection.
- The Notification Service must not independently calculate authoritative financial obligations.
- Settlement status should be revalidated when appropriate before sending reminders.
- Settled obligations must not generate unnecessary subsequent reminders.
- French and English templates must be supported.
- Receipt and contract attachments must be retrieved through authorised owner-service APIs.
- Do not unnecessarily replicate private contract files into the Notification Service.

Exactly-once external email delivery must not be promised solely on the basis of database deduplication.

Document how ambiguous provider responses and retries will be handled.

---


