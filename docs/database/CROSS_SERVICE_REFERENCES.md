# Cross-service references

> Design specification: implementation choices are proposed unless explicitly identified as approved. No schema has been deployed. Refer to the [ERD reference](ERD.md) and [database overview](../DATABASE.md).

## Cross-service data ownership

Create a comprehensive data ownership matrix.

| Data | Authoritative service |
|---|---|
| Landlord accounts | Identity |
| Authentication sessions | Identity |
| Roles and permissions | Identity |
| Tenant profiles | Tenancy |
| Properties | Tenancy |
| Apartments | Tenancy |
| Official rental prices | Tenancy |
| Tenancy agreements | Tenancy |
| Signed contract documents | Tenancy |
| Occupancy | Tenancy |
| Financial obligations | Finance |
| Payment transactions | Finance |
| Payment allocations | Finance |
| Security deposits | Finance |
| Expenses | Finance |
| Financial reports | Finance |
| Receipts | Finance |
| Notification records | Notifications |
| Email delivery attempts | Notifications |
| Email delivery statuses | Notifications |

For each cross-service reference or local projection, document:

- Source service.
- Source entity.
- Source identifier.
- Consuming service.
- Local reference table or field.
- Validation mechanism.
- Update event.
- Consistency expectations.
- Out-of-order event handling.
- Missing-reference handling.
- Archival behaviour.

Historical contract and financial snapshots must remain independent of subsequent mutable profile updates.

No service may directly write another service's database.

## Reference and projection contracts

The following are proposed projections; each source UUID is a unique alternate key in the receiving service, with local FKs pointing to that unique key. Validation occurs through authenticated REST or durable versioned events. The source service remains authoritative.

| Source and entity | Consumer and local reference | Update and validation | Consistency, missing records and archival |
|---|---|---|---|
| Identity user UUID | Tenancy/Finance actor UUIDs; local audit records | Gateway-signed user identity or scoped service credential, validated at action time | Audit identity is an immutable historical reference. If identity is unavailable reject new privileged operations; deactivation does not erase records. |
| Tenancy property UUID | Finance property_references.property_id | Versioned tenancy event or authenticated source API | Projection is eventually consistent; defer/retry events with missing source and reconcile. Preserve archived references for reporting. |
| Tenancy apartment UUID | Finance apartment_references.apartment_id, property_id | Versioned apartment update or source API; property must be projected first | Apply only newer source versions; hold and retry missing dependency; preserve historical financial snapshots. Exact event name/payload is pending interface design. |
| Tenancy tenant UUID | Finance tenant_references.tenant_id | TenantUpdated or authenticated API; minimal display name/language only | Older versions must not overwrite newer data. Archive projection when source is archived; never delete related financial history or overwrite receipt snapshots. |
| Tenancy tenancy UUID | Finance tenancy_references.tenancy_id | ContractApproved / TenancyActivated / TenancyRenewed / TenancyTerminated or source API | Idempotent processing; defer when tenant/apartment projections are missing, reconcile event gaps and retain historical references. |
| Tenancy term UUID | Finance tenancy_term_references.term_id | Versioned approved-term payload or source API | Do not bill before the governing term is validated. Out-of-order or missing terms are queued for retry/reconciliation; snapshots are not overwritten by profile changes. |
| Tenancy tenant UUID | Notifications recipient_reference | TenantUpdated or authorised source API | Tenant language is authoritative in Tenancy; refresh stale data, defer missing recipient, and preserve issued notification history after archival. |
| Identity user UUID | Notifications recipient_reference | Authorised Identity API or versioned user update | Identity owns landlord language/contact. Reject or defer unresolved recipients; retain audit history. Update event contract remains to be specified. |
| Finance obligation UUID | Notifications source event and logical notification key | PaymentReminderRequested; revalidate settlement via Finance before dispatch where appropriate | Finance owns balances; cancel when settled. Defer when Finance is unavailable; deduplicate events and retain sent history. |
| Finance receipt document UUID | Notifications notification_attachments.document_id | ReceiptGenerated, followed by authorised Finance document API | Finance owns immutable receipt; retry missing/not-yet-available document and do not duplicate private files unnecessarily. |
| Tenancy contract/document UUID | Notifications notification_attachments.document_id | SigningRequested / ContractSigned and authorised Tenancy document API | Tenancy owns document; defer unavailable documents; keep historical references. |

All projections record source versions. Consumers compare versions, ignore stale updates, detect gaps and reconcile with the source before proceeding where correctness requires it; exact event ordering and contracts remain unresolved. Historical agreement and receipt snapshots never follow subsequent profile changes. No direct cross-database query or FK is allowed.

---


