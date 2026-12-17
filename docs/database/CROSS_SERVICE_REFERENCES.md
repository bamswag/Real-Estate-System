# Cross-service references

> Draft design: field-level PostgreSQL/Django types, nullability, defaults, constraints, indexes and ERDs require completion and validation. Nothing has been implemented.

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

---


