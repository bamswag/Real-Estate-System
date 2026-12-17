# Database ERD reference

Proposed relationships; not deployed. Physical foreign keys are shown only within the owning database. Dictionaries are authoritative: [Identity](IDENTITY.md), [Tenancy](TENANCY.md), [Finance](FINANCE.md), [Notifications](NOTIFICATIONS.md), [shared infrastructure](SHARED_INFRASTRUCTURE.md). Framework entities are logical and actual Django/Allauth table shapes are version-dependent.

## Identity database

```mermaid
erDiagram
  users ||--o{ user_roles : has
  roles ||--o{ user_roles : grants
  roles ||--o{ role_permissions : has
  permissions ||--o{ role_permissions : grants
  users ||--o{ email_addresses : owns
  users ||--o{ authenticators : owns
  users o|--o{ security_audit_logs : actor
  users {
    uuid id PK
  }
  user_roles {
    uuid user_id FK
    bigint role_id FK
  }
  role_permissions {
    bigint role_id FK
    bigint permission_id FK
  }
  email_addresses {
    uuid user_id FK
  }
  authenticators {
    uuid user_id FK
  }
  security_audit_logs {
    uuid id PK
    uuid actor_id FK
  }
  sessions {
    string session_key PK
  }
```

Sessions associate logically with users through framework session data; no physical session-to-user foreign key is implied.

## Tenancy database

```mermaid
erDiagram
  properties {
    uuid id PK
  }
  property_facilities {
    uuid id PK
    uuid property_id FK
  }
  apartments {
    uuid id PK
    uuid property_id FK
  }
  apartment_equipment {
    uuid id PK
    uuid apartment_id FK
  }
  apartment_rent_prices {
    uuid id PK
    uuid apartment_id FK
  }
  tenants {
    uuid id PK
  }
  tenancies {
    uuid id PK
    uuid tenant_id FK
    uuid apartment_id FK
  }
  tenancy_terms {
    uuid id PK
    uuid tenancy_id FK
    uuid source_contract_id FK
    uuid governing_contract_version_id FK
  }
  contract_templates {
    uuid id PK
    uuid document_id FK
  }
  contracts {
    uuid id PK
    uuid tenancy_term_id FK
    uuid template_id FK
  }
  contract_versions {
    uuid id PK
    uuid contract_id FK
    uuid generated_document_id FK
  }
  tenancy_lifecycle_events {
    uuid id PK
    uuid tenancy_id FK
  }
  termination_notices {
    uuid id PK
    uuid tenancy_id FK
    uuid document_id FK
  }
  documents {
    uuid id PK
  }
  signing_requests {
    uuid id PK
    uuid contract_version_id FK
  }
  signing_participants {
    uuid id PK
    uuid signing_request_id FK
  }
  signature_upload_tokens {
    uuid id PK
    uuid participant_id FK
  }
  signature_uploads {
    uuid id PK
    uuid participant_id FK
    uuid document_id FK
  }
  signature_verifications {
    uuid id PK
    uuid upload_id FK
  }
  signing_events {
    uuid id PK
    uuid signing_request_id FK
  }
  properties ||--o{ property_facilities : "property_id"
  properties ||--o{ apartments : "property_id"
  apartments ||--o{ apartment_equipment : "apartment_id"
  apartments ||--o{ apartment_rent_prices : "apartment_id"
  tenants ||--o{ tenancies : "tenant_id"
  apartments ||--o{ tenancies : "apartment_id"
  tenancies ||--o{ tenancy_terms : "tenancy_id"
  contracts o|--o{ tenancy_terms : "source_contract_id"
  contract_versions o|--o{ tenancy_terms : "governing_contract_version_id"
  documents ||--o{ contract_templates : "document_id"
  tenancy_terms ||--o{ contracts : "tenancy_term_id"
  contract_templates o|--o{ contracts : "template_id"
  contracts ||--o{ contract_versions : "contract_id"
  documents ||--o{ contract_versions : "generated_document_id"
  tenancies ||--o{ tenancy_lifecycle_events : "tenancy_id"
  tenancies ||--o{ termination_notices : "tenancy_id"
  documents o|--o{ termination_notices : "document_id"
  contract_versions ||--o{ signing_requests : "contract_version_id"
  signing_requests ||--o{ signing_participants : "signing_request_id"
  signing_participants ||--o{ signature_upload_tokens : "participant_id"
  signing_participants ||--o{ signature_uploads : "participant_id"
  documents ||--o{ signature_uploads : "document_id"
  signature_uploads ||--o{ signature_verifications : "upload_id"
  signing_requests ||--o{ signing_events : "signing_request_id"
```

## Finance database

```mermaid
erDiagram
  property_references {
    uuid id PK
  }
  apartment_references {
    uuid id PK
    uuid property_id FK
  }
  tenant_references {
    uuid id PK
  }
  tenancy_references {
    uuid id PK
    uuid tenant_id FK
    uuid apartment_id FK
    uuid property_id FK
  }
  tenancy_term_references {
    uuid id PK
    uuid tenancy_id FK
  }
  billing_schedules {
    uuid id PK
    uuid tenancy_id FK
    uuid tenancy_term_id FK
  }
  payment_obligations {
    uuid id PK
    uuid schedule_id FK
    uuid tenancy_id FK
    uuid tenancy_term_id FK
  }
  obligation_adjustments {
    uuid id PK
    uuid obligation_id FK
  }
  payment_methods {
    uuid id PK
  }
  payments {
    uuid id PK
    uuid tenancy_id FK
    uuid payment_method_id FK
  }
  payment_allocations {
    uuid id PK
    uuid payment_id FK
    uuid obligation_id FK
  }
  payment_reversals {
    uuid id PK
    uuid payment_id FK
  }
  allocation_reversals {
    uuid id PK
    uuid allocation_id FK
  }
  security_deposits {
    uuid id PK
    uuid tenancy_id FK
    uuid obligation_id FK
  }
  deposit_transactions {
    uuid id PK
    uuid deposit_id FK
    uuid source_allocation_id FK
    uuid reverses_id FK
  }
  deposit_documents {
    uuid id PK
    uuid deposit_transaction_id FK
    uuid document_id FK
  }
  expense_categories {
    uuid id PK
  }
  expenses {
    uuid id PK
    uuid property_id FK
    uuid apartment_id FK
    uuid category_id FK
  }
  expense_payments {
    uuid id PK
    uuid expense_id FK
    uuid payment_method_id FK
  }
  expense_allocations {
    uuid id PK
    uuid expense_id FK
    uuid apartment_id FK
  }
  recurring_expense_budgets {
    uuid id PK
    uuid category_id FK
  }
  expense_documents {
    uuid id PK
    uuid expense_id FK
    uuid document_id FK
  }
  expense_adjustments {
    uuid id PK
    uuid expense_id FK
  }
  documents {
    uuid id PK
  }
  receipts {
    uuid id PK
    uuid payment_id FK
    uuid document_id FK
  }
  receipt_line_items {
    uuid id PK
    uuid receipt_id FK
    uuid obligation_id FK
  }
  receipt_corrections {
    uuid id PK
    uuid original_receipt_id FK
    uuid replacement_receipt_id FK
  }
  import_batches {
    uuid id PK
  }
  opening_balances {
    uuid id PK
    uuid batch_id FK
    uuid tenancy_id FK
  }
  property_references ||--o{ apartment_references : "property_id"
  tenant_references ||--o{ tenancy_references : "tenant_id"
  apartment_references ||--o{ tenancy_references : "apartment_id"
  property_references ||--o{ tenancy_references : "property_id"
  tenancy_references ||--o{ tenancy_term_references : "tenancy_id"
  tenancy_references ||--o{ billing_schedules : "tenancy_id"
  tenancy_term_references o|--o{ billing_schedules : "tenancy_term_id"
  billing_schedules o|--o{ payment_obligations : "schedule_id"
  tenancy_references ||--o{ payment_obligations : "tenancy_id"
  tenancy_term_references o|--o{ payment_obligations : "tenancy_term_id"
  payment_obligations ||--o{ obligation_adjustments : "obligation_id"
  tenancy_references ||--o{ payments : "tenancy_id"
  payment_methods ||--o{ payments : "payment_method_id"
  payments ||--o{ payment_allocations : "payment_id"
  payment_obligations ||--o{ payment_allocations : "obligation_id"
  payments ||--o{ payment_reversals : "payment_id"
  payment_allocations ||--o{ allocation_reversals : "allocation_id"
  tenancy_references ||--o{ security_deposits : "tenancy_id"
  payment_obligations ||--o{ security_deposits : "obligation_id"
  security_deposits ||--o{ deposit_transactions : "deposit_id"
  payment_allocations o|--o{ deposit_transactions : "source_allocation_id"
  deposit_transactions o|--o{ deposit_transactions : "reverses_id"
  deposit_transactions ||--o{ deposit_documents : "deposit_transaction_id"
  documents ||--o{ deposit_documents : "document_id"
  property_references ||--o{ expenses : "property_id"
  apartment_references o|--o{ expenses : "apartment_id"
  expense_categories ||--o{ expenses : "category_id"
  expenses ||--o{ expense_payments : "expense_id"
  payment_methods ||--o{ expense_payments : "payment_method_id"
  expenses ||--o{ expense_allocations : "expense_id"
  apartment_references ||--o{ expense_allocations : "apartment_id"
  expense_categories ||--o{ recurring_expense_budgets : "category_id"
  expenses ||--o{ expense_documents : "expense_id"
  documents ||--o{ expense_documents : "document_id"
  expenses ||--o{ expense_adjustments : "expense_id"
  payments ||--o{ receipts : "payment_id"
  documents ||--o{ receipts : "document_id"
  receipts ||--o{ receipt_line_items : "receipt_id"
  payment_obligations o|--o{ receipt_line_items : "obligation_id"
  receipts ||--o{ receipt_corrections : "original_receipt_id"
  receipts o|--o{ receipt_corrections : "replacement_receipt_id"
  import_batches ||--o{ opening_balances : "batch_id"
  tenancy_references ||--o{ opening_balances : "tenancy_id"
```

## Notifications database

```mermaid
erDiagram
  notification_templates {
    uuid id PK
  }
  notifications {
    uuid id PK
    uuid template_id FK
  }
  notification_attachments {
    uuid id PK
    uuid notification_id FK
  }
  delivery_attempts {
    uuid id PK
    uuid notification_id FK
  }
  email_delivery_events {
    uuid id PK
    uuid notification_id FK
  }
  notification_preferences {
    uuid id PK
  }
  notification_templates ||--o{ notifications : "template_id"
  notifications ||--o{ notification_attachments : "notification_id"
  notifications ||--o{ delivery_attempts : "notification_id"
  notifications ||--o{ email_delivery_events : "notification_id"
```

## Shared infrastructure

```mermaid
erDiagram
  outbox_events {
    uuid id PK
  }
  outbox_deliveries {
    uuid id PK
    uuid event_id FK
  }
  inbox_events {
    uuid id PK
  }
  idempotency_keys {
    uuid id PK
  }
  background_jobs {
    uuid id PK
  }
  audit_logs {
    uuid id PK
  }
  workflow_states {
    uuid id PK
  }
  outbox_events ||--o{ outbox_deliveries : "event_id"
```

## Cross-service logical references

These dashed links represent UUIDs and events or API validation, **not physical foreign keys**.

```mermaid
flowchart LR
  I[Identity users] -. actor UUID .-> T[Tenancy records]
  I -. actor UUID .-> F[Finance records]
  T -. property apartment tenant tenancy term UUIDs .-> F
  T -. tenant language and document UUID .-> N[Notifications]
  F -. payment event and receipt UUID .-> N
```

Detailed reference ownership and freshness appear in [cross-service references](CROSS_SERVICE_REFERENCES.md).

