# DASSO — Project Execution Roadmap

**Version:** 1.0 (proposed execution baseline)  
**Project:** Real-Estate-System / Résidence DASSO, Bali, Douala, Cameroon  
**Prepared:** 12 December 2026  
**Start:** Monday, 14 December 2026  
**Target production handover:** Saturday, 20 Mar 2027  
**Contingency deadline:** Saturday, 27 Mar 2027  
**Owners:** Technical Lead (you) and Asma (Business & Data Analyst)  
**Status:** Ready for team scheduling review; no implementation or repository changes verified.

> Goal: deliver the approved secure, bilingual, responsive MVP as early as realistically possible, with business validation and testing running alongside implementation. Dates are a planning baseline, not promises. Do not launch before the mandatory production gates pass.

## Contents

1. [Scope and assumptions](#1-scope-and-assumptions)
2. [Responsibilities and working agreement](#2-responsibilities-and-working-agreement)
3. [Timeline and weekly assignments](#3-timeline-and-weekly-assignments)
4. [Feature backlog and detailed tasks](#4-feature-backlog-and-detailed-tasks)
5. [Handovers and critical path](#5-handovers-and-critical-path)
6. [Business rules and acceptance examples](#6-business-rules-and-acceptance-examples)
7. [Security, responsive design and quality](#7-security-responsive-design-and-quality)
8. [Risks and outstanding decisions](#8-risks-and-outstanding-decisions)
9. [Release gates and handover](#9-release-gates-and-handover)
10. [Tracking, changes and maintenance](#10-tracking-changes-and-maintenance)

## 1. Scope and assumptions

### 1.1 Planning baseline

The repository has been inspected: README, SRS, architecture, ADRs and database documentation exist. No API specification, OpenAPI contracts, event schemas or AGENTS.md are present. T01 must track these gaps, recover the original grouping of the 12 API decisions and estimate any additional work without inventing requirements.

- One residential building, eight apartments, one landlord-facing application, no public registration and no permanent tenant accounts.
- Four independently deployable Django microservices: Identity & Gateway, Property & Tenancy, Finance and Notifications. One PostgreSQL 17 instance with four isolated databases; UUID references across services; no cross-database foreign keys.
- React/TypeScript/Vite, Node 24 LTS, npm, Tailwind/shadcn/ui/Lucide, React Router, TanStack Query, React Hook Form, Zod, Recharts and i18next. French default, English available. Django gettext for backend messages.
- Python 3.13, Django 5.2 LTS, DRF, uv, Allauth Headless, sessions/CSRF, Argon2id, TOTP, scoped internal signed credentials. Use approved REST v1, OpenAPI 3.0.3, drf-spectacular, Swagger UI and openapi-typescript; Postman optional. Use outbox/inbox and HTTP events, Saga workflows, Cron and management commands. No Redis, Celery, Kafka, RabbitMQ or Kubernetes for core DASSO.
- docxtpl, LibreOffice headless and num2words for contracts; WeasyPrint for receipts; private service-owned persistent file storage. Brevo for email; Documenso conditional, not a launch dependency. Physical signing is the production MVP route.
- Ubuntu 24.04 LTS VPS, Docker Compose, Caddy, Gunicorn, HTTPS, PostgreSQL, UptimeRobot, GitHub Actions, pytest/pytest-django/Factory Boy, Vitest/React Testing Library/Playwright, Ruff/ESLint/Prettier. Provider/domain/backup choice remain pending.
- Manual external payments only; no payment gateway, tenant portal, public listings, multi-property management, digital inspections or maintenance scheduling. Maintenance expenses are included. No WebSockets initially.

### 1.2 Capacity and schedule assumptions — confirm at kickoff

| Item | Planning assumption |
|---|---|
| Technical Lead availability | 30 working hours per normal week (roughly 5 hours/day on average over Mon–Sat); 16 hours each holiday week |
| Asma availability | 8 hours per normal week (flexible around university; some reviews on Saturdays); 4 hours each holiday week |
| Holidays | No work planned on 25 Dec or 1 Jan; reduced 21–24 Dec and 28–31 Dec weeks |
| Weekly coordination | 30-minute joint review included in each person's weekly load; Sunday off |
| Implementation estimates | Focused hours include coding, tests, documentation and fixing ordinary defects; assume Codex assistance and existing approved design docs |
| External input | Owner approval, legal/privacy review, provider provisioning and actual tenant data availability are not guaranteed; arrange early, not on release day |
| UI/UX | No standalone upfront design milestone. Design screens immediately before building them, beginning with the first frontend slice in week 4. A basic framework shell in week 1 is not UI design. |
| Release confidence | Ambitious baseline, not a guaranteed completion date; re-estimate at each milestone. One engineer cannot work two technical tasks simultaneously. |

**Estimated baseline effort through handover:** 384 hours for the Technical Lead, 92 hours for Asma, including weekly reviews. **Reserved week 15:** 15.5 technical and 4.5 business hours; totals including reserve 399.5 and 96.5 hours respectively. Normal weeks have a small unused capacity allowance; the main contingency is the final week. If major work or external approvals slip, replan the deadline rather than reducing security or testing.

If you can sustain only 20 technical hours/week, the same engineering effort would require roughly 19 working weeks before holiday/approval delays; the March date must move. Do not assume Asma is available beyond the stated hours, and confirm her examination schedule. These estimates are not a benchmark of actual development velocity.

### 1.3 Priority and completion conventions

- **P0:** required MVP feature, safety requirement or launch dependency. Must be completed before production, unless a documented alternative fully satisfies the requirement.
- **P1:** supporting business/design improvement or reserve task; can move if the underlying required outcome is already met.
- **T** = Technical Lead; **A** = Asma. Every task has one accountable owner. Task IDs are stable, not a sequence of execution; use dates and dependency IDs to order work.
- A date range is a scheduling window, not a promise of working full days. Same-day dependent tasks are sequential handovers: predecessor completed first, then successor. Weekly plan allows flexibility within capacity. Use the earlier dependency cutoff for each task, and do not start dependent work until evidence is available.
- The task's final column defines its specific deliverable and measurable acceptance condition. A task is done only when that condition **and the applicable common definition of done in section 7** are met. Checkboxes are initially unchecked.


**A02 input and handover:** The three historical tenancy contracts (A1, B1 and B2) and `PROPERTY_INFORMATION.pdf`, `PAYMENT_RULES.pdf` and `CONTRACT_REQUIREMENTS.pdf` are supplied in the private business workspace; do not commit them. The nine deliverables are `Contract_A1.docx`, `Contract_A2.docx`, `Contract_A3.docx`, `Contract_A4.docx`, `Contract_B1.docx`, `Contract_B2.docx`, `Contract_B3.docx`, `Contract_B4.docx` and `Contract_Review.docx`. All contracts are French drafts with fictional tenants, not approved for signature. A02 remains unverified and its 16 December deadline has passed; review status jointly. A01 is not a prerequisite. The two recovered hours remain unassigned.

## 2. Responsibilities and working agreement

The [project chat workflow](WORKFLOW.md) defines six chat responsibilities, the owner approval and independent verification gates, and Git handoffs. This roadmap remains the single authority for planning and live feature status. The dates and unchecked tasks below are planning targets, not feature approvals or proof of completion.

### Feature status and evidence record

Roadmap Organisation maintains one entry per approved or proposed feature here or in the existing feature catalogue below, without creating a competing tracker. Preserve existing task IDs, estimates, dates and historical evidence. For each feature, record the following dimensions independently, using a dated evidence link or “not started”, “pending”, “unknown” or “not applicable” as appropriate. A checkmark in a task row alone does not imply owner acceptance or deployment.

| Feature / ID | Brief and owner approval (UI approval if needed) | Implementation / revision | Tests and independent reviews / environment | Commit / SHA | Push / remote | PR | Merge | Owner acceptance | Deployment | Next action / blockers |
|---|---|---|---|---|---|---|---|---|---|---|
| No feature approved under this workflow yet | Not applicable to workflow setup | No product feature started by this setup | Not applicable | Not inferred | Not inferred | Not inferred | Not inferred | Not inferred | Not inferred | Prepare a feature brief when requested |

For subsequent updates, replace the illustrative row with evidence-backed feature entries and retain dated history or links to it. Each authorised commit, push, PR or merge requires the [handoff fields](WORKFLOW.md#git-event-handoff); Roadmap Organisation verifies available GitHub facts before recording them. Separate PR merge, owner acceptance and deployment remain distinct.

| Area | Technical Lead | Asma |
|---|---|---|
| Business rules and property facts | Review and translate into implementation; resolve technical questions | Own validation, compare with existing contract/property information, flag uncertainties |
| Contracts | Build template versioning, generation, signing and storage | Prepare expected French outputs for all eight flats; compare generated PDFs and validate wording |
| Payments | Build billing/ledger/receipts and financial integrity tests | Verify amounts, included charges, schedules and real-world scenarios |
| Database | Own PostgreSQL schema, constraints, migrations, encryption, seeding and access | Prepare Excel data dictionary, apartment inventory, sample records and onboarding reconciliation; no SQL or live DB access required |
| Reports | Implement calculations, filters, charts and exports if agreed | Define KPIs, formulas, sample totals, expense groupings and dashboard priorities |
| UI/UX | Design and implement responsive screens and interactions | Review French terminology, navigation, ease of use and workflow clarity |
| Testing | Automated and technical tests, defect fixes, release checks | Business acceptance tests and retests using fictional data |
| Production | Secure hosting, monitoring, backup/restore, rollout and maintenance | Coordinate owner review, guide/training and authorised data reconciliation |

**Communication:** one shared task board, one short weekly review (Saturday, except holiday weeks Thursday). Asma submits evidence in Word/Excel or annotated screenshots; the Technical Lead records links or references on the issue. Use a private approved workspace for sensitive business records, never source control. If information is missing, mark it unknown, agree reasonable proposals together and record decisions. Reserve Mum's involvement for essential contract wording, authority/privacy and final acceptance; combine these into a short scheduled review. Do not delay independent development waiting for nonessential answers.

## 3. Timeline and weekly assignments

### 3.1 Phase plan

| Phase | Dates | Outcome |
|---|---|---|
| P1 — Foundation and security | 14 Dec–3 Jan | Isolated services, account security, job/event foundations; business facts and reference contracts prepared |
| P2 — Tenancy and first frontend features | 4–31 Jan | Responsive shell, property/tenant records, versioned contracts, physical signing |
| P3 — Finance and communications | 1–28 Feb | Obligations, payments, deposits, expenses, receipts and reliable notifications |
| P4 — Analytics and integration | 1–14 Mar | Reports, dashboard, historical onboarding and complete integrated UAT candidate |
| P5 — Production and handover | 15–21 Mar | Verified deployment, approvals, backups, monitoring, controlled onboarding, owner training |
| P6 — Reserve and stabilisation | 22–28 Mar | Fix blockers if release slipped; otherwise early support and retest |

### 3.2 Weekly assignments and capacity

All dates in December are 2026; January–March are 2027. The deadlines below are Saturday (Thursday in holiday weeks). Individual task dates are in section 4. Weekly review `R01`–`R15` is jointly owned, 0.5 hour per person, and due on the listed review day. Deliverable: updated board, dependency/defect list and next-week commitments. Acceptance: both owners agree the next handovers; blocked tasks and changed dates are visible. Review hours are already included in the workload totals.

| Week | Work window / review | Technical Lead assignments | Hours / capacity | Asma assignments | Hours / capacity | Weekly outcome |
|---|---|---|---:|---|---:|---|
| 01 | 14 Dec 2026 – 19 Dec 2026 / R01 | T01, T02, T03, T04 | 29.5/30 | A02 | 5.5/8 | Foundation running, reference contracts handed over |
| 02 | 21 Dec 2026 – 24 Dec 2026 / R02 | T05, T06, T44 | 15.5/16 | A03 | 3.5/4 | Secure browser access and internal service boundary; billing workbook |
| 03 | 28 Dec 2026 – 31 Dec 2026 / R03 | T07, T08, T45 | 15.5/16 | A04 | 3.5/4 | Reliable jobs/events, audit and property data dictionary |
| 04 | 04 Jan 2027 – 09 Jan 2027 / R04 | T09, T10, T11 | 29.5/30 | A05, A06 | 7.5/8 | Property/tenant backend, first responsive screens, KPI draft |
| 05 | 11 Jan 2027 – 16 Jan 2027 / R05 | T46, T12, T13, T14 | 29.5/30 | A07, A26, A08 | 7.5/8 | Tenancy lifecycle and property UI; usability review |
| 06 | 18 Jan 2027 – 23 Jan 2027 / R06 | T15, T16, T17 | 28.5/30 | A10, A09 | 7.5/8 | Contract generation and preview, PDF validation |
| 07 | 25 Jan 2027 – 30 Jan 2027 / R07 | T47, T18, T19, T20 | 29.5/30 | A12, A11 | 7.5/8 | Physical signing workflow and finance scenarios |
| 08 | 01 Feb 2027 – 06 Feb 2027 / R08 | T21, T22, T23 | 29.5/30 | A14, A13 | 7.5/8 | Billing schedules and obligation UI |
| 09 | 08 Feb 2027 – 13 Feb 2027 / R09 | T48, T24, T25, T26 | 29.5/30 | A28, A15 | 6.5/8 | Payment ledger, allocation UI and receipt generation |
| 10 | 15 Feb 2027 – 20 Feb 2027 / R10 | T49, T27, T28, T29 | 29.5/30 | A29, A16 | 6.5/8 | Deposits, expenses and receipt access |
| 11 | 22 Feb 2027 – 27 Feb 2027 / R11 | T30, T50, T31, T32 | 29.5/30 | A17, A18 | 6.5/8 | End-to-end notifications and reminder rules |
| 12 | 01 Mar 2027 – 06 Mar 2027 / R12 | T51, T33, T34, T38 | 29.5/30 | A30, A19 | 7.5/8 | Dashboard and reports reconciled |
| 13 | 08 Mar 2027 – 13 Mar 2027 / R13 | T52, T35, T36, T37 | 29.5/30 | A20, A21 | 7.5/8 | Historical onboarding and integrated release candidate |
| 14 | 15 Mar 2027 – 20 Mar 2027 / R14 | T39, T40, T41, T42 | 29.5/30 | A22, A23, A24 | 7.5/8 | Production gates, controlled launch and handover |
| 15 | 22 Mar 2027 – 27 Mar 2027 / R15 | T43 | 15.5/30 | A25 | 4.5/8 | Contingency / stabilisation |

### 3.3 Milestones and approval evidence

| Milestone | Deadline | Exit evidence |
|---|---|---|
| M1 — Development foundation | 19 Dec 2026 | T01–T04 complete; four databases isolated; CI green |
| M2 — Secure access and event foundation | 31 Dec 2026 | T05–T08, T44/T45 complete; auth, retries and service security tests pass |
| M3 — Property & Tenancy ready | 30 Jan 2027 | T09–T20 complete; Asma validates contract outputs and physical signing; no production e-signing |
| M4 — Finance ready | 20 Feb 2027 | T21–T29 complete; Asma reconciles billing, payments, deposits, expenses; receipt PDFs generated |
| M5 — Communications ready | 27 Feb 2027 | T30–T32 and A18 complete; test email journeys and webhook processing verified |
| M6 — Dashboard and integrated release candidate | 13 Mar 2027 | T33–T37 and A19/A21 complete; reporting reconciliation, historical onboarding, E2E and UAT evidence |
| M7 — Target launch and handover | 20 Mar 2027 | T39–T42, A22–A24 and all mandatory release gates complete; owner acceptance and reconciled data |
| M8 — Contingency and early support | 27 Mar 2027 | T43/A25 complete; any slipped launch must meet same gates; handover/support evidence updated |

## 4. Feature backlog and detailed tasks

The feature catalogue is grouped by delivery phase. User stories describe user value, while engineering enablers cover essential work not visible to end users. Each task may become one GitHub issue. Acceptance conditions are in the final column; the universal completion rules in section 7 apply to each task. See section 3 for weekly ordering; cross-cutting F16/F17 tasks must be completed at their scheduled dates, not after all feature work.


### P1 — Foundation and security

#### F01 — Project setup and shared planning

**User story / purpose:** Engineering enabler: establish a repeatable development environment and a shared source of truth.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| Cancelled A01 | Asma | — | 0 (originally 2) | 14 Dec 2026 | 15 Dec 2026 | — | Superseded business-information compilation | Use the three supplied business reference PDFs in the private workspace; no active assignment. |
| [ ] T01 | Lead | P0 | 3 | 14 Dec 2026 | 14 Dec 2026 | - | Check existing repository and approved documents; reconcile gaps | Versioned baseline and issue list; SRS, architecture, database and API contracts agree or gaps are tracked. |
| [ ] T02 | Lead | P0 | 10 | 14 Dec 2026 | 16 Dec 2026 | T01 | Scaffold four Django services, React shell and Compose environment | Each service starts independently with Python 3.13, Django 5.2, locked dependencies and Node 24 frontend; no detailed UI design yet. |
| [ ] A02 | Asma | P0 | 5 | 16 Dec 2026 | 16 Dec 2026 | Three historical contracts and the three supplied reference PDFs | Prepare eight French reference contracts using fictional tenant details | Contract_A1.docx–Contract_A4.docx, Contract_B1.docx–Contract_B4.docx and Contract_Review.docx; document discrepancies; drafts require review and legal approval. |
| [ ] T03 | Lead | P0 | 10 | 16 Dec 2026 | 18 Dec 2026 | T02 | Set up PostgreSQL, per-service roles, private networks, Caddy dev routing and environment secrets | Four isolated databases; negative cross-database access test passes; local services reachable only through intended routes. |
| [ ] T04 | Lead | P0 | 6 | 18 Dec 2026 | 19 Dec 2026 | T03 | Set up GitHub Actions, lint, test and schema checks; issue board | CI runs relevant service tests and OpenAPI/event validation; no secrets or real tenant data committed; issue IDs match roadmap. |


#### F02 — Account access and internal security

**User story / purpose:** US-02: As a landlord, I want secure login and account recovery, so that only authorised people can manage my property.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] A03 | Asma | P0 | 3 | 21 Dec 2026 | 23 Dec 2026 | A02 | Validate rental, deposit and communal amounts and payment calendar | Excel for all eight units with signing, quarterly, partial month, renewal and payment split examples; flag same-month turnover and month-end ambiguities. |
| [ ] T05 | Lead | P0 | 8 | 21 Dec 2026 | 23 Dec 2026 | T04 | Implement custom user, Allauth Headless login/logout, sessions, Argon2id, password recovery and MFA | Native installed-version routes verified; no public registration; login, TOTP, recovery codes, rate limiting and session invalidation tested. |
| [ ] T06 | Lead | P0 | 6 | 23 Dec 2026 | 24 Dec 2026 | T05 | Implement gateway routing, CSRF, service identity and permission checks | Explicit route allowlist; untrusted headers stripped; scoped signed credentials validated; no browser JWTs; denied requests tested. |


#### F03 — Events, background work and audit foundations

**User story / purpose:** Engineering enabler: reliable cross-service communication, traceability and safe retries.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] A04 | Asma | P0 | 3 | 28 Dec 2026 | 30 Dec 2026 | A03 | Prepare apartment inventory and business data dictionary | Excel with eight units, owner descriptions, facilities, equipment, field definitions and required/optional flags; unknowns marked, not fabricated. |
| [ ] T07 | Lead | P0 | 9 | 28 Dec 2026 | 30 Dec 2026 | T06 | Implement outbox, inbox, per-consumer delivery, idempotency and job processing foundations | Durable events and jobs with leases, retry limits, dedupe and replay; duplicate and failure tests pass. |
| [ ] T08 | Lead | P0 | 5 | 30 Dec 2026 | 31 Dec 2026 | T07 | Set up audit logging, correlation IDs, redaction, health endpoints and protected job polling | Trace request across services; secret/identity data absent from logs; service-qualified job status and safe health checks tested; audit collection restricted. |


### P2 — Tenancy and first frontend features

#### F04 — Property, tenants and rental price history

**User story / purpose:** US-04: As a landlord, I want to view apartments and register tenants, so that I can manage occupancy accurately.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] A05 | Asma | P0 | 4 | 04 Jan 2027 | 06 Jan 2027 | A04 | Prepare fictional tenant, tenancy, payment, deposit and expense records; historical onboarding sample | Linked sample workbook with realistic cases, no real PII, opening balance examples and mandatory/optional review. |
| [ ] T09 | Lead | P0 | 12 | 04 Jan 2027 | 06 Jan 2027 | T08,A04 | Implement tenancy database models, apartment/facility APIs and controlled seed data | Eight apartment records match approved prices and inventory; price history and non-overlap constraints tested. |
| [ ] A06 | Asma | P1 | 3 | 06 Jan 2027 | 09 Jan 2027 | A05 | Define dashboard metrics and financial report expectations | KPI sheet with formulas, period, cash vs earned basis, expected inputs and example calculations; recommend simple charts and French labels. |
| [ ] T10 | Lead | P0 | 10 | 06 Jan 2027 | 09 Jan 2027 | T09 | Implement tenant CRUD, search, archive/restore, permissions and sensitive data handling | Tenant fields including email supported; no permanent tenant accounts; identity numbers protected and excluded from routine list/log responses; archival keeps history. |


#### F05 — Frontend foundation and property workspace

**User story / purpose:** US-05: As a landlord, I want a clear interface on my phone and laptop, so that I can manage records anywhere.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] T11 | Lead | P0 | 7 | 08 Jan 2027 | 09 Jan 2027 | T06,T08 | Start frontend design: layout, navigation, typography, accessible components, French default and English switch | Responsive design tokens and navigation plus login/MFA screens connected to real auth; keyboard, focus and error states tested. |
| [ ] A07 | Asma | P1 | 3 | 11 Jan 2027 | 13 Jan 2027 | A06 | Review French terminology, navigation and property workflow sketches | Short annotated review with prioritised usability issues, using existing knowledge of Mum's needs. |
| [ ] T12 | Lead | P0 | 9 | 11 Jan 2027 | 13 Jan 2027 | T10,T11 | Design and build apartment and tenant list/detail/form screens | Real APIs, search, validation, archive, responsive tables/cards and permission-safe display; tested at 360px and laptop width. |
| [ ] A08 | Asma | P0 | 3 | 14 Jan 2027 | 16 Jan 2027 | T12,A05 | Review property/tenant screens using fictional records | Acceptance checklist with pass/fail and actionable defects; no direct database access. |


#### F06 — Tenancy lifecycle and contracts

**User story / purpose:** US-06: As a landlord, I want to generate accurate agreements and manage renewals, so that the contractual record remains correct.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] T13 | Lead | P0 | 14 | 13 Jan 2027 | 16 Jan 2027 | T10,A02,A03,T44,T46 | Implement tenancy, terms, availability, occupancy commitments and lifecycle APIs | Concurrent overlapping commitments rejected; renewals preserve tenancy UUID; notice/closure dates and historical terms preserved; no automated eviction. |
| [ ] T14 | Lead | P0 | 4 | 16 Jan 2027 | 16 Jan 2027 | T13,A02 | Set up versioned templates, draft contracts and document metadata | Approved version snapshots and private storage ownership defined; old signed contracts unchanged. |
| [ ] A10 | Asma | P0 | 3 | 18 Jan 2027 | 20 Jan 2027 | A03,A05 | Prepare contract/renewal and signing acceptance scenarios | Fictional cases with expected status changes, signature rejection, expiry, termination and historical agreement behaviour. |
| [ ] T15 | Lead | P0 | 12 | 18 Jan 2027 | 20 Jan 2027 | T14 | Implement docxtpl, LibreOffice conversion, French monetary wording, preview and approval jobs | Eight reference PDFs generated; approval binds exact version; polling, retries and failures tested; only approved templates used for final use. |
| [ ] T16 | Lead | P0 | 11 | 20 Jan 2027 | 23 Jan 2027 | T15 | Design/build contract creation, preview, approval and lifecycle screens | Landlord can create, review, renew and record notices with clear statuses; mobile forms and job polling work. |
| [ ] A09 | Asma | P0 | 4 | 21 Jan 2027 | 23 Jan 2027 | T15,A02 | Compare generated PDFs to reference contracts | Eight-output checklist; errors in amounts, descriptions, clause numbering and French amounts recorded; no legal approval claimed. |


#### F07 — Secure physical signing and private documents

**User story / purpose:** US-07a: As a tenant, I want to download, sign and upload my agreement without an account, so that I can complete signing easily. US-07b: As a landlord, I want to verify and archive signed pages, so that I retain the correct agreement.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] T17 | Lead | P0 | 5 | 22 Jan 2027 | 23 Jan 2027 | T15 | Implement reusable private file validation and authorised download controls | Private persistent storage; MIME/signature/size validation, safe filenames, path traversal tests and file integrity hashes. |
| [ ] A12 | Asma | P0 | 3 | 25 Jan 2027 | 27 Jan 2027 | A03,A05 | Prepare finance acceptance scenarios and reconcile pending billing decisions | Expected amounts for partial/advance/combined payments, deposit/refund, renewal, turnover and historical balances; unresolved policy flagged. |
| [ ] T18 | Lead | P0 | 11 | 26 Jan 2027 | 27 Jan 2027 | T17,T08,T47,A10 | Implement signing requests, seven-day scoped links, restricted access exchange, upload and verification APIs | PDF/JPEG/PNG ≤20 MB; tokens hashed, revoked/expired/replaced correctly; scanner-safe GET; landlord signature completion and version binding; no automatic execution from upload. |
| [ ] T19 | Lead | P0 | 11 | 27 Jan 2027 | 29 Jan 2027 | T18,T16 | Design/build tenant mobile signing page and landlord review/archive screens | Tenant can download/upload without account; rejected pages can be resubmitted; signed agreement and evidence retained; no cross-contract access. |
| [ ] A11 | Asma | P0 | 4 | 29 Jan 2027 | 30 Jan 2027 | T19,A10 | Test signing workflow on phone and laptop | Pass/fail for valid, rejected, wrong, expired and repeated upload; review instruction wording and readability. |
| [ ] T20 | Lead | P0 | 6 | 29 Jan 2027 | 30 Jan 2027 | T19 | Integrate signing event and development-only Documenso adapter | Test signing event with fake provider and fictional electronic-signing sandbox where supported; disabled for live use, webhook verification pending if unavailable; physical route independent. |


### P3 — Finance and communications

#### F08 — Billing schedules and financial data

**User story / purpose:** US-08: As a landlord, I want rent, communal charges and deposits scheduled accurately, so that I know what each tenant owes.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] A14 | Asma | P1 | 3 | 01 Feb 2027 | 03 Feb 2027 | A06 | Prepare expense and deposit examples, validate category definitions | Shared/direct expenses, paid/unpaid and refund examples; budgets separated from actuals. |
| [ ] T21 | Lead | P0 | 12 | 01 Feb 2027 | 03 Feb 2027 | T13,T08,A12,T44,T46 | Implement finance models, tenancy projections, billing schedules and obligation generation | Initial six months, quarterly bill 1st due 5th, deposit x2 base and monthly fees; full initial/final partial fees; unique generation, date and concurrency tests. |
| [ ] T22 | Lead | P0 | 8 | 03 Feb 2027 | 04 Feb 2027 | T21 | Connect contract approval/cancellation, activation and renewal events to finance | Initial obligations ready at signing; duplicates and out-of-order handled; explicit workflow state and financial failure retry; cancellation uses adjustments. |
| [ ] T23 | Lead | P0 | 9 | 04 Feb 2027 | 06 Feb 2027 | T22 | Design/build obligation lists, schedule and outstanding balance screens | Separate due/coverage dates and timing/settlement states; filters and current balances work on phone/laptop. |
| [ ] A13 | Asma | P0 | 4 | 06 Feb 2027 | 06 Feb 2027 | T23,A12 | Compare billing output to expected workbook | Check B2 mid-month schedule, renewal, overdue and communal examples; discrepancies logged. |


#### F09 — Payments, allocations and receipts

**User story / purpose:** US-09a: As a landlord, I want to record payments and choose allocations, so that balances remain correct. US-09b: As a tenant, I want a receipt for my payment, so that I have proof.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] T24 | Lead | P0 | 12 | 09 Feb 2027 | 10 Feb 2027 | T21,T22,A12,T48 | Implement payment recording, atomic confirmation, allocations, unallocated credit and reversals | Manual allocation; duplicate requests and concurrent allocations cannot overspend; local transaction and outbox tested; no online collection. |
| [ ] T25 | Lead | P0 | 10 | 10 Feb 2027 | 12 Feb 2027 | T24,T23 | Design/build payment entry, allocation and correction UI | Preview allocation and balances; reasons for reversals; duplicate click protected; responsive and clearly labelled. |
| [ ] A15 | Asma | P0 | 4 | 12 Feb 2027 | 13 Feb 2027 | T25,A12 | Validate manual payment scenarios and receipt example | Check split payments, partial/advance/overpayments, reversals, remaining balances and French receipt fields; test results recorded. |
| [ ] T26 | Lead | P0 | 6 | 12 Feb 2027 | 13 Feb 2027 | T24,T17,A28 | Implement receipt PDF job, numbering, snapshots and corrections | Unique original receipt per payment, immutable PDF, unallocated credit reconciles; failure does not undo payment; resend not regeneration. |


#### F10 — Security deposits and expenses

**User story / purpose:** US-10: As a landlord, I want to record deposit deductions, refunds and expenses, so that I can reconcile money held and property costs.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] T27 | Lead | P0 | 10 | 16 Feb 2027 | 17 Feb 2027 | T24,A14,T48 | Implement deposit ledger, refund/deduction and reversal controls | Held balance never negative; source allocation linked; deposit not counted twice or as rent; evidence attached privately. |
| [ ] T28 | Lead | P0 | 10 | 17 Feb 2027 | 19 Feb 2027 | T24,A14 | Implement expense categories, expenses, payments, budgets and equal shared allocations | Eight-way allocation includes vacant units; deterministic rounding reconciles; direct costs assigned once; paid and incurred expenses distinct. |
| [ ] T29 | Lead | P0 | 7 | 19 Feb 2027 | 20 Feb 2027 | T27,T28 | Design/build deposit and expense screens plus receipt download/history | Forms show held/available balances, categories and payment state; downloadable receipt permission enforced; mobile validation works. |
| [ ] A16 | Asma | P0 | 4 | 20 Feb 2027 | 20 Feb 2027 | T29,A14 | Check deposit and expense examples against application | Validate deduction/refund limits, shared cost rounding, paid/unpaid and budget scenarios; defect list produced. |


#### F11 — Notification delivery and reminders

**User story / purpose:** US-11a: As a tenant, I want reminders and receipts in my preferred language, so that I can pay on time. US-11b: As a landlord, I want delivery history, so that I know which messages failed.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] A17 | Asma | P0 | 3 | 22 Feb 2027 | 24 Feb 2027 | A12 | Review email and receipt wording, propose communal reminder intervals | French/English message examples, proposed intervals and recipients; approval requested from technical lead, no repeated landlord questions. |
| [ ] T30 | Lead | P0 | 11 | 22 Feb 2027 | 24 Feb 2027 | T20,T26,T08 | Implement Brevo delivery, templates, attachments, retry and verified webhook handling | Signing invitations and receipt delivery work with controlled test emails; provider acceptance vs delivery distinct; ambiguous outcomes handled without claiming exactly once. |
| [ ] T31 | Lead | P0 | 9 | 24 Feb 2027 | 26 Feb 2027 | T30,T21,T50 | Implement finance reminder schedules and notification integration | Approved rent intervals; communal configuration pending approval; revalidate balances before send, suppress settled reminders; duplicate/retry and provider failure tests. |
| [ ] T32 | Lead | P0 | 8 | 26 Feb 2027 | 27 Feb 2027 | T30,T31 | Design/build notification history, status, retry and settings UI | Landlord can see failures and retry eligible delivery; French/English templates, safe provider errors and responsive screens. |
| [ ] A18 | Asma | P0 | 3 | 27 Feb 2027 | 27 Feb 2027 | T32,A17 | Test invitation, receipt and reminder emails | Verify timing, language, balance, attachment and delivery status using test recipients; no real tenant messages. |


### P4 — Analytics and integration

#### F12 — Financial reports and dashboard

**User story / purpose:** US-12: As a landlord, I want clear income, expense and occupancy reports, so that I understand how my property is performing.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] T33 | Lead | P0 | 12 | 01 Mar 2027 | 03 Mar 2027 | T28,T24,A06,A29,T51 | Implement financial report queries and dashboard aggregation | Cash, earned, expected, deposit, expenses, occupancy, overdue and apartment profitability separated; period filters and unavailable-data handling tested. |
| [ ] T34 | Lead | P0 | 15 | 03 Mar 2027 | 06 Mar 2027 | T33,T11 | Design/build dashboard and financial report screens | Useful KPIs and charts, period/apartment filters, mobile tables, French/English, accessible chart alternatives; no projected value shown as actual. |
| [ ] A19 | Asma | P0 | 5 | 06 Mar 2027 | 06 Mar 2027 | T34,A06 | Reconcile dashboard and reports against sample workbook | Manually check monthly/annual and apartment totals, cash vs earned, no deposit revenue or double-counted expenses; usability feedback. |


#### F13 — Historical onboarding and full integration

**User story / purpose:** US-13: As a landlord, I want to import existing agreements and balances, so that I can begin using DASSO without forcing tenants to sign again.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] A20 | Asma | P0 | 3 | 08 Mar 2027 | 10 Mar 2027 | A05,A19 | Prepare consolidated UAT checklist and historical reconciliation workbook | Expected inputs, outcomes, pass/fail columns and known gaps; no real data in testing repository. |
| [ ] T35 | Lead | P0 | 11 | 08 Mar 2027 | 10 Mar 2027 | T22,T24,T27,A05,T46,T52 | Implement historical onboarding staging, validation, commit and reconciliation | Historical terms preserved; detailed history vs opening balances mutually reconciled; no duplicate receipts/reminders; partial Saga recovery tested. |
| [ ] T36 | Lead | P0 | 7 | 10 Mar 2027 | 11 Mar 2027 | T35 | Design/build onboarding forms and review screens | Landlord can enter records, upload historical agreements, preview totals, resolve errors and commit safely. |
| [ ] T37 | Lead | P0 | 10 | 11 Mar 2027 | 13 Mar 2027 | T36,T34,T32 | Run integrated end-to-end, failure, API contract and accessibility tests; fix critical gaps | Full new tenant to receipt, renewal, termination, expense and onboarding journeys pass; no unexplained ledger discrepancies; responsive checks recorded. |
| [ ] A21 | Asma | P0 | 4 | 12 Mar 2027 | 13 Mar 2027 | T36,A20 | Validate historical onboarding and integrated business workflows | Reconcile example opening balances and contract history; business acceptance defects prioritised. |


### P5 — Production and handover

#### F14 — Production readiness, deployment and handover

**User story / purpose:** US-14: As a landlord, I want a secure and reliable application with my existing records, so that I can confidently use it for daily property management.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] T38 | Lead | P0 | 1 | 05 Mar 2027 | 06 Mar 2027 | T49,T51 | Confirm launch prerequisites and external approvals | Release checklist records privacy/hosting, backup, domain, landlord template approval, staging and production gates; owner review booked. |
| [ ] A22 | Asma | P0 | 3 | 15 Mar 2027 | 17 Mar 2027 | A21 | Prepare simple French user guide and final onboarding checklist | Short instructions for daily workflows, safe record handling and common errors; training script ready. |
| [ ] T39 | Lead | P0 | 8 | 15 Mar 2027 | 16 Mar 2027 | T37,T38,T49 | Provision staging/production VPS and domain; configure Caddy TLS, secrets, private services and email DNS | Selected provider/domain approved; HTTPS, firewall/admin access, SPF/DKIM/DMARC and isolated credentials verified; no real data yet. |
| [ ] T40 | Lead | P0 | 8 | 16 Mar 2027 | 17 Mar 2027 | T39 | Configure automated encrypted off-host backups, restore test, monitoring and operational runbook | Restore databases and document volumes into clean environment; verify consistency; UptimeRobot, safe health endpoints, logs and job alerts work. |
| [ ] A23 | Asma | P0 | 3 | 17 Mar 2027 | 18 Mar 2027 | A22,T40,A30 | Coordinate final landlord review and essential approvals | One consolidated review: legal wording, core usability, required data and launch consent; privacy/hosting approvals coordinated with lead; no real data until gates satisfied. |
| [ ] T41 | Lead | P0 | 9 | 17 Mar 2027 | 19 Mar 2027 | T40,A21 | Run release security, performance, mobile and recovery checks; close priority defects | CI, permission isolation, upload attacks, CSRF, rate limits, dependency scans, E2E, responsive and performance checks pass; rollback rehearsed; no critical/high unresolved risks. |
| [ ] A24 | Asma | P0 | 1 | 19 Mar 2027 | 20 Mar 2027 | T41,A23 | Support controlled onboarding and handover | Compare authorised real-data totals in private environment; record owner acceptance and open nonblocking issues. |
| [ ] T42 | Lead | P0 | 4 | 19 Mar 2027 | 20 Mar 2027 | T41,A23 | Deploy approved release, reconcile real onboarding and hand over | All production gates passed; backup before import, authorised data entered and reconciled, landlord completes core flows; rollback ready. Release conditional on owner acceptance and privacy approval. |


### P6 — Reserve and stabilisation

#### F15 — Contingency and early support

**User story / purpose:** Engineering and business enabler: protect the release date against defects and confirm stability after launch.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] A25 | Asma | P1 | 4 | 22 Mar 2027 | 27 Mar 2027 | A23 | Reserved business retest / early feedback | Retest corrected workflows, confirm reconciliation and record landlord feedback; if launch slips, support revised acceptance. |
| [ ] T43 | Lead | P0 | 15 | 22 Mar 2027 | 27 Mar 2027 | T41 | Reserved contingency / post-launch stabilisation | If release blocked, close blockers and repeat gates; otherwise monitor, fix launch defects and confirm recovery and handover. No speculative features. |


### Cross-cutting — Decisions and release preparation

#### F16 — Early release decisions and policy closure

**User story / purpose:** Engineering and business enabler: resolve decisions before affected features or production, without reopening settled scope.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] T44 | Lead | P0 | 1 | 23 Dec 2026 | 24 Dec 2026 | A03 | Agree billing policy edge-case register and decision owners | Record recommended month-end, turnover, signing vs commencement, initial/final fee cases and approvals or explicitly defer affected cases. |
| [ ] T45 | Lead | P0 | 1 | 30 Dec 2026 | 31 Dec 2026 | T07 | Record internal security and event protocol decisions | Credential signing/key rotation, sensitive field encryption/key management, event schema versions, job scopes, replay/retention and safe error rules specified before dependent services. |
| [ ] A26 | Asma | P0 | 1 | 11 Jan 2027 | 13 Jan 2027 | A05 | Consolidate essential business questions and evidence | One short list for lead review; only essential owner approvals carried to final review. |
| [ ] T46 | Lead | P0 | 2 | 11 Jan 2027 | 12 Jan 2027 | A05,T10 | Agree historical import and activation prerequisites | Document proposed cutover reconciliation, signed agreement and payment checks; unresolved matters block affected behaviour, not unrelated work. |
| [ ] T47 | Lead | P0 | 1 | 25 Jan 2027 | 26 Jan 2027 | T17 | Release legal scope checkpoint | Record production Documenso off; physical evidence workflow, signing risks and privacy obligations tracked. Development-only electronic integration boundary documented. |
| [ ] T48 | Lead | P0 | 1 | 08 Feb 2027 | 09 Feb 2027 | A14,T44 | Agree deposit deduction and rounding rules | Record deterministic expense remainder order and deposit deduction policy; unresolved cases flagged with release impact. |
| [ ] T49 | Lead | P0 | 2 | 15 Feb 2027 | 16 Feb 2027 | T03 | Start provider and backup selection research | Compare candidate VPS/domain/backup options and hosting/privacy obligations; select or escalate before release, no purchase implied. |
| [ ] T50 | Lead | P0 | 1 | 24 Feb 2027 | 24 Feb 2027 | A17 | Approve communal reminder configuration before enabling | Document approved intervals and recipients before enabling communal reminders; if unresolved keep automation disabled and flag launch impact. |
| [ ] T51 | Lead | P0 | 1 | 01 Mar 2027 | 01 Mar 2027 | A06,T28 | Confirm report definitions and earned-income rounding | Confirm KPI definitions and earned-income rounding; resolve or flag policy before report coding; no statutory accounting claims. |


#### F17 — Release evidence and maintenance preparation

**User story / purpose:** Engineering enabler: prepare the production evidence and support process before launch.

| Done / ID | Owner | Priority | Effort (h) | Start | Deadline | Depends on | Work | Deliverable / acceptance criteria |
|---|---|---|---:|---|---|---|---|---|
| [ ] A28 | Asma | P1 | 2 | 08 Feb 2027 | 10 Feb 2027 | A06,A12 | Review receipt fields and expected payment reports before implementation | Annotated receipt example and reconciliation checklist for T26; no real tenant data. |
| [ ] A29 | Asma | P1 | 2 | 15 Feb 2027 | 17 Feb 2027 | A06,A14 | Prepare actual-versus-budget and apartment report examples | Small example workbook with formulas, period definitions and rounding issues, delivered ahead of analytics work. |
| [ ] A30 | Asma | P0 | 2 | 01 Mar 2027 | 03 Mar 2027 | A02,A10 | Consolidate essential landlord approval pack | One-page summary of revised legal wording, any unavoidable billing decisions and final review agenda; avoid repeated questions. |
| [ ] T52 | Lead | P0 | 1 | 08 Mar 2027 | 08 Mar 2027 | T38 | Release evidence checkpoint | Confirm approved data processing and lawful hosting review is in progress; track evidence and approval owner, no real data import before approval. |

## 5. Handovers and critical path

### 5.1 Essential business-to-engineering handovers

| Asma deliverable | Due | Engineering use / deadline | Acceptance before work starts |
|---|---|---|---|
| A02 reference contracts | 16 Dec 2026 | T13/T14, week 5; T15, week 6 | Eight named French draft contracts plus Contract_Review.docx; fictional tenants; discrepancies documented; completion unverified |
| A03 billing workbook | 23 Dec | T44, week 2; T13, week 5; T21, week 8 | Initial/quarterly/deposit/communal figures and mid-month dates independently checked |
| A04 apartment inventory/data dictionary | 30 Dec | T09, 4 Jan | Structured eight-unit data and required/optional fields; no fabricated attributes |
| A05 fictional data and opening balance sample | 6 Jan | T46, 11 Jan; T35, 8 Mar | Linked records and reconciliation example |
| A06 KPI definitions | 9 Jan | T33, 1 Mar; T34, week 12 | Explicit numerator, denominator, time period and worked examples |
| A10 contract/signing cases | 20 Jan | T18/T19, week 7 | Expected results for success, rejection, expiry and renewal |
| A12 finance scenarios | 27 Jan | T21, 1 Feb; T24, week 9 | Expected amounts and flagged policy edge cases |
| A14 expenses and deposits | 3 Feb | T48, week 9; T27/T28, week 10 | Shared/direct costs, held balance and expense payments |
| A28 receipt expectations | 10 Feb | T26, week 9 | Annotated sample receipt and reconciliation |
| A17 email wording and reminder proposals | 24 Feb | T50/T31, 24 Feb | Tenant/landlord recipient and intervals agreed before enabling |
| A29 report examples | 17 Feb | T33, 1 Mar | Monthly, annual, apartment and budget examples |
| A30 essential owner approval pack | 3 Mar | T38, week 12; A23, week 14 | One short agenda and unresolved decisions, not repeated questionnaires |
| A21 integrated business validation | 13 Mar | T41, week 14 | Test results and defect priorities |
| A23 final owner review | 18 Mar | T42, week 14 | Required approvals, consent to launch and privacy/hosting clearance; owner review booked ahead |

If a handover is missed, the Technical Lead can work on nondependent tasks (tests, UI shell, documentation, security or mocks) but must not silently implement unverified financial or contractual rules. Escalate the missing input at the next check-in or immediately if it blocks the critical path.

### 5.2 Engineering-to-business handovers

| Engineering output | Business review | Evidence |
|---|---|---|
| T12 property/tenant screens | A08, week 5 | Mobile/laptop review and data accuracy |
| T15 generated contract PDFs | A09, week 6 | Expected versus actual contract comparison |
| T19 signing screens | A11, week 7 | Realistic physical signing and expired/rejected upload checks |
| T23 obligation UI and ledger | A13, week 8 | Independent workbook reconciliation |
| T25 payment UI | A15, week 9 | Partial, split and advance payment checks |
| T29 expense/deposit UI | A16, week 10 | Shared cost and refund reconciliation |
| T32 notifications | A18, week 11 | Actual test-recipient email results |
| T34 reporting screens | A19, week 12 | Independent analytics verification |
| T36 onboarding | A21, week 13 | Historical balances and full business journey |
| T41 release checks / T42 controlled import | A24, week 14 | Owner acceptance and balance reconciliation before final sign-off |

### 5.3 Critical path and capacity constraints

The release is constrained mainly by one Technical Lead. The practical critical chain is the following, with resource sequencing between features even when some tasks have no strict data dependency:

`T01–T04 → T05–T08 → T09/T10 → T13/T14/T15 → T17/T18/T19 → T21/T22 → T24 → T26/T27/T28 → T30/T31 → T33/T34 → T35/T36/T37 → T39/T40/T41 → T42`.

Critical business inputs: A02/A03/A04 → T09/T13/T15/T21; A05 → T46/T35; A12 → T21/T24; A06/A29 → T33; A23 → T42. UI tasks T11/T12/T16/T19/T23/T25/T29/T32/T34/T36 are also release requirements, not optional work after the backend. T20/T30 connect signing and email; T44–T52 resolve cross-cutting decisions before their affected work. The schedule is a resource-aware weekly plan, not a mathematically optimised daily CPM schedule; adjust dates if actual throughput differs.

Use mock providers and sample event contracts early to test integration without waiting for Brevo or Documenso. Finish one vertical slice at a time. Asma can do preparation and review in parallel, but never count her hours as engineering capacity. The reserve week is intentionally not assigned to new features.

## 6. Business rules and acceptance examples

These examples are a baseline for Asma's independent workbook, not substitutes for the approved SRS. New agreements follow the revised policy; old signed agreements must retain their original terms. All amounts are whole FCFA (XAF).

### 6.1 Apartment and payment checks

| Apartment | Monthly base | Initial six months | Quarterly rent | Deposit (2 months base) | Monthly communal |
|---|---:|---:|---:|---:|---:|
| A1 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 | 50,000 |
| A2 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 | 50,000 |
| A3 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 | 50,000 |
| A4 | 550,000 | 3,300,000 | 1,650,000 | 1,100,000 | 50,000 |
| B1 | 350,000 | 2,100,000 | 1,050,000 | 700,000 | 50,000 |
| B2 | 750,000 | 4,500,000 | 2,250,000 | 1,500,000 | 50,000 |
| B3 | 750,000 | 4,500,000 | 2,250,000 | 1,500,000 | 50,000 |
| B4 | 400,000 | 2,400,000 | 1,200,000 | 800,000 | 50,000 |

- One primary tenant per tenancy. Archive records instead of ordinary permanent deletion, subject to lawful retention. Keep price history and tenancy ID across renewals. Standard annual agreement renews tacitly unless valid notice; no automated eviction or formal legal notice.
- Initial advance rent and deposit are payable at signing, separate from communal fees. Subsequent rent billed 1st, due 5th; coverage follows tenancy start. Communal charge due 1st except initial partial month due at move-in. Final partial month charged in full. Do not duplicate fee at continuous renewal. Same-month turnover and month-end anniversary rules remain unresolved until T44.
- B2 example: 15 Jan 2027 start, initial rent 4,500,000 + deposit 1,500,000 at signing; 50,000 communal due 15 Jan; next rent billed 1 Jul, due 5 Jul, covers 15 Jul–14 Oct. If tenancy ends after occupancy on 14 Jan 2028, 13 calendar months of communal charges (650,000) apply under approved first/final full-month rules, absent an agreed exception. Deposit not revenue.
- Split payment example: 1,000,000 received; landlord allocates 950,000 to 2,250,000 rent and 50,000 to fee. Remaining rent 1,300,000, fee 0, credit 0. Payment and allocation cannot be duplicated. Unallocated money remains credit.
- Deposit example: 1,500,000 held, 250,000 approved deduction and 1,250,000 refund leaves zero held. Reversal/refund rules and deduction accounting must reconcile without inventing income.
- Shared expense example: 200,000 / 8 = 25,000 per apartment, including vacant units; property total remains 200,000. Direct costs only assigned to one apartment. Whole FCFA remainder policy must be deterministic and documented.

### 6.2 Financial reporting baseline

Potential revenue at full occupancy and collection: base rent 4,450,000 monthly / 53,400,000 annually; communal fees 400,000 monthly / 4,800,000 annually; total 4,850,000 monthly / 58,200,000 annually. Annualised supplied expenses: AC 400,000; generator 800,000; gardening/pool/cleaning/security combined 1,900,000; general maintenance 3,000,000 every two years = 1,500,000 annualised. Total 4,600,000; estimated operating surplus 53,600,000, before other costs/taxes/vacancy and not verified net profit. Do not create actual transactions from estimates. Show cash vs earned income, due vs paid, budget vs actual and deposits separately. A06 and A29 define KPI formulas and exact worked examples; T51 closes recognition/rounding choices before implementation.

### 6.3 Acceptance scenario pack

Use fictional records until release approval. Asma can track these in Excel with columns: scenario ID, input, expected result, actual result, pass/fail, issue ID, retest date. The Lead adds technical assertions and automates repeatable cases.

| ID | Scenario | Expected outcome | Owner of business review |
|---|---|---|---|
| U01 | Register tenant with mandatory details, update and archive | Valid record retained; historic tenancy remains accessible; sensitive identity data not in ordinary list | A08 |
| U02 | Generate eight apartment contracts | Correct owner-approved descriptions, rental amounts and French words; clause numbering and version preserved | A09 |
| U03 | Send signing link, upload valid page, reject/re-upload, verify landlord signature | Seven-day scoped link, PDF/JPEG/PNG, ≤20 MB; no auto execution from upload; archive correct document | A11/A18 |
| U04 | Attempt conflicting tenancy and annual renewal | Conflict rejected; same tenancy ID; no repeated advance rent/deposit | A10/A13 |
| U05 | Mid-month and final-month billing | Full communal fee per approved policy; due vs coverage dates correct | A13 |
| U06 | Record partial/combined/advance/overpayment | Manual allocation and balances exact; no duplicate confirmation | A15 |
| U07 | Deposit deduction and refund | Held balance reconciles, no over-refund, not rent income | A16 |
| U08 | Record shared and direct expenses, unpaid expenses and budgets | Eight-way allocation correct; paid vs incurred distinguished; no double count | A16 |
| U09 | Confirm payment, generate and resend receipt | Original receipt unique, immutable, correct PDF; resend not new receipt | A15/A18 |
| U10 | Send upcoming/overdue reminders and settle obligation | Rent reminders at approved intervals; settled obligations suppressed; retries recorded | A18 |
| U11 | Financial report and dashboard | Independent totals match, missing data not falsely zero, cash/earned/deposit/actual separate | A19 |
| U12 | Import existing tenant, historical contract and opening balance | Reconciled balance; no duplicate initial bills, receipts or historical reminders | A21 |
| U13 | Phone/laptop, language switching and everyday workflows | French default, English switch, clear forms, accessible navigation and no blocked actions | A08/A11/A19/A21 |
| U14 | Production owner acceptance | Owner uses core journeys with guidance; data reconciled, no critical defects, backup evidence | A23/A24 |

## 7. Security, responsive design and quality

### 7.1 Common definition of done (applies to every task)

For an engineering task: deliverable exists in the repository or approved environment; agreed interface and business rules satisfied; targeted tests pass; relevant API/DB/event documentation updated; no committed secrets or real PII; CI green for affected changes; known issues explicitly logged. For a business task: deliverable is an understandable Word/Excel/checklist artifact; values reconcile with available evidence; unknowns are explicitly marked; fictional examples used; handover acknowledged by the Lead. No task is closed on a screenshot alone if functional behaviour or data integrity is not proven. A joint review is complete when the board and next actions are recorded.

For a feature: relevant frontend and backend implemented and connected; loading/empty/error states clear; French/English and mobile/laptop checks pass; automated unit/integration and relevant E2E tests pass; Asma's business acceptance cases checked; outstanding critical issues fixed; docs updated. Engineering enablers need not have a UI or business review where not applicable. During early slices, provider mocks are acceptable only until corresponding real integration gates pass.

### 7.2 Security and reliability checklist

| Control | Implementation tasks | Required evidence |
|---|---|---|
| Authentication/session/MFA/CSRF | T05/T06 | No public signup, session expiry and logout, MFA/recovery, rate limiting, secure cookies and CSRF tests |
| Authorisation and service identity | T03/T06/T45 | Denied cross-service access, scoped credentials, stripped client headers, key rotation procedure, no public internal APIs |
| Tenant PII and secrets | T01/T03/T10/T17/T39 | Least privilege, sensitive identity field protection, redacted logs, private file metadata and secrets outside Git |
| Upload/download safety | T17/T18/T19 | Size/type/content checks, safe names, expiry/revocation, no token leakage, contract/version-scoped access, protected download headers |
| Financial integrity | T21/T24/T27/T28 | Atomic confirmation, row-lock and concurrency tests, append-only corrections, deposit and expense reconciliation |
| Event/jobs/retries | T07/T08/T22/T30/T31/T35 | At-least-once delivery, inbox/outbox dedupe, bounded retries, leases, per-consumer tracking, failure recovery and reminder revalidation |
| API contract reliability | T04/T06/T37 | OpenAPI and event schema validation, stable errors, 20/100 page sizes, polling not WebSockets, idempotency conflict checks |
| External providers | T20/T30/T31 | Actual supported webhook verification, no secrets in logs, safe retries; Documenso production disabled |
| Network/HTTPS | T03/T39 | TLS, private services/DB, firewall and secured admin access; safe public health only |
| Dependency and deployment security | T04/T41 | Dependency scanning, secret scan, reviewed versions, tested rollback, no unresolved high/critical release risks |
| Data recovery and observability | T08/T40/T41 | Automated encrypted off-host backup, clean restore of DBs and files, monitoring alerts, runbook and retention decision |

### 7.3 Responsive and accessible design acceptance

Design each frontend slice just before building it. Establish the shared components at T11. Test at approximately 360px (small phone), 390px (phone), 768px (tablet), 1280px (laptop) and 1440px (desktop), plus one real mobile device when available. These are proposed test widths, not a new scope constraint.

- No horizontal page overflow; tables may use intentional horizontal scroll or mobile card layout. Forms, dialogs, navigation and upload controls work on touch and keyboard.
- Clear labelled inputs, visible focus, sufficient contrast, understandable validation, loading/empty/error states and meaningful button labels. Use accessible chart labels and table alternatives. Respect screen-reader semantics and reduced-motion settings where applicable.
- Long French labels and currency values must not truncate critical information. Test in French and English; use approved legal wording for contracts rather than auto-translation.
- Include responsive checks for login/MFA, apartment/tenant forms, contract preview, tenant upload, payment allocation, reports and onboarding. Record screenshots or automated viewport evidence with issues.
- Test current available Chrome/Chromium, Firefox and WebKit/Safari-compatible browser coverage using Playwright where practical. No claim of universal device compatibility without testing.

### 7.4 Test strategy by stage

| Stage | Engineering tests | Asma's contribution |
|---|---|---|
| Foundation | pytest/pytest-django, API permissions, CI, DB isolation, event schema validation | Business facts and sample data |
| Tenancy | Date constraints, concurrent occupancy, contract snapshots, PDF and signing security, Playwright flow | Expected contracts, validation and signing scenarios |
| Finance | Ledger math, concurrent allocations, idempotency, reversals, receipt uniqueness, expense rounding | Independent workbook and payment/deposit tests |
| Notifications | Test Brevo recipient, verified webhooks, duplicate/retry/settlement cases | Language and message timing |
| Reports/onboarding | Query reconciliation, import idempotency, partial Saga recovery, missing-data states | Independent reports and opening balances |
| Release | Security, dependency scans, restore, E2E, performance and responsive regression | Final UAT and training |

Performance targets are proposed for this small workload: core list/detail API requests normally within 1 second at modest concurrency in staging (excluding network variability), common screens usable within about 3 seconds on a reasonable connection, document generation and bulk import run asynchronously with visible progress. Measure on selected VPS and revise documented targets if necessary; never claim measured results before T41.

## 8. Risks and outstanding decisions

### 8.1 Decision register — do not silently invent business rules

| Decision / open item | Responsible | Resolve by | Impact if unresolved |
|---|---|---|---|
| End-of-month rental anniversaries (29th/30th/31st), same-month turnover and unusual partial-period rent | Lead + Asma | 24 Dec / T44; A12 checks by 27 Jan | Block affected billing cases, not ordinary approved schedules |
| Exact activation prerequisites and contract status/notice rules | Lead + Asma | 12 Jan / T46 | Cannot activate noncompliant tenancy; record exception policy before implementation |
| Historical opening balance vs detailed import and cutover date | Lead + Asma | 12 Jan initial policy / T46; final dry-run by 13 Mar | Risk duplicate obligations/receipts; no production import until reconciled |
| Internal token format, signing, rotation, event ordering, Saga coordination, idempotency retention | Lead | 31 Dec / T45; refine before affected endpoints | Security and reliability blockers for internal service use |
| Exact native Allauth interfaces and selected release | Lead | 23 Dec / T05 | Authentication integration blocked until verified |
| Sensitive field encryption, lawful data processing and hosting jurisdiction | Lead (qualified advice if needed), Asma coordinates owner | Technical control before T10; production determination by T38/T52 and A23 | No real tenant data or production launch without required clearance |
| Final revised French legal template and physical signature process | Asma + landlord approval; Lead implements | Draft A02 by 16 Dec 2026; consolidate A30 by 3 Mar; owner approve by 18 Mar | Use fictional templates until approved; no live new contracts without approval |
| Deposit deduction accounting and expense remainder policy | Lead + Asma | 9 Feb / T48 | Block ambiguous adjustments/reports, preserve evidence |
| Communal reminder schedule and recipients | Asma proposes, Lead approves | 24 Feb / A17/T50 | Keep unapproved automation off; confirm launch impact, do not invent intervals |
| Earned-income allocation and rounding | Lead + Asma | 1 Mar / T51 | Financial analytics must not misrepresent income |
| VPS/domain, backup storage and recovery objectives | Lead | Shortlist/decision T49 by 16 Feb; confirm T38 by 6 Mar; verify T39/T40 by 17 Mar | Launch blocked until actual infrastructure/restore tested |
| Brevo webhook authenticity and sending configuration | Lead | 24 Feb / T30; production DNS T39 | Do not enable unverified production callback; delivery reliability gate |
| Documenso licensing, certificate/legal equivalence and verified webhooks | Lead, appropriate legal review | Deferred beyond physical-signing MVP unless separately approved | Keep electronic signing disabled for real agreements; not a blocker to physical signing launch |
| Data retention, lawful deletion, actual tenant data access and approval | Lead + owner | T38/T52 and A23 by 18 Mar | No unauthorised real-data import; archive is not a substitute for lawful retention/deletion obligations |

### 8.2 Risk register

| Risk | Likelihood / impact (planning judgement) | Mitigation | Owner / trigger |
|---|---|---|---|
| Solo engineering estimates too optimistic | High / High | Track actual hours; replan at M2/M3; prioritise approved P0, defer new features, use reserve | Lead; >20% effort variance or missed critical handover |
| Asma's university schedule changes | Medium / High | Front-load contracts/data; time-box reviews; use existing reference data; adjust delivery dates jointly | Asma; availability below baseline |
| Contract wording or property details inaccurate | Medium / High | Reference outputs, discrepancies log, limited consolidated landlord review; preserve original signed contracts | Asma; mismatch in A09 |
| Billing edge cases or accounting errors | High / High | Independent workbook, database constraints, concurrency and reconciliation tests | Both; unexplained balance difference |
| Service integration failure/duplicate jobs | Medium / High | Early event infrastructure, fake providers, fault tests, durable dedupe and outbox | Lead; repeated or stuck events |
| Sensitive information leakage | Medium / High | Private storage, least privilege, no real data in dev, safe logs and encryption plan | Lead; any leak triggers stop and response |
| Provider outage or approval delay | Medium / High | Start DNS/provider decision early; retry and show status; keep electronic signing off | Lead; provider unavailable or unverified |
| Single VPS or data loss | Medium / High | Encrypted off-host backups, clean restore, monitoring, documented recovery and rollback | Lead; failed restore blocks launch |
| Owner review/data access delayed | Medium / High | Book one review in advance; work with fictional data in meantime; do not launch without required approval | Asma; no appointment or data authorisation |
| Mobile UX or accessibility defects | Medium / Medium | Review each slice, test small phone and laptop, use accessible shared components | Both; blocked core mobile flow |
| Scope creep | High / Medium | New feature requests tracked separately; no payment gateway/tenant portal/digital inspection additions | Both; new feature request |

## 9. Release gates and handover

Production release is conditional. A date does not override these gates. T42 is the controlled release sequence, and A24 helps reconcile and obtain final acceptance. Reserve the contingency week if any gate fails.

### 9.1 Pre-production gates (must pass before introducing real data)

- [ ] Approved functional documentation, state transitions and critical business rules reconciled; no unresolved required feature behaviour.
- [ ] Current production template wording and use of physical signing approved by landlord; Documenso live signing disabled unless separately legally and technically validated.
- [ ] Applicable privacy, hosting, lawful data processing, retention and access requirements reviewed and recorded; real-data authorisation obtained.
- [ ] All four services isolated; HTTPS, firewall, private DB, protected files, secure secrets, MFA, CSRF, least privilege, rate limits and verified provider callbacks tested.
- [ ] Critical unit/integration/E2E/UAT and API/event contract checks pass; no unresolved critical/high security, integrity or business-blocking defects.
- [ ] Payment/deposit/expense/receipt and historical opening balances reconcile against independent examples; no duplicate obligations or receipts.
- [ ] Responsive and bilingual core workflows verified on mobile and laptop; owner-facing French wording reviewed.
- [ ] Backup strategy chosen, encrypted off-host backup scheduled, clean restore of DBs and document files successfully tested; recovery objectives and retention documented.
- [ ] UptimeRobot, structured logs, failed-job monitoring, log rotation and alert routing verified; rollback and incident procedure documented.
- [ ] Brevo sending configuration and controlled test deliveries verified; real recipient notifications suppressed during import until reviewed.

### 9.2 Controlled launch and acceptance sequence

1. Deploy the release candidate to a private or restricted staging environment with fictional data. Run final checks and demonstrate core workflows.
2. Obtain required owner approvals and confirm authorised data handling. Do not enter real tenant data before these and the pre-production gates pass.
3. Deploy approved version; take a verified backup; enable only approved functionality. Keep external signing disabled and notification sending restricted until reconciliation.
4. Onboard existing tenants, signed historical contracts, opening obligations/payments and deposits through the controlled workflow. Use one reconciled cutover per tenancy; no duplicate obligations or historical emails. Asma checks totals with the Lead using a secure workspace.
5. Enable approved live communications only after verification. Landlord completes login/MFA, apartment/tenant lookup, payment entry, receipt retrieval and dashboard review. Record final acceptance, known nonblocking issues and launch timestamp.
6. Hand over account recovery guidance, short French guide, support contact/process, backup/monitoring responsibilities and approved data-access arrangements. Store credentials and recovery codes securely; never attach them to issues.

If owner data is not available by launch, a fictional-data staging release is not a completed production handover. Record it as a release candidate and replan real onboarding. A launch blocker cannot be waived simply to hit a date.

### 9.3 Deliverable index

| Deliverable | Owner | Expected reference/location (proposed) |
|---|---|---|
| Baseline issue board and source documents | Lead | Public GitHub repository issues must not contain confidential information; README/docs and approved technical contract schemas |
| Reference contracts for eight flats | Asma | Private shared business folder: Contract_A1.docx, Contract_A2.docx, Contract_A3.docx, Contract_A4.docx, Contract_B1.docx, Contract_B2.docx, Contract_B3.docx, Contract_B4.docx and Contract_Review.docx |
| Billing and payment validation | Asma | `Billing_Validation.xlsx` |
| Business data dictionary and samples | Asma | `Business_Data.xlsx` (fictional sample tab) |
| KPI definitions and report examples | Asma | `Financial_KPIs.xlsx` |
| Workflow and usability notes | Asma | `UX_Review.md` or Word document |
| Business scenario results | Asma | `UAT_Checklist.xlsx` |
| Implementation and automated tests | Lead | Service/frontend source, migrations, OpenAPI/event contracts and CI evidence |
| Deployment/runbook and recovery evidence | Lead | `docs/` runbook and private recovery evidence; no secret values |
| Owner approval, training and reconciliation | Both | Restricted acceptance/reconciliation records; no real PII in repository |

## 10. Tracking, changes and maintenance

### 10.1 Lightweight GitHub workflow

Use the project board without confidential information (the repository is public), with columns **Backlog → Ready → In progress → In review → Blocked → Done**. Create one issue per T/A task (and a recurring review checklist or individual R issues). Copy the ID, feature/story, owner, estimate, deadline, dependencies, deliverable and acceptance criteria. Keep Asma's business files in a private shared folder; issue links must not expose tenant information. Use labels `P0`, `P1`, `identity`, `tenancy`, `finance`, `notifications`, `frontend`, `business`, `security`, `blocked` as appropriate. Assign milestones M1–M8. Use approved solo Git workflow main/feature/fix/docs branches, review own changes with CI and no automatic push without approval.

### 10.2 Weekly review template (30 minutes)

- What was delivered and verified this week? Check issue acceptance criteria and attach evidence.
- What are actual hours versus estimated hours? Update remaining effort for incomplete tasks.
- Which decisions or handovers are blocked? Decide who resolves them and by when.
- What are next week's tasks, workload and deadline changes? Move work only with dependency and capacity awareness.
- Are there new security, finance or privacy defects? Raise immediately instead of waiting for the next review.

### 10.3 Requirement change and defect handling

Use a small decision log: ID, request, reason, affected SRS/API/database/roadmap entries, priority, estimated hours, decision owner, status. Discuss a new business rule with Asma and record approval before changing financial/contract behaviour; seek owner input only when essential. Update specs and tests together. New non-MVP features go to a future backlog rather than quietly displacing approved work.

Defects: report issue ID, affected feature, reproduction steps (fictional data), expected/actual result, severity, evidence and owner. **Critical** (data/security/financial corruption or unusable core workflow) and **high** (important functionality broken or material risk) block launch. Fix and retest critical/high defects before production. Medium/low may be deferred only if no required behaviour or safety gate is compromised; record workaround and owner agreement. Asma retests business failures; the Lead adds regression tests.

### 10.4 First-week action list

- [ ] Lead: verify Codex documentation and setup T01–T04; confirm 30-hour baseline and reduced holiday availability.
- [ ] Asma: A01 is cancelled; prepare A02 using three historical contracts and the three supplied reference PDFs in the private workspace. Deadline 16 Dec 2026; completion not verified. No live tenant records in development files.
- [ ] Both: set up private issue board and shared deliverable folder, agree check-in schedule and confirm deadlines.
- [ ] Both: confirm any dates unavailable and rebaseline before making commitments to the landlord.

### 10.5 After launch

Use T43/A25 to stabilise and retest. Then propose a lightweight maintenance routine: review failed jobs/deliveries and monitoring alerts regularly, update dependencies on a planned cadence, check backup success and periodically restore-test, log owner feedback, and schedule nonurgent fixes. Keep electronic signing, broader tenant portal and other excluded features in a separate future backlog. Do not treat this as an agreement to provide ongoing work asynchronously; the team owns execution.

---

**End of roadmap.** This is the central execution baseline, to be updated with actual progress and approved decisions. The project is not complete until mandatory release gates, historical reconciliation and landlord acceptance are evidenced.
