# Identity database

> Draft design: field-level PostgreSQL/Django types, nullability, defaults, constraints, indexes and ERDs require completion and validation. Nothing has been implemented.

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

### Identity ERD

Create a Mermaid ERD showing:

- User-to-role relationships.
- Role-to-permission relationships.
- User-to-authenticator relationships.
- User-to-email relationships.
- User-to-audit-record relationships.
- Logical session associations.

Do not depict framework-managed session relationships as physical foreign keys where none exist.

---


