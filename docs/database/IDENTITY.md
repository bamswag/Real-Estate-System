# Identity database

> Design specification: implementation choices are proposed unless explicitly identified as approved. No schema has been deployed. Refer to the [ERD reference](ERD.md) and [database overview](../DATABASE.md).

## Identity and Gateway database

Database: `dasso_identity`

### Responsibilities

The Identity and Gateway Service owns:

- Landlord accounts.
- Authentication.
- Password recovery.
- Sessions.
- Roles and permissions.
- Multi-factor authentication.
- Recovery codes.
- Authentication-related audit records.

Tenants shall not have permanent accounts during the MVP.

### Logical table catalogue

| Table | Principal fields and responsibilities |
|---|---|
| users | UUID, email, password hash, first name, last name, preferred language, account status, last login |
| roles | Role identifier, name, description |
| permissions | Permission identifier, name, codename |
| user_roles | Association between users and roles |
| role_permissions | Association between roles and permissions |
| sessions | Session key, session data, expiration |
| email_addresses | User association, email address, verification status, primary status |
| authenticators | User association, authenticator type, protected authentication data |
| security_audit_logs | Actor, action, timestamp, relevant metadata |

These are logical entities, not instructions to recreate framework-managed tables.

Use:

- A custom Django user model configured before initial migrations.
- Django authentication groups and permissions where appropriate.
- Django database-backed sessions.
- Django Allauth email verification models.
- Django Allauth MFA models.
- Argon2id password hashing.

Map the logical entities to actual framework-managed tables during implementation.

### Security requirements

- Login email addresses must be unique under a consistent normalisation policy.
- Passwords must never be stored in plaintext.
- MFA secrets and recovery credentials must receive appropriate protection.
- Account deactivation must preserve historical audit references.
- Public registration is prohibited.
- Internal service credentials must not be stored in plaintext unnecessarily.
- Do not expose authentication data to other services.

### Proposed identity data dictionary

Identity owns this database. The names below are logical names: Django/Allauth own their framework tables and migrations, and exact names and columns must be checked against the selected versions before implementation. Framework PKs and session fields retain their native types. A custom user model must be configured before initial migrations. Use local FKs only. Nullability and defaults below describe the proposed application-facing mapping, not guarantees about framework internals.

| Logical entity | Proposed fields: PostgreSQL / Django; nullability and default | Constraints, relationships, retention |
|---|---|---|
| users | id uuid / UUIDField PK, application UUID; email varchar(254) / EmailField required; password varchar(128) / CharField required; first_name, last_name varchar(150) / CharField required default empty; preferred_language varchar(2) / CharField required default fr; is_active boolean / BooleanField default true; last_login timestamptz / DateTimeField nullable; date_joined timestamptz / DateTimeField required | Unique normalized login email via a consistent normalization policy and functional unique index; language fr/en. Deactivate rather than destroy audit references. Password is a Django-managed Argon2id hash, never plaintext. |
| roles | framework group ID (native PK), name varchar / CharField required | Use Django groups; unique name. Many users to many groups through framework membership. |
| permissions | framework permission ID (native PK), name and codename varchar / CharField; content-type FK | Use Django permissions; uniqueness scoped to content type. Many groups to many permissions. |
| user_roles | framework join ID and required user/group local FKs | Unique user/group pair; framework-owned many-to-many table. |
| role_permissions | framework join ID and required group/permission local FKs | Unique group/permission pair; framework-owned many-to-many table. |
| sessions | session_key varchar / CharField PK; session_data text / TextField; expire_date timestamptz / DateTimeField | Django database-backed session; expiry indexed. User association is encoded session state, **not a physical user FK**. |
| email_addresses | framework native PK; user local FK, email varchar, verified boolean, primary boolean | Allauth-owned; apply verified-email and primary-email constraints according to supported framework version. |
| authenticators | framework native PK; user local FK, type varchar, data JSON/text as supported | Allauth MFA-owned; protect TOTP secrets and recovery data; restrict access and follow framework migration and uniqueness constraints. |
| security_audit_logs | id uuid / UUIDField PK; actor_id uuid / ForeignKey nullable; action varchar(255) / CharField required; occurred_at timestamptz / DateTimeField required; metadata jsonb / JSONField default empty object | Local nullable actor FK with PROTECT; actor snapshot/reference retained after deactivation; index (actor_id, occurred_at) and occurred_at. Never log passwords, secrets or recovery codes. |

Identity authentication data is restricted; names and contact data are confidential. Recovery codes and MFA secrets require protection and key-management design. The framework decides physical tables and indexes for its own models; do not create duplicate custom tables. The [ERD](ERD.md#identity-database) labels sessions as a logical relationship.

Acceptance: test normalized duplicate email rejection, password hashing, MFA and recovery, rate limiting, session expiry and audit retention after deactivation (SRS FR-AUTH-001, FR-AUD-001 and NFR-001).

---


