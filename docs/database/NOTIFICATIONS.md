# Notifications database

> Draft design: field-level PostgreSQL/Django types, nullability, defaults, constraints, indexes and ERDs require completion and validation. Nothing has been implemented.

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

Document appropriate states for:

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


