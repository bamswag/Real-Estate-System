# DASSO — Personal Development Checklist

**Version:** 1.0 — proposed execution companion  
**Owner:** Software Engineer & Technical Lead  
**Baseline:** [PROJECT_ROADMAP.md](PROJECT_ROADMAP.md), version 1.0  
**Start:** 14 December 2026 | **Target handover:** 20 March 2027 | **Reserve deadline:** 27 March 2027

## 1. How to use this checklist

- Start each day with section 3; follow the linked parent task and its subtasks in section 4. Tick only verified work. Record actual hours, evidence (commit, CI run, test report or restricted approval reference) and blockers.
- Parent dates, hours, priorities, dependencies and deliverables are copied from the actual roadmap. Subtask hour splits and daily sequencing are proposed planning allocations, not independently validated estimates. Hours include tests and documentation; do not add the verification checklist hours again.
- Source limitation: the roadmap and supplied checklist brief were available; the private Codex repository and its actual README/SRS/architecture/database/API/ADR/schema files could not be identified or inspected. T01 must verify these and reconcile differences before implementation. Requirement family references below are indicative, not verified exact SRS IDs. No repository files were modified and no implementation is verified.
- Follow the four-service architecture, private databases, REST/outbox/inbox, approved stack and business rules in the roadmap. UI/UX starts at T11 and accompanies each frontend slice. No live Documenso, payment gateways, permanent tenant accounts or other excluded scope.
- Work one technical task at a time. If a dependency slips, work on independent tests, mocks, documentation or security; record blocked behaviour and replan jointly. Never invent missing financial or contractual rules.
- Keep evidence private; use fictional data until release gates pass. Do not put tenant PII, secrets, signed agreements or recovery codes in Git/issues.

### Contents

1. [How to use](#1-how-to-use-this-checklist)
2. [Milestones and workload](#2-milestones-and-workload)
3. [Weekly and daily execution](#3-weekly-and-daily-execution)
4. [Feature checklists](#4-feature-checklists)
5. [Asma handovers](#5-asma-handovers)
6. [Security and quality gates](#6-security-and-quality-gates)
7. [Production and handover](#7-production-and-handover)
8. [Risks and tracking](#8-risks-and-tracking)

## 2. Milestones and workload

384 hours through handover (including 14 half-hour reviews); 15.5 additional hours reserved (including R15). Normal capacity 30 h/week, holiday weeks 16 h/week. Sunday off; no work scheduled on 25 Dec or 1 Jan. Confirm availability at kickoff. The baseline is ambitious, not a promise.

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

Each milestone requires its listed tasks, applicable Asma acceptance evidence, passing relevant tests and no unresolved blocking defects. Record sign-off and evidence; dates alone do not close milestones.

| Feature | Technical start | Technical deadline | Hours (excluding reviews) | Status / evidence |
|---|---|---|---:|---|
| [F01 — Project setup and shared planning](#f01) | 14 Dec 2026 | 19 Dec 2026 | 29 | Not started / — |
| [F02 — Account access and internal security](#f02) | 21 Dec 2026 | 24 Dec 2026 | 14 | Not started / — |
| [F03 — Events, background work and audit foundations](#f03) | 28 Dec 2026 | 31 Dec 2026 | 14 | Not started / — |
| [F04 — Property, tenants and rental price history](#f04) | 04 Jan 2027 | 09 Jan 2027 | 22 | Not started / — |
| [F05 — Frontend foundation and property workspace](#f05) | 08 Jan 2027 | 13 Jan 2027 | 16 | Not started / — |
| [F06 — Tenancy lifecycle and contracts](#f06) | 13 Jan 2027 | 23 Jan 2027 | 41 | Not started / — |
| [F07 — Secure physical signing and private documents](#f07) | 22 Jan 2027 | 30 Jan 2027 | 33 | Not started / — |
| [F08 — Billing schedules and financial data](#f08) | 01 Feb 2027 | 06 Feb 2027 | 29 | Not started / — |
| [F09 — Payments, allocations and receipts](#f09) | 09 Feb 2027 | 13 Feb 2027 | 28 | Not started / — |
| [F10 — Security deposits and expenses](#f10) | 16 Feb 2027 | 20 Feb 2027 | 27 | Not started / — |
| [F11 — Notification delivery and reminders](#f11) | 22 Feb 2027 | 27 Feb 2027 | 28 | Not started / — |
| [F12 — Financial reports and dashboard](#f12) | 01 Mar 2027 | 06 Mar 2027 | 27 | Not started / — |
| [F13 — Historical onboarding and full integration](#f13) | 08 Mar 2027 | 13 Mar 2027 | 28 | Not started / — |
| [F14 — Production readiness, deployment and handover](#f14) | 05 Mar 2027 | 20 Mar 2027 | 30 | Not started / — |
| [F15 — Contingency and early support](#f15) | 22 Mar 2027 | 27 Mar 2027 | 15 | Not started / — |
| [F16 — Early release decisions and policy closure](#f16) | 23 Dec 2026 | 01 Mar 2027 | 10 | Not started / — |
| [F17 — Release evidence and maintenance preparation](#f17) | 08 Mar 2027 | 08 Mar 2027 | 1 | Not started / — |

## 3. Weekly and daily execution

Daily entries are sequential work blocks, not simultaneous assignments. Some days require longer blocks (up to eight hours) to preserve the original windows; this is a proposed distribution, not a change to weekly capacity. Same-day Asma handovers must arrive before dependent work. Move blocks within their windows if necessary; do not treat these illustrative dates as new commitments.

### Week 01 — 14 Dec 2026 to 19 Dec 2026

**Objective:** Foundation running, reference contracts handed over. **Hours / capacity:** 29.5/30. **Tasks:** [T01](#t01), [T02](#t02), [T03](#t03), [T04](#t04).

**Asma handovers/reviews:** A01 (15 Dec 2026): Review business documents and assemble shared facts/uncertainty log; A02 (19 Dec 2026): Draft and check expected French contracts for all eight apartments using fictional details.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 14 Dec 2026 | [T01](#t01) (3) → [T02](#t02) (5) | 8 |
| 15 Dec 2026 | [T02](#t02) (5) | 5 |
| 16 Dec 2026 | [T03](#t03) (8) | 8 |
| 17 Dec 2026 | [T03](#t03) (2) | 2 |
| 18 Dec 2026 | [T04](#t04) (6) | 6 |
| 19 Dec 2026 | R01 joint review (0.5) | 0.5 |

- [ ] R01 — 19 Dec 2026: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 02 — 21 Dec 2026 to 24 Dec 2026

**Objective:** Secure browser access and internal service boundary; billing workbook. **Hours / capacity:** 15.5/16. **Tasks:** [T05](#t05), [T06](#t06), [T44](#t44).

**Asma handovers/reviews:** A03 (23 Dec 2026): Validate rental, deposit and communal amounts and payment calendar.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 21 Dec 2026 | [T05](#t05) (6) | 6 |
| 22 Dec 2026 | [T05](#t05) (2) | 2 |
| 23 Dec 2026 | [T06](#t06) (6) | 6 |
| 24 Dec 2026 | [T44](#t44) (1) → R02 joint review (0.5) | 1.5 |

- [ ] R02 — 24 Dec 2026: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 03 — 28 Dec 2026 to 31 Dec 2026

**Objective:** Reliable jobs/events, audit and property data dictionary. **Hours / capacity:** 15.5/16. **Tasks:** [T07](#t07), [T08](#t08), [T45](#t45).

**Asma handovers/reviews:** A04 (30 Dec 2026): Prepare apartment inventory and business data dictionary.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 28 Dec 2026 | [T07](#t07) (6) | 6 |
| 29 Dec 2026 | [T07](#t07) (3) | 3 |
| 30 Dec 2026 | [T08](#t08) (5) → [T45](#t45) (1) | 6 |
| 31 Dec 2026 | R03 joint review (0.5) | 0.5 |

- [ ] R03 — 31 Dec 2026: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 04 — 04 Jan 2027 to 09 Jan 2027

**Objective:** Property/tenant backend, first responsive screens, KPI draft. **Hours / capacity:** 29.5/30. **Tasks:** [T09](#t09), [T10](#t10), [T11](#t11).

**Asma handovers/reviews:** A05 (06 Jan 2027): Prepare fictional tenant, tenancy, payment, deposit and expense records; historical onboarding sample; A06 (09 Jan 2027): Define dashboard metrics and financial report expectations.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 04 Jan 2027 | [T09](#t09) (8) | 8 |
| 05 Jan 2027 | [T09](#t09) (4) | 4 |
| 06 Jan 2027 | [T10](#t10) (8) | 8 |
| 07 Jan 2027 | [T10](#t10) (2) | 2 |
| 08 Jan 2027 | [T11](#t11) (7) | 7 |
| 09 Jan 2027 | R04 joint review (0.5) | 0.5 |

- [ ] R04 — 09 Jan 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 05 — 11 Jan 2027 to 16 Jan 2027

**Objective:** Tenancy lifecycle and property UI; usability review. **Hours / capacity:** 29.5/30. **Tasks:** [T46](#t46), [T12](#t12), [T13](#t13), [T14](#t14).

**Asma handovers/reviews:** A07 (13 Jan 2027): Review French terminology, navigation and property workflow sketches; A26 (13 Jan 2027): Consolidate essential business questions and evidence; A08 (16 Jan 2027): Review property/tenant screens using fictional records.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 11 Jan 2027 | [T46](#t46) (2) → [T12](#t12) (6) | 8 |
| 12 Jan 2027 | [T12](#t12) (3) | 3 |
| 13 Jan 2027 | [T13](#t13) (8) | 8 |
| 14 Jan 2027 | [T13](#t13) (6) | 6 |
| 15 Jan 2027 | Rest / available capacity | 0 |
| 16 Jan 2027 | [T14](#t14) (4) → R05 joint review (0.5) | 4.5 |

- [ ] R05 — 16 Jan 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 06 — 18 Jan 2027 to 23 Jan 2027

**Objective:** Contract generation and preview, PDF validation. **Hours / capacity:** 28.5/30. **Tasks:** [T15](#t15), [T16](#t16), [T17](#t17).

**Asma handovers/reviews:** A10 (20 Jan 2027): Prepare contract/renewal and signing acceptance scenarios; A09 (23 Jan 2027): Compare generated PDFs to reference contracts.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 18 Jan 2027 | [T15](#t15) (8) | 8 |
| 19 Jan 2027 | [T15](#t15) (4) | 4 |
| 20 Jan 2027 | [T16](#t16) (8) | 8 |
| 21 Jan 2027 | [T16](#t16) (3) | 3 |
| 22 Jan 2027 | [T17](#t17) (5) | 5 |
| 23 Jan 2027 | R06 joint review (0.5) | 0.5 |

- [ ] R06 — 23 Jan 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 07 — 25 Jan 2027 to 30 Jan 2027

**Objective:** Physical signing workflow and finance scenarios. **Hours / capacity:** 29.5/30. **Tasks:** [T47](#t47), [T18](#t18), [T19](#t19), [T20](#t20).

**Asma handovers/reviews:** A12 (27 Jan 2027): Prepare finance acceptance scenarios and reconcile pending billing decisions; A11 (30 Jan 2027): Test signing workflow on phone and laptop.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 25 Jan 2027 | [T47](#t47) (1) | 1 |
| 26 Jan 2027 | [T18](#t18) (8) | 8 |
| 27 Jan 2027 | [T18](#t18) (3) → [T19](#t19) (5) | 8 |
| 28 Jan 2027 | [T19](#t19) (6) | 6 |
| 29 Jan 2027 | [T20](#t20) (6) | 6 |
| 30 Jan 2027 | R07 joint review (0.5) | 0.5 |

- [ ] R07 — 30 Jan 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 08 — 01 Feb 2027 to 06 Feb 2027

**Objective:** Billing schedules and obligation UI. **Hours / capacity:** 29.5/30. **Tasks:** [T21](#t21), [T22](#t22), [T23](#t23).

**Asma handovers/reviews:** A14 (03 Feb 2027): Prepare expense and deposit examples, validate category definitions; A13 (06 Feb 2027): Compare billing output to expected workbook.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 01 Feb 2027 | [T21](#t21) (8) | 8 |
| 02 Feb 2027 | [T21](#t21) (4) | 4 |
| 03 Feb 2027 | [T22](#t22) (8) | 8 |
| 04 Feb 2027 | [T23](#t23) (8) | 8 |
| 05 Feb 2027 | [T23](#t23) (1) | 1 |
| 06 Feb 2027 | R08 joint review (0.5) | 0.5 |

- [ ] R08 — 06 Feb 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 09 — 08 Feb 2027 to 13 Feb 2027

**Objective:** Payment ledger, allocation UI and receipt generation. **Hours / capacity:** 29.5/30. **Tasks:** [T48](#t48), [T24](#t24), [T25](#t25), [T26](#t26).

**Asma handovers/reviews:** A28 (10 Feb 2027): Review receipt fields and expected payment reports before implementation; A15 (13 Feb 2027): Validate manual payment scenarios and receipt example.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 08 Feb 2027 | [T48](#t48) (1) | 1 |
| 09 Feb 2027 | [T24](#t24) (8) | 8 |
| 10 Feb 2027 | [T24](#t24) (4) → [T25](#t25) (4) | 8 |
| 11 Feb 2027 | [T25](#t25) (6) | 6 |
| 12 Feb 2027 | [T26](#t26) (6) | 6 |
| 13 Feb 2027 | R09 joint review (0.5) | 0.5 |

- [ ] R09 — 13 Feb 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 10 — 15 Feb 2027 to 20 Feb 2027

**Objective:** Deposits, expenses and receipt access. **Hours / capacity:** 29.5/30. **Tasks:** [T49](#t49), [T27](#t27), [T28](#t28), [T29](#t29).

**Asma handovers/reviews:** A29 (17 Feb 2027): Prepare actual-versus-budget and apartment report examples; A16 (20 Feb 2027): Check deposit and expense examples against application.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 15 Feb 2027 | [T49](#t49) (2) | 2 |
| 16 Feb 2027 | [T27](#t27) (8) | 8 |
| 17 Feb 2027 | [T27](#t27) (2) → [T28](#t28) (6) | 8 |
| 18 Feb 2027 | [T28](#t28) (4) | 4 |
| 19 Feb 2027 | [T29](#t29) (7) | 7 |
| 20 Feb 2027 | R10 joint review (0.5) | 0.5 |

- [ ] R10 — 20 Feb 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 11 — 22 Feb 2027 to 27 Feb 2027

**Objective:** End-to-end notifications and reminder rules. **Hours / capacity:** 29.5/30. **Tasks:** [T30](#t30), [T50](#t50), [T31](#t31), [T32](#t32).

**Asma handovers/reviews:** A17 (24 Feb 2027): Review email and receipt wording, propose communal reminder intervals; A18 (27 Feb 2027): Test invitation, receipt and reminder emails.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 22 Feb 2027 | [T30](#t30) (8) | 8 |
| 23 Feb 2027 | [T30](#t30) (3) | 3 |
| 24 Feb 2027 | [T50](#t50) (1) → [T31](#t31) (7) | 8 |
| 25 Feb 2027 | [T31](#t31) (2) | 2 |
| 26 Feb 2027 | [T32](#t32) (8) | 8 |
| 27 Feb 2027 | R11 joint review (0.5) | 0.5 |

- [ ] R11 — 27 Feb 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 12 — 01 Mar 2027 to 06 Mar 2027

**Objective:** Dashboard and reports reconciled. **Hours / capacity:** 29.5/30. **Tasks:** [T51](#t51), [T33](#t33), [T34](#t34), [T38](#t38).

**Asma handovers/reviews:** A30 (03 Mar 2027): Consolidate essential landlord approval pack; A19 (06 Mar 2027): Reconcile dashboard and reports against sample workbook.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 01 Mar 2027 | [T51](#t51) (1) → [T33](#t33) (7) | 8 |
| 02 Mar 2027 | [T33](#t33) (5) | 5 |
| 03 Mar 2027 | [T34](#t34) (8) | 8 |
| 04 Mar 2027 | [T34](#t34) (7) | 7 |
| 05 Mar 2027 | [T38](#t38) (1) | 1 |
| 06 Mar 2027 | R12 joint review (0.5) | 0.5 |

- [ ] R12 — 06 Mar 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 13 — 08 Mar 2027 to 13 Mar 2027

**Objective:** Historical onboarding and integrated release candidate. **Hours / capacity:** 29.5/30. **Tasks:** [T52](#t52), [T35](#t35), [T36](#t36), [T37](#t37).

**Asma handovers/reviews:** A20 (10 Mar 2027): Prepare consolidated UAT checklist and historical reconciliation workbook; A21 (13 Mar 2027): Validate historical onboarding and integrated business workflows.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 08 Mar 2027 | [T52](#t52) (1) → [T35](#t35) (7) | 8 |
| 09 Mar 2027 | [T35](#t35) (4) | 4 |
| 10 Mar 2027 | [T36](#t36) (7) | 7 |
| 11 Mar 2027 | [T37](#t37) (8) | 8 |
| 12 Mar 2027 | [T37](#t37) (2) | 2 |
| 13 Mar 2027 | R13 joint review (0.5) | 0.5 |

- [ ] R13 — 13 Mar 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 14 — 15 Mar 2027 to 20 Mar 2027

**Objective:** Production gates, controlled launch and handover. **Hours / capacity:** 29.5/30. **Tasks:** [T39](#t39), [T40](#t40), [T41](#t41), [T42](#t42).

**Asma handovers/reviews:** A22 (17 Mar 2027): Prepare simple French user guide and final onboarding checklist; A23 (18 Mar 2027): Coordinate final landlord review and essential approvals; A24 (20 Mar 2027): Support controlled onboarding and handover.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 15 Mar 2027 | [T39](#t39) (8) | 8 |
| 16 Mar 2027 | [T40](#t40) (8) | 8 |
| 17 Mar 2027 | [T41](#t41) (8) | 8 |
| 18 Mar 2027 | [T41](#t41) (1) | 1 |
| 19 Mar 2027 | [T42](#t42) (4) | 4 |
| 20 Mar 2027 | R14 joint review (0.5) | 0.5 |

- [ ] R14 — 20 Mar 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

### Week 15 — 22 Mar 2027 to 27 Mar 2027

**Objective:** Contingency / stabilisation. **Hours / capacity:** 15.5/30. **Tasks:** [T43](#t43).

**Asma handovers/reviews:** A25 (27 Mar 2027): Reserved business retest / early feedback.

| Date | Sequential work blocks (hours) | Total |
|---|---|---:|
| 22 Mar 2027 | [T43](#t43) (8) | 8 |
| 23 Mar 2027 | [T43](#t43) (7) | 7 |
| 24 Mar 2027 | Rest / available capacity | 0 |
| 25 Mar 2027 | Rest / available capacity | 0 |
| 26 Mar 2027 | Rest / available capacity | 0 |
| 27 Mar 2027 | R15 joint review (0.5) | 0.5 |

- [ ] R15 — 27 Mar 2027: 30-minute joint review; confirm completed evidence, actual hours, handovers, blockers and next week.
- [ ] Confirm weekly outcome and update task board; do not close incomplete tasks.

## 4. Feature checklists

All parent tasks are owned by the Technical Lead. All statuses are initially **Not started / unverified**. Subtask estimates are inclusive of relevant tests and documentation, with quarter-hour rounding; they sum to their parent budget but are not validated productivity estimates. For each task record evidence and actual hours.

<a id="f01"></a>
### F01 — Project setup and shared planning

**User story / purpose:** Engineering enabler: establish a repeatable development environment and a shared source of truth.

**Phase:** P1 — Foundation and security  
**Components:** All  
**Indicative SRS families:** NFR-MAIN, NFR-SEC  
**Technical window:** 14 Dec 2026 – 19 Dec 2026; **29 h**.  
**External dependencies:** None.  
**Business inputs/reviews:** A01, A02.

<a id="t01"></a>
#### T01 — Check existing repository and approved documents; reconcile gaps

**Priority:** P0 | **Start:** 14 Dec 2026 | **Deadline:** 14 Dec 2026 | **Budget:** 3 h  
**Dependencies:** None  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T01.01 — Inventory README, SRS, architecture, ADR, database, API, OpenAPI and event files. (0.75 h)
- [ ] T01.02 — Compare each against approved roadmap and record missing or contradictory requirements. (0.75 h)
- [ ] T01.03 — Record repository baseline and check for committed secrets or real tenant information. (0.75 h)
- [ ] T01.04 — Create a prioritised gap register with owners and evidence links. (0.75 h)

**Deliverable and acceptance:** Versioned baseline and issue list; SRS, architecture, database and API contracts agree or gaps are tracked.

- [ ] T01 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t02"></a>
#### T02 — Scaffold four Django services, React shell and Compose environment

**Priority:** P0 | **Start:** 14 Dec 2026 | **Deadline:** 16 Dec 2026 | **Budget:** 10 h  
**Dependencies:** T01  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T02.01 — Create four independent Django project directories and Python 3.13 uv lockfiles. (2 h)
- [ ] T02.02 — Configure Django 5.2 LTS and DRF per service with separate settings. (2 h)
- [ ] T02.03 — Create Vite React TypeScript shell with Node 24 and npm lockfile. (2 h)
- [ ] T02.04 — Create service Dockerfiles and Compose development configuration. (2 h)
- [ ] T02.05 — Smoke-test each service and frontend independently without detailed UI design. (2 h)

**Deliverable and acceptance:** Each service starts independently with Python 3.13, Django 5.2, locked dependencies and Node 24 frontend; no detailed UI design yet.

- [ ] T02 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t03"></a>
#### T03 — Set up PostgreSQL, per-service roles, private networks, Caddy dev routing and environment secrets

**Priority:** P0 | **Start:** 16 Dec 2026 | **Deadline:** 18 Dec 2026 | **Budget:** 10 h  
**Dependencies:** T02  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T03.01 — Configure PostgreSQL 17 databases and distinct least-privilege roles. (2 h)
- [ ] T03.02 — Revoke cross-database access and public network exposure. (2 h)
- [ ] T03.03 — Set environment examples and secret injection without committing credentials. (2 h)
- [ ] T03.04 — Configure private Compose networks and Caddy explicit development routes. (2 h)
- [ ] T03.05 — Test allowed connections, denied cross-database access and persistence after restart. (2 h)

**Deliverable and acceptance:** Four isolated databases; negative cross-database access test passes; local services reachable only through intended routes.

- [ ] T03 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t04"></a>
#### T04 — Set up GitHub Actions, lint, test and schema checks; issue board

**Priority:** P0 | **Start:** 18 Dec 2026 | **Deadline:** 19 Dec 2026 | **Budget:** 6 h  
**Dependencies:** T03  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T04.01 — Configure Ruff, ESLint and Prettier. (1.25 h)
- [ ] T04.02 — Set up pytest, pytest-django, Factory Boy, Vitest, React Testing Library and Playwright harnesses. (1.25 h)
- [ ] T04.03 — Add GitHub Actions service-specific tests and schema validation. (1.25 h)
- [ ] T04.04 — Add secret/dependency checks and private issue board with roadmap IDs. (1.25 h)
- [ ] T04.05 — Run CI and record baseline results. (1 h)

**Deliverable and acceptance:** CI runs relevant service tests and OpenAPI/event validation; no secrets or real tenant data committed; issue IDs match roadmap.

- [ ] T04 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F01 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F01 accepted (evidence: —).

<a id="f02"></a>
### F02 — Account access and internal security

**User story / purpose:** US-02: As a landlord, I want secure login and account recovery, so that only authorised people can manage my property.

**Phase:** P1 — Foundation and security  
**Components:** Identity/Gateway  
**Indicative SRS families:** FR-AUTH, NFR-SEC  
**Technical window:** 21 Dec 2026 – 24 Dec 2026; **14 h**.  
**External dependencies:** T04.  
**Business inputs/reviews:** A03.

<a id="t05"></a>
#### T05 — Implement custom user, Allauth Headless login/logout, sessions, Argon2id, password recovery and MFA

**Priority:** P0 | **Start:** 21 Dec 2026 | **Deadline:** 23 Dec 2026 | **Budget:** 8 h  
**Dependencies:** T04  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T05.01 — Create custom user before initial migrations and configure normalised unique email. (1.5 h)
- [ ] T05.02 — Verify installed Allauth Headless browser API against native schema. (1.5 h)
- [ ] T05.03 — Configure Argon2id, database sessions and restricted signup. (1.25 h)
- [ ] T05.04 — Configure login/logout, password recovery and email verification as applicable. (1.25 h)
- [ ] T05.05 — Configure TOTP, recovery codes and login rate limiting. (1.25 h)
- [ ] T05.06 — Test invalid login, MFA, recovery, reset and logout/session invalidation. (1.25 h)

**Deliverable and acceptance:** Native installed-version routes verified; no public registration; login, TOTP, recovery codes, rate limiting and session invalidation tested.

- [ ] T05 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t06"></a>
#### T06 — Implement gateway routing, CSRF, service identity and permission checks

**Priority:** P0 | **Start:** 23 Dec 2026 | **Deadline:** 24 Dec 2026 | **Budget:** 6 h  
**Dependencies:** T05  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T06.01 — Define gateway allowlist for public API, auth, tenant and webhook routes. (1.25 h)
- [ ] T06.02 — Implement CSRF validation and secure same-origin cookies. (1.25 h)
- [ ] T06.03 — Issue short-lived scoped internal credentials and validate issuer/audience/expiry/signature downstream. (1.25 h)
- [ ] T06.04 — Strip client-supplied identity headers and enforce service/object permissions. (1.25 h)
- [ ] T06.05 — Test forged credentials, CSRF rejection, internal route isolation and rate limits. (1 h)

**Deliverable and acceptance:** Explicit route allowlist; untrusted headers stripped; scoped signed credentials validated; no browser JWTs; denied requests tested.

- [ ] T06 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F02 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F02 accepted (evidence: —).

<a id="f03"></a>
### F03 — Events, background work and audit foundations

**User story / purpose:** Engineering enabler: reliable cross-service communication, traceability and safe retries.

**Phase:** P1 — Foundation and security  
**Components:** All  
**Indicative SRS families:** FR-AUD, NFR-REL, NFR-MON  
**Technical window:** 28 Dec 2026 – 31 Dec 2026; **14 h**.  
**External dependencies:** T06.  
**Business inputs/reviews:** A04.

<a id="t07"></a>
#### T07 — Implement outbox, inbox, per-consumer delivery, idempotency and job processing foundations

**Priority:** P0 | **Start:** 28 Dec 2026 | **Deadline:** 30 Dec 2026 | **Budget:** 9 h  
**Dependencies:** T06  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T07.01 — Create local outbox, delivery and inbox models with uniqueness constraints. (1.5 h)
- [ ] T07.02 — Implement atomic business event recording and durable consumer dedupe. (1.5 h)
- [ ] T07.03 — Implement management-command dispatch with per-consumer acknowledgement, lease and bounded retry. (1.5 h)
- [ ] T07.04 — Implement scoped idempotency keys and request fingerprints. (1.5 h)
- [ ] T07.05 — Add job scheduling and controlled replay with failed-job visibility. (1.5 h)
- [ ] T07.06 — Test duplicates, crashes, concurrent workers, stale events and retry exhaustion. (1.5 h)

**Deliverable and acceptance:** Durable events and jobs with leases, retry limits, dedupe and replay; duplicate and failure tests pass.

- [ ] T07 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t08"></a>
#### T08 — Set up audit logging, correlation IDs, redaction, health endpoints and protected job polling

**Priority:** P0 | **Start:** 30 Dec 2026 | **Deadline:** 31 Dec 2026 | **Budget:** 5 h  
**Dependencies:** T07  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T08.01 — Add structured redacted logs and cross-service correlation IDs. (1 h)
- [ ] T08.02 — Create restricted audit records and actor references. (1 h)
- [ ] T08.03 — Implement safe liveness/readiness endpoints. (1 h)
- [ ] T08.04 — Expose authorised service-qualified job polling and safe failure results. (1 h)
- [ ] T08.05 — Test correlation, no PII/token leakage, job access isolation and unavailable dependencies. (1 h)

**Deliverable and acceptance:** Trace request across services; secret/identity data absent from logs; service-qualified job status and safe health checks tested; audit collection restricted.

- [ ] T08 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F03 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F03 accepted (evidence: —).

<a id="f04"></a>
### F04 — Property, tenants and rental price history

**User story / purpose:** US-04: As a landlord, I want to view apartments and register tenants, so that I can manage occupancy accurately.

**Phase:** P2 — Tenancy and first frontend features  
**Components:** Tenancy  
**Indicative SRS families:** FR-PROP, FR-TEN  
**Technical window:** 04 Jan 2027 – 09 Jan 2027; **22 h**.  
**External dependencies:** A04, T08.  
**Business inputs/reviews:** A04, A05, A06.

<a id="t09"></a>
#### T09 — Implement tenancy database models, apartment/facility APIs and controlled seed data

**Priority:** P0 | **Start:** 04 Jan 2027 | **Deadline:** 06 Jan 2027 | **Budget:** 12 h  
**Dependencies:** T08, A04  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T09.01 — Review A04 and reconcile eight apartment descriptions without inventing fields. (2 h)
- [ ] T09.02 — Create property, apartment, equipment, facility and rent price models/migrations. (2 h)
- [ ] T09.03 — Enforce unique references and nonoverlapping effective price ranges. (2 h)
- [ ] T09.04 — Create controlled seed command for eight units with approved prices. (2 h)
- [ ] T09.05 — Implement property/apartment/facility and price history APIs. (2 h)
- [ ] T09.06 — Test seed idempotency, effective prices, permission and date constraints. (2 h)

**Deliverable and acceptance:** Eight apartment records match approved prices and inventory; price history and non-overlap constraints tested.

- [ ] T09 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t10"></a>
#### T10 — Implement tenant CRUD, search, archive/restore, permissions and sensitive data handling

**Priority:** P0 | **Start:** 06 Jan 2027 | **Deadline:** 09 Jan 2027 | **Budget:** 10 h  
**Dependencies:** T09  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T10.01 — Create tenant model with approved contact and identity fields and archival metadata. (1.75 h)
- [ ] T10.02 — Apply agreed sensitive-field encryption and key management. (1.75 h)
- [ ] T10.03 — Implement create/detail/update/list/search and archive/restore serializers and endpoints. (1.75 h)
- [ ] T10.04 — Exclude sensitive identity data from routine lists and logs. (1.75 h)
- [ ] T10.05 — Enforce permissions and preserve history on archive. (1.5 h)
- [ ] T10.06 — Test validation, shared emails, protected fields and archival behaviour. (1.5 h)

**Deliverable and acceptance:** Tenant fields including email supported; no permanent tenant accounts; identity numbers protected and excluded from routine list/log responses; archival keeps history.

- [ ] T10 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F04 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F04 accepted (evidence: —).

<a id="f05"></a>
### F05 — Frontend foundation and property workspace

**User story / purpose:** US-05: As a landlord, I want a clear interface on my phone and laptop, so that I can manage records anywhere.

**Phase:** P2 — Tenancy and first frontend features  
**Components:** React + Identity/Tenancy  
**Indicative SRS families:** FR-AUTH, FR-PROP, FR-TEN, FR-I18N, NFR-USE  
**Technical window:** 08 Jan 2027 – 13 Jan 2027; **16 h**.  
**External dependencies:** T06, T08, T10.  
**Business inputs/reviews:** A07, A08.

<a id="t11"></a>
#### T11 — Start frontend design: layout, navigation, typography, accessible components, French default and English switch

**Priority:** P0 | **Start:** 08 Jan 2027 | **Deadline:** 09 Jan 2027 | **Budget:** 7 h  
**Dependencies:** T06, T08  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T11.01 — Design navigation, layout, typography and colour tokens just before building. (1.5 h)
- [ ] T11.02 — Set up Tailwind/shadcn, React Router, TanStack Query, forms and schema types. (1.5 h)
- [ ] T11.03 — Configure French default, English switch and translated error display. (1.5 h)
- [ ] T11.04 — Build login, MFA, recovery and protected route screens using native auth. (1.25 h)
- [ ] T11.05 — Verify keyboard/focus, loading/errors and mobile/laptop layout. (1.25 h)

**Deliverable and acceptance:** Responsive design tokens and navigation plus login/MFA screens connected to real auth; keyboard, focus and error states tested.

- [ ] T11 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t12"></a>
#### T12 — Design and build apartment and tenant list/detail/form screens

**Priority:** P0 | **Start:** 11 Jan 2027 | **Deadline:** 13 Jan 2027 | **Budget:** 9 h  
**Dependencies:** T10, T11  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T12.01 — Sketch apartment and tenant list/detail/edit workflows. (1.5 h)
- [ ] T12.02 — Build responsive apartment cards/table, filters and price history controls. (1.5 h)
- [ ] T12.03 — Build tenant create/edit/search/archive/restore screens with field validation. (1.5 h)
- [ ] T12.04 — Connect actual APIs and protect sensitive identity display. (1.5 h)
- [ ] T12.05 — Test loading/empty/error states, French/English, touch/keyboard and mobile/laptop. (1.5 h)
- [ ] T12.06 — Hand off screens to A08 and record A07 feedback. (1.5 h)

**Deliverable and acceptance:** Real APIs, search, validation, archive, responsive tables/cards and permission-safe display; tested at 360px and laptop width.

- [ ] T12 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F05 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F05 accepted (evidence: —).

<a id="f06"></a>
### F06 — Tenancy lifecycle and contracts

**User story / purpose:** US-06: As a landlord, I want to generate accurate agreements and manage renewals, so that the contractual record remains correct.

**Phase:** P2 — Tenancy and first frontend features  
**Components:** Tenancy + Finance interface  
**Indicative SRS families:** FR-CON, FR-TEN, FR-PROP  
**Technical window:** 13 Jan 2027 – 23 Jan 2027; **41 h**.  
**External dependencies:** A02, A03, T10, T44, T46.  
**Business inputs/reviews:** A02, A03, A09, A10.

<a id="t13"></a>
#### T13 — Implement tenancy, terms, availability, occupancy commitments and lifecycle APIs

**Priority:** P0 | **Start:** 13 Jan 2027 | **Deadline:** 16 Jan 2027 | **Budget:** 14 h  
**Dependencies:** T10, A02, A03, T44, T46  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T13.01 — Review A02/A03 and T44/T46 decision evidence. (2.5 h)
- [ ] T13.02 — Create tenancy and term models with half-open date ranges and one primary tenant. (2.5 h)
- [ ] T13.03 — Implement availability and committed occupancy exclusion constraints. (2.25 h)
- [ ] T13.04 — Implement create, activate, renew, cancel, notice, terminate and close actions with permitted transitions. (2.25 h)
- [ ] T13.05 — Preserve original tenancy UUID and historical terms without automatic legal action. (2.25 h)
- [ ] T13.06 — Test concurrent conflicts, annual renewal, notice dates and pending finance checks. (2.25 h)

**Deliverable and acceptance:** Concurrent overlapping commitments rejected; renewals preserve tenancy UUID; notice/closure dates and historical terms preserved; no automated eviction.

- [ ] T13 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t14"></a>
#### T14 — Set up versioned templates, draft contracts and document metadata

**Priority:** P0 | **Start:** 16 Jan 2027 | **Deadline:** 16 Jan 2027 | **Budget:** 4 h  
**Dependencies:** T13, A02  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T14.01 — Create versioned template, contract, snapshot and document metadata models. (1 h)
- [ ] T14.02 — Bind draft contract to existing tenancy/term and template version. (0.75 h)
- [ ] T14.03 — Implement template upload/approval/archive and draft version rules. (0.75 h)
- [ ] T14.04 — Freeze approved contractual snapshots and protect historical documents. (0.75 h)
- [ ] T14.05 — Test uniqueness, draft edits and version approval permissions. (0.75 h)

**Deliverable and acceptance:** Approved version snapshots and private storage ownership defined; old signed contracts unchanged.

- [ ] T14 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t15"></a>
#### T15 — Implement docxtpl, LibreOffice conversion, French monetary wording, preview and approval jobs

**Priority:** P0 | **Start:** 18 Jan 2027 | **Deadline:** 20 Jan 2027 | **Budget:** 12 h  
**Dependencies:** T14  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T15.01 — Prepare docxtpl templates using A02 fictional references and approved inputs. (2 h)
- [ ] T15.02 — Calculate rent/deposit/communal amounts server-side and French amount words. (2 h)
- [ ] T15.03 — Configure LibreOffice headless PDF conversion and private generated-file storage. (2 h)
- [ ] T15.04 — Implement generation job, status polling, preview and exact-version approval. (2 h)
- [ ] T15.05 — Publish contract approval event atomically and test retries/failures. (2 h)
- [ ] T15.06 — Generate eight outputs and hand them to A09 for comparison. (2 h)

**Deliverable and acceptance:** Eight reference PDFs generated; approval binds exact version; polling, retries and failures tested; only approved templates used for final use.

- [ ] T15 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t16"></a>
#### T16 — Design/build contract creation, preview, approval and lifecycle screens

**Priority:** P0 | **Start:** 20 Jan 2027 | **Deadline:** 23 Jan 2027 | **Budget:** 11 h  
**Dependencies:** T15  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T16.01 — Sketch contract create/preview/approve and tenancy lifecycle screens. (2 h)
- [ ] T16.02 — Build tenant/apartment selection and date forms with server-calculated terms. (2 h)
- [ ] T16.03 — Add PDF preview, version history, polling and approval feedback. (1.75 h)
- [ ] T16.04 — Build renewal, cancellation, notice and closure controls with explicit confirmations. (1.75 h)
- [ ] T16.05 — Test French/English, keyboard/mobile layout and failure states. (1.75 h)
- [ ] T16.06 — Log business review defects and avoid unapproved template use. (1.75 h)

**Deliverable and acceptance:** Landlord can create, review, renew and record notices with clear statuses; mobile forms and job polling work.

- [ ] T16 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F06 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F06 accepted (evidence: —).

<a id="f07"></a>
### F07 — Secure physical signing and private documents

**User story / purpose:** US-07a: As a tenant, I want to download, sign and upload my agreement without an account, so that I can complete signing easily. US-07b: As a landlord, I want to verify and archive signed pages, so that I retain the correct agreement.

**Phase:** P2 — Tenancy and first frontend features  
**Components:** Tenancy + React  
**Indicative SRS families:** FR-SIGN, FR-DOC, NFR-SEC  
**Technical window:** 22 Jan 2027 – 30 Jan 2027; **33 h**.  
**External dependencies:** A10, T08, T15, T16, T47.  
**Business inputs/reviews:** A10, A11, A12.

<a id="t17"></a>
#### T17 — Implement reusable private file validation and authorised download controls

**Priority:** P0 | **Start:** 22 Jan 2027 | **Deadline:** 23 Jan 2027 | **Budget:** 5 h  
**Dependencies:** T15  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T17.01 — Create service-owned private volume/storage abstraction and document metadata. (1 h)
- [ ] T17.02 — Validate content signatures, MIME, permitted size and safe filenames. (1 h)
- [ ] T17.03 — Prevent traversal and unauthorised document downloads. (1 h)
- [ ] T17.04 — Compute SHA-256 and set confidential download/cache headers. (1 h)
- [ ] T17.05 — Test malicious/oversized files, cross-object access and storage persistence. (1 h)

**Deliverable and acceptance:** Private persistent storage; MIME/signature/size validation, safe filenames, path traversal tests and file integrity hashes.

- [ ] T17 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t18"></a>
#### T18 — Implement signing requests, seven-day scoped links, restricted access exchange, upload and verification APIs

**Priority:** P0 | **Start:** 26 Jan 2027 | **Deadline:** 27 Jan 2027 | **Budget:** 11 h  
**Dependencies:** T17, T08, T47, A10  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T18.01 — Create signing requests, participants, hashed tokens and verification records. (2 h)
- [ ] T18.02 — Implement seven-day expiring/revocable scoped link exchange with scanner-safe GET. (2 h)
- [ ] T18.03 — Implement PDF/JPEG/PNG upload limit of 20 MB consistently. (1.75 h)
- [ ] T18.04 — Bind uploads to exact approved version and support rejection/resubmission. (1.75 h)
- [ ] T18.05 — Record landlord signature separately and require complete execution evidence. (1.75 h)
- [ ] T18.06 — Test expired/revoked/wrong tokens, duplicate submission and cross-contract denial. (1.75 h)

**Deliverable and acceptance:** PDF/JPEG/PNG ≤20 MB; tokens hashed, revoked/expired/replaced correctly; scanner-safe GET; landlord signature completion and version binding; no automatic execution from upload.

- [ ] T18 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t19"></a>
#### T19 — Design/build tenant mobile signing page and landlord review/archive screens

**Priority:** P0 | **Start:** 27 Jan 2027 | **Deadline:** 29 Jan 2027 | **Budget:** 11 h  
**Dependencies:** T18, T16  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T19.01 — Design mobile tenant link landing, contract download and scan upload screens. (2 h)
- [ ] T19.02 — Implement restricted access exchange and safe expiry/reissue guidance. (2 h)
- [ ] T19.03 — Build landlord signing status, reject/verify, own signature and archive controls. (1.75 h)
- [ ] T19.04 — Show upload progress, validation and failure states without leaking credentials. (1.75 h)
- [ ] T19.05 — Test phone/laptop, touch/keyboard, rejection/resubmission and privacy. (1.75 h)
- [ ] T19.06 — Hand off to A11 for business review. (1.75 h)

**Deliverable and acceptance:** Tenant can download/upload without account; rejected pages can be resubmitted; signed agreement and evidence retained; no cross-contract access.

- [ ] T19 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t20"></a>
#### T20 — Integrate signing event and development-only Documenso adapter

**Priority:** P0 | **Start:** 29 Jan 2027 | **Deadline:** 30 Jan 2027 | **Budget:** 6 h  
**Dependencies:** T19  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T20.01 — Publish signing requested/completed events with minimal data and protected credential delivery. (1.25 h)
- [ ] T20.02 — Define development-only Documenso adapter and provider interface. (1.25 h)
- [ ] T20.03 — Use fake provider and fictional sandbox where supported. (1.25 h)
- [ ] T20.04 — Verify callback mechanism where available and keep unverified callbacks disabled. (1.25 h)
- [ ] T20.05 — Test production feature flag prevents live electronic signing and physical route remains independent. (1 h)

**Deliverable and acceptance:** Test signing event with fake provider and fictional electronic-signing sandbox where supported; disabled for live use, webhook verification pending if unavailable; physical route independent.

- [ ] T20 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F07 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F07 accepted (evidence: —).

<a id="f08"></a>
### F08 — Billing schedules and financial data

**User story / purpose:** US-08: As a landlord, I want rent, communal charges and deposits scheduled accurately, so that I know what each tenant owes.

**Phase:** P3 — Finance and communications  
**Components:** Finance  
**Indicative SRS families:** FR-BILL, FR-CON  
**Technical window:** 01 Feb 2027 – 06 Feb 2027; **29 h**.  
**External dependencies:** A12, T08, T13, T44, T46.  
**Business inputs/reviews:** A12, A13, A14.

<a id="t21"></a>
#### T21 — Implement finance models, tenancy projections, billing schedules and obligation generation

**Priority:** P0 | **Start:** 01 Feb 2027 | **Deadline:** 03 Feb 2027 | **Budget:** 12 h  
**Dependencies:** T13, T08, A12, T44, T46  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T21.01 — Create finance projections, schedules, obligation and adjustment models/migrations. (2 h)
- [ ] T21.02 — Store exact integer XAF and separate billing/due/coverage dates. (2 h)
- [ ] T21.03 — Implement six-month initial rent, quarterly and deposit rules plus separate communal schedule. (2 h)
- [ ] T21.04 — Implement full first/final partial charges and same-tenancy renewal dedupe. (2 h)
- [ ] T21.05 — Block unresolved date/turnover cases until T44 decisions. (2 h)
- [ ] T21.06 — Test B2 dates, all eight amounts, uniqueness and concurrent generation. (2 h)

**Deliverable and acceptance:** Initial six months, quarterly bill 1st due 5th, deposit x2 base and monthly fees; full initial/final partial fees; unique generation, date and concurrency tests.

- [ ] T21 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t22"></a>
#### T22 — Connect contract approval/cancellation, activation and renewal events to finance

**Priority:** P0 | **Start:** 03 Feb 2027 | **Deadline:** 04 Feb 2027 | **Budget:** 8 h  
**Dependencies:** T21  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T22.01 — Consume contract approval and create initial obligations idempotently. (1.5 h)
- [ ] T22.02 — Publish setup acknowledgement and expose settlement summary for tenancy activation. (1.5 h)
- [ ] T22.03 — Consume activation/renewal with no repeated upfront rent/deposit. (1.25 h)
- [ ] T22.04 — Handle cancellation via approved adjustments/refunds rather than deletion. (1.25 h)
- [ ] T22.05 — Implement durable workflow states and missing/out-of-order prerequisite handling. (1.25 h)
- [ ] T22.06 — Test event replay, finance outage and recovery. (1.25 h)

**Deliverable and acceptance:** Initial obligations ready at signing; duplicates and out-of-order handled; explicit workflow state and financial failure retry; cancellation uses adjustments.

- [ ] T22 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t23"></a>
#### T23 — Design/build obligation lists, schedule and outstanding balance screens

**Priority:** P0 | **Start:** 04 Feb 2027 | **Deadline:** 06 Feb 2027 | **Budget:** 9 h  
**Dependencies:** T22  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T23.01 — Design obligation list, schedule and outstanding balances screens. (1.5 h)
- [ ] T23.02 — Connect finance APIs and add filters for due dates/category/tenancy. (1.5 h)
- [ ] T23.03 — Show settlement and timing independently, with coverage dates labelled. (1.5 h)
- [ ] T23.04 — Add accessible responsive table/cards and French/English labels. (1.5 h)
- [ ] T23.05 — Test partial overdue, zero balance, loading and unavailable states. (1.5 h)
- [ ] T23.06 — Hand off reconciled output to A13. (1.5 h)

**Deliverable and acceptance:** Separate due/coverage dates and timing/settlement states; filters and current balances work on phone/laptop.

- [ ] T23 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F08 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F08 accepted (evidence: —).

<a id="f09"></a>
### F09 — Payments, allocations and receipts

**User story / purpose:** US-09a: As a landlord, I want to record payments and choose allocations, so that balances remain correct. US-09b: As a tenant, I want a receipt for my payment, so that I have proof.

**Phase:** P3 — Finance and communications  
**Components:** Finance + React  
**Indicative SRS families:** FR-PAY, FR-REC  
**Technical window:** 09 Feb 2027 – 13 Feb 2027; **28 h**.  
**External dependencies:** A12, A28, T17, T21, T22, T23, T48.  
**Business inputs/reviews:** A12, A15, A28.

<a id="t24"></a>
#### T24 — Implement payment recording, atomic confirmation, allocations, unallocated credit and reversals

**Priority:** P0 | **Start:** 09 Feb 2027 | **Deadline:** 10 Feb 2027 | **Budget:** 12 h  
**Dependencies:** T21, T22, A12, T48  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T24.01 — Create payment, allocation, reversal and payment method models. (1.75 h)
- [ ] T24.02 — Implement draft payment entry with actual date and external reference. (1.75 h)
- [ ] T24.03 — Confirm payment and selected allocations atomically with ordered row locks. (1.75 h)
- [ ] T24.04 — Enforce same-tenancy and available-credit/obligation limits, leave overpayments unallocated. (1.75 h)
- [ ] T24.05 — Implement audited payment/allocation reversals and deposit consistency. (1.75 h)
- [ ] T24.06 — Record outbox event in same transaction and enforce idempotency. (1.75 h)
- [ ] T24.07 — Test split payment, replay, concurrent overspend and reversal limits. (1.5 h)

**Deliverable and acceptance:** Manual allocation; duplicate requests and concurrent allocations cannot overspend; local transaction and outbox tested; no online collection.

- [ ] T24 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t25"></a>
#### T25 — Design/build payment entry, allocation and correction UI

**Priority:** P0 | **Start:** 10 Feb 2027 | **Deadline:** 12 Feb 2027 | **Budget:** 10 h  
**Dependencies:** T24, T23  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T25.01 — Design payment entry and allocation preview workflow. (1.75 h)
- [ ] T25.02 — Build payment form, manual obligation selection and available-credit display. (1.75 h)
- [ ] T25.03 — Show remaining balances and confirmation summary, protect duplicate submissions. (1.75 h)
- [ ] T25.04 — Build payment history and audited correction/reversal controls. (1.75 h)
- [ ] T25.05 — Test mobile forms, keyboard, French/English and invalid allocations. (1.5 h)
- [ ] T25.06 — Hand off examples to A15. (1.5 h)

**Deliverable and acceptance:** Preview allocation and balances; reasons for reversals; duplicate click protected; responsive and clearly labelled.

- [ ] T25 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t26"></a>
#### T26 — Implement receipt PDF job, numbering, snapshots and corrections

**Priority:** P0 | **Start:** 12 Feb 2027 | **Deadline:** 13 Feb 2027 | **Budget:** 6 h  
**Dependencies:** T24, T17, A28  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T26.01 — Review A28 receipt fields and reconciliation examples. (1 h)
- [ ] T26.02 — Create receipt metadata, line items, immutable snapshots and unique original-payment constraint. (1 h)
- [ ] T26.03 — Generate PDF via WeasyPrint job and store privately. (1 h)
- [ ] T26.04 — Reconcile allocated plus unallocated amounts to confirmed cash received. (1 h)
- [ ] T26.05 — Implement correction/replacement and resend semantics, publish ReceiptGenerated. (1 h)
- [ ] T26.06 — Test duplicate jobs, PDF failure, unchanged original and download permissions. (1 h)

**Deliverable and acceptance:** Unique original receipt per payment, immutable PDF, unallocated credit reconciles; failure does not undo payment; resend not regeneration.

- [ ] T26 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F09 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F09 accepted (evidence: —).

<a id="f10"></a>
### F10 — Security deposits and expenses

**User story / purpose:** US-10: As a landlord, I want to record deposit deductions, refunds and expenses, so that I can reconcile money held and property costs.

**Phase:** P3 — Finance and communications  
**Components:** Finance + React  
**Indicative SRS families:** FR-PAY, FR-EXP, FR-FIN  
**Technical window:** 16 Feb 2027 – 20 Feb 2027; **27 h**.  
**External dependencies:** A14, T24, T48.  
**Business inputs/reviews:** A14, A16.

<a id="t27"></a>
#### T27 — Implement deposit ledger, refund/deduction and reversal controls

**Priority:** P0 | **Start:** 16 Feb 2027 | **Deadline:** 17 Feb 2027 | **Budget:** 10 h  
**Dependencies:** T24, A14, T48  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T27.01 — Create deposit and transaction models linked to source allocations. (2 h)
- [ ] T27.02 — Implement receipt/deduction/refund/reversal records with reasons and evidence. (2 h)
- [ ] T27.03 — Enforce held balance limits under transaction locking and reconcile payment reversals. (2 h)
- [ ] T27.04 — Separate liabilities and approved deduction treatment from rental income. (2 h)
- [ ] T27.05 — Test 1.5m receipt, 250k deduction, 1.25m refund and over-refund denial. (2 h)

**Deliverable and acceptance:** Held balance never negative; source allocation linked; deposit not counted twice or as rent; evidence attached privately.

- [ ] T27 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t28"></a>
#### T28 — Implement expense categories, expenses, payments, budgets and equal shared allocations

**Priority:** P0 | **Start:** 17 Feb 2027 | **Deadline:** 19 Feb 2027 | **Budget:** 10 h  
**Dependencies:** T24, A14  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T28.01 — Create expense/category/payment/budget/allocation models. (1.75 h)
- [ ] T28.02 — Implement expense recording, paid/unpaid state and audited corrections. (1.75 h)
- [ ] T28.03 — Allocate shared expense to eight apartments including vacant units using approved remainder order. (1.75 h)
- [ ] T28.04 — Allocate direct expense only to target unit and preserve original expense total. (1.75 h)
- [ ] T28.05 — Keep recurring budgets separate from actual incurred/paid costs. (1.5 h)
- [ ] T28.06 — Test 200k allocation, remainder, partial expense payment and reversals. (1.5 h)

**Deliverable and acceptance:** Eight-way allocation includes vacant units; deterministic rounding reconciles; direct costs assigned once; paid and incurred expenses distinct.

- [ ] T28 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t29"></a>
#### T29 — Design/build deposit and expense screens plus receipt download/history

**Priority:** P0 | **Start:** 19 Feb 2027 | **Deadline:** 20 Feb 2027 | **Budget:** 7 h  
**Dependencies:** T27, T28  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T29.01 — Design deposit, expense, budget and receipt history screens. (1.25 h)
- [ ] T29.02 — Build deduction/refund forms showing held balance and reason/evidence fields. (1.25 h)
- [ ] T29.03 — Build expense category, payment, direct/shared and budget forms. (1.25 h)
- [ ] T29.04 — Connect private receipt download and history with correction status. (1.25 h)
- [ ] T29.05 — Test mobile/keyboard, bilingual validation and permissions. (1 h)
- [ ] T29.06 — Hand off reconciled scenarios to A16. (1 h)

**Deliverable and acceptance:** Forms show held/available balances, categories and payment state; downloadable receipt permission enforced; mobile validation works.

- [ ] T29 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F10 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F10 accepted (evidence: —).

<a id="f11"></a>
### F11 — Notification delivery and reminders

**User story / purpose:** US-11a: As a tenant, I want reminders and receipts in my preferred language, so that I can pay on time. US-11b: As a landlord, I want delivery history, so that I know which messages failed.

**Phase:** P3 — Finance and communications  
**Components:** Notifications + Finance + React  
**Indicative SRS families:** FR-NOT, FR-I18N  
**Technical window:** 22 Feb 2027 – 27 Feb 2027; **28 h**.  
**External dependencies:** T08, T20, T21, T26, T50.  
**Business inputs/reviews:** A17, A18.

<a id="t30"></a>
#### T30 — Implement Brevo delivery, templates, attachments, retry and verified webhook handling

**Priority:** P0 | **Start:** 22 Feb 2027 | **Deadline:** 24 Feb 2027 | **Budget:** 11 h  
**Dependencies:** T20, T26, T08  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T30.01 — Configure Brevo test credentials and verify supported webhook/auth mechanism. (2 h)
- [ ] T30.02 — Create notification templates, jobs, attempts, provider IDs and delivery events. (2 h)
- [ ] T30.03 — Consume signing/receipt events and fetch scoped attachments from owner APIs. (1.75 h)
- [ ] T30.04 — Send bilingual emails through durable retry jobs and distinguish accepted/delivered/bounced. (1.75 h)
- [ ] T30.05 — Handle ambiguous provider responses without blind duplicate send. (1.75 h)
- [ ] T30.06 — Test fake and controlled real test-recipient delivery, webhook dedupe and retry. (1.75 h)

**Deliverable and acceptance:** Signing invitations and receipt delivery work with controlled test emails; provider acceptance vs delivery distinct; ambiguous outcomes handled without claiming exactly once.

- [ ] T30 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t31"></a>
#### T31 — Implement finance reminder schedules and notification integration

**Priority:** P0 | **Start:** 24 Feb 2027 | **Deadline:** 26 Feb 2027 | **Budget:** 9 h  
**Dependencies:** T30, T21, T50  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T31.01 — Implement approved rent reminder intervals using Africa/Douala deadlines. (2 h)
- [ ] T31.02 — Configure communal intervals only after T50 approval. (1.75 h)
- [ ] T31.03 — Generate unique logical reminder keys with correct recipient/language and balances. (1.75 h)
- [ ] T31.04 — Revalidate settlement before send and defer on unavailable finance. (1.75 h)
- [ ] T31.05 — Suppress obsolete reminders and test overdue partial payment, duplicate jobs and retry failures. (1.75 h)

**Deliverable and acceptance:** Approved rent intervals; communal configuration pending approval; revalidate balances before send, suppress settled reminders; duplicate/retry and provider failure tests.

- [ ] T31 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t32"></a>
#### T32 — Design/build notification history, status, retry and settings UI

**Priority:** P0 | **Start:** 26 Feb 2027 | **Deadline:** 27 Feb 2027 | **Budget:** 8 h  
**Dependencies:** T30, T31  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T32.01 — Design notification history, detail, retry and settings screens. (1.5 h)
- [ ] T32.02 — Show provider acceptance separately from delivered/bounced/failed status. (1.5 h)
- [ ] T32.03 — Route financial reminder settings to finance owner. (1.25 h)
- [ ] T32.04 — Implement eligible retry, template version and bilingual feedback controls. (1.25 h)
- [ ] T32.05 — Test responsive filtering, permissions, errors and failure recovery. (1.25 h)
- [ ] T32.06 — Hand off test email journeys to A18. (1.25 h)

**Deliverable and acceptance:** Landlord can see failures and retry eligible delivery; French/English templates, safe provider errors and responsive screens.

- [ ] T32 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F11 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F11 accepted (evidence: —).

<a id="f12"></a>
### F12 — Financial reports and dashboard

**User story / purpose:** US-12: As a landlord, I want clear income, expense and occupancy reports, so that I understand how my property is performing.

**Phase:** P4 — Analytics and integration  
**Components:** Finance + Gateway + React  
**Indicative SRS families:** FR-FIN, FR-DASH  
**Technical window:** 01 Mar 2027 – 06 Mar 2027; **27 h**.  
**External dependencies:** A06, A29, T11, T24, T28, T51.  
**Business inputs/reviews:** A06, A19, A29.

<a id="t33"></a>
#### T33 — Implement financial report queries and dashboard aggregation

**Priority:** P0 | **Start:** 01 Mar 2027 | **Deadline:** 03 Mar 2027 | **Budget:** 12 h  
**Dependencies:** T28, T24, A06, A29, T51  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T33.01 — Review A06/A29 KPI formulas and T51 rounding decisions. (2 h)
- [ ] T33.02 — Implement filtered income, expenses, cash flow, profitability and budget queries. (2 h)
- [ ] T33.03 — Separate expected, earned, cash, deposits and actual vs projected figures. (2 h)
- [ ] T33.04 — Aggregate apartment/occupancy/overdue dashboard through owner APIs. (2 h)
- [ ] T33.05 — Return explicit unavailable/stale states instead of false zeros. (2 h)
- [ ] T33.06 — Reconcile totals with independent examples and test period boundaries. (2 h)

**Deliverable and acceptance:** Cash, earned, expected, deposit, expenses, occupancy, overdue and apartment profitability separated; period filters and unavailable-data handling tested.

- [ ] T33 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t34"></a>
#### T34 — Design/build dashboard and financial report screens

**Priority:** P0 | **Start:** 03 Mar 2027 | **Deadline:** 06 Mar 2027 | **Budget:** 15 h  
**Dependencies:** T33, T11  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T34.01 — Sketch dashboard priorities and financial report layouts. (2.5 h)
- [ ] T34.02 — Build KPI cards, Recharts visuals and accessible table alternatives. (2.5 h)
- [ ] T34.03 — Implement date/apartment/category filters and loading/empty/unavailable states. (2.5 h)
- [ ] T34.04 — Label cash vs earned, budgets and projections clearly in French/English. (2.5 h)
- [ ] T34.05 — Test mobile/laptop charts, long labels, keyboard and real APIs. (2.5 h)
- [ ] T34.06 — Hand off reports to A19 and record discrepancies. (2.5 h)

**Deliverable and acceptance:** Useful KPIs and charts, period/apartment filters, mobile tables, French/English, accessible chart alternatives; no projected value shown as actual.

- [ ] T34 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F12 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F12 accepted (evidence: —).

<a id="f13"></a>
### F13 — Historical onboarding and full integration

**User story / purpose:** US-13: As a landlord, I want to import existing agreements and balances, so that I can begin using DASSO without forcing tenants to sign again.

**Phase:** P4 — Analytics and integration  
**Components:** Tenancy + Finance + React  
**Indicative SRS families:** FR-TEN, FR-PAY, NFR-REL  
**Technical window:** 08 Mar 2027 – 13 Mar 2027; **28 h**.  
**External dependencies:** A05, T22, T24, T27, T32, T34, T46, T52.  
**Business inputs/reviews:** A05, A20, A21.

<a id="t35"></a>
#### T35 — Implement historical onboarding staging, validation, commit and reconciliation

**Priority:** P0 | **Start:** 08 Mar 2027 | **Deadline:** 10 Mar 2027 | **Budget:** 11 h  
**Dependencies:** T22, T24, T27, A05, T46, T52  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T35.01 — Review A05 sample and T46 cutover policy. (2 h)
- [ ] T35.02 — Create onboarding batch/staging models and validation interfaces. (2 h)
- [ ] T35.03 — Support historical contract upload, original terms and historical payment/deposit references. (1.75 h)
- [ ] T35.04 — Implement detailed import vs reconciled opening position without duplication. (1.75 h)
- [ ] T35.05 — Coordinate tenancy/finance commit through durable Saga with retry and replay. (1.75 h)
- [ ] T35.06 — Suppress historical receipts/reminders and test partial failure and reconciliation. (1.75 h)

**Deliverable and acceptance:** Historical terms preserved; detailed history vs opening balances mutually reconciled; no duplicate receipts/reminders; partial Saga recovery tested.

- [ ] T35 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t36"></a>
#### T36 — Design/build onboarding forms and review screens

**Priority:** P0 | **Start:** 10 Mar 2027 | **Deadline:** 11 Mar 2027 | **Budget:** 7 h  
**Dependencies:** T35  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T36.01 — Design onboarding steps and review/confirmation screens. (1.25 h)
- [ ] T36.02 — Build historical tenant/contract and financial data forms with validation. (1.25 h)
- [ ] T36.03 — Display cutover, duplicate warnings and preview reconciliation totals. (1.25 h)
- [ ] T36.04 — Connect validate/commit and job polling with safe retry feedback. (1.25 h)
- [ ] T36.05 — Test mobile/laptop and bilingual error states. (1 h)
- [ ] T36.06 — Hand off fictional onboarding to A21. (1 h)

**Deliverable and acceptance:** Landlord can enter records, upload historical agreements, preview totals, resolve errors and commit safely.

- [ ] T36 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t37"></a>
#### T37 — Run integrated end-to-end, failure, API contract and accessibility tests; fix critical gaps

**Priority:** P0 | **Start:** 11 Mar 2027 | **Deadline:** 13 Mar 2027 | **Budget:** 10 h  
**Dependencies:** T36, T34, T32  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T37.01 — Run end-to-end new tenancy, physical signing, activation, payment and receipt journeys. (1.75 h)
- [ ] T37.02 — Run renewal, termination, deposit, expense and historical onboarding cases. (1.75 h)
- [ ] T37.03 — Exercise event duplicates/out-of-order, provider outage and partial Saga recovery. (1.75 h)
- [ ] T37.04 — Compare implemented OpenAPI and event schemas against contracts. (1.75 h)
- [ ] T37.05 — Run responsive/accessibility checks across core flows and browsers. (1.5 h)
- [ ] T37.06 — Fix critical defects, reconcile financial totals and record CI/UAT evidence. (1.5 h)

**Deliverable and acceptance:** Full new tenant to receipt, renewal, termination, expense and onboarding journeys pass; no unexplained ledger discrepancies; responsive checks recorded.

- [ ] T37 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F13 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F13 accepted (evidence: —).

<a id="f14"></a>
### F14 — Production readiness, deployment and handover

**User story / purpose:** US-14: As a landlord, I want a secure and reliable application with my existing records, so that I can confidently use it for daily property management.

**Phase:** P5 — Production and handover  
**Components:** All  
**Indicative SRS families:** NFR-SEC, NFR-REL, NFR-MON  
**Technical window:** 05 Mar 2027 – 20 Mar 2027; **30 h**.  
**External dependencies:** A21, A23, T37, T49, T51.  
**Business inputs/reviews:** A21, A22, A23, A24.

<a id="t38"></a>
#### T38 — Confirm launch prerequisites and external approvals

**Priority:** P0 | **Start:** 05 Mar 2027 | **Deadline:** 06 Mar 2027 | **Budget:** 1 h  
**Dependencies:** T49, T51  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T38.01 — Review release gate register and T49/T51 decisions. (0.25 h)
- [ ] T38.02 — Confirm privacy/hosting, template approval, backup and domain evidence owners. (0.25 h)
- [ ] T38.03 — Schedule consolidated landlord review using A30 pack. (0.25 h)
- [ ] T38.04 — Record unresolved launch blockers and prevent premature real-data use. (0.25 h)

**Deliverable and acceptance:** Release checklist records privacy/hosting, backup, domain, landlord template approval, staging and production gates; owner review booked.

- [ ] T38 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t39"></a>
#### T39 — Provision staging/production VPS and domain; configure Caddy TLS, secrets, private services and email DNS

**Priority:** P0 | **Start:** 15 Mar 2027 | **Deadline:** 16 Mar 2027 | **Budget:** 8 h  
**Dependencies:** T37, T38, T49  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T39.01 — Provision approved VPS/domain and restricted staging with fictional data. (1.75 h)
- [ ] T39.02 — Configure Ubuntu firewall, secured admin access and private service/database networks. (1.75 h)
- [ ] T39.03 — Deploy Compose images, Gunicorn, Caddy TLS and persistent volumes. (1.5 h)
- [ ] T39.04 — Inject production secrets and verify SPF/DKIM/DMARC. (1.5 h)
- [ ] T39.05 — Test HTTPS, isolation, health and controlled email with no real tenant data. (1.5 h)

**Deliverable and acceptance:** Selected provider/domain approved; HTTPS, firewall/admin access, SPF/DKIM/DMARC and isolated credentials verified; no real data yet.

- [ ] T39 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t40"></a>
#### T40 — Configure automated encrypted off-host backups, restore test, monitoring and operational runbook

**Priority:** P0 | **Start:** 16 Mar 2027 | **Deadline:** 17 Mar 2027 | **Budget:** 8 h  
**Dependencies:** T39  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T40.01 — Configure encrypted off-host database and document backup with retention. (1.5 h)
- [ ] T40.02 — Restore all four databases and file volumes into clean isolated environment. (1.5 h)
- [ ] T40.03 — Verify restored financial balances, hashes and document references. (1.25 h)
- [ ] T40.04 — Configure UptimeRobot, safe health, log rotation and job failure alerts. (1.25 h)
- [ ] T40.05 — Document recovery objectives, restore procedure and incident runbook. (1.25 h)
- [ ] T40.06 — Record actual restore evidence. (1.25 h)

**Deliverable and acceptance:** Restore databases and document volumes into clean environment; verify consistency; UptimeRobot, safe health endpoints, logs and job alerts work.

- [ ] T40 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t41"></a>
#### T41 — Run release security, performance, mobile and recovery checks; close priority defects

**Priority:** P0 | **Start:** 17 Mar 2027 | **Deadline:** 19 Mar 2027 | **Budget:** 9 h  
**Dependencies:** T40, A21  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T41.01 — Run dependency/secret scans and security regression on deployed release candidate. (1.5 h)
- [ ] T41.02 — Test CSRF, MFA, authorisation, internal isolation, signing token and upload attacks. (1.5 h)
- [ ] T41.03 — Run financial reconciliation, API/event and end-to-end regression. (1.5 h)
- [ ] T41.04 — Test 360/390/768/1280/1440px, keyboard and practical real mobile/browser coverage. (1.5 h)
- [ ] T41.05 — Measure staging performance and rehearse rollback/recovery. (1.5 h)
- [ ] T41.06 — Review A21 defects and close critical/high blockers with evidence. (1.5 h)

**Deliverable and acceptance:** CI, permission isolation, upload attacks, CSRF, rate limits, dependency scans, E2E, responsive and performance checks pass; rollback rehearsed; no critical/high unresolved risks.

- [ ] T41 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t42"></a>
#### T42 — Deploy approved release, reconcile real onboarding and hand over

**Priority:** P0 | **Start:** 19 Mar 2027 | **Deadline:** 20 Mar 2027 | **Budget:** 4 h  
**Dependencies:** T41, A23  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T42.01 — Verify all release gates and A23 owner/privacy/contract approvals. (0.75 h)
- [ ] T42.02 — Deploy pinned approved release and take verified pre-import backup. (0.75 h)
- [ ] T42.03 — Onboard authorised records in controlled environment with live notifications suppressed. (0.75 h)
- [ ] T42.04 — Reconcile balances, deposits and contracts with A24 before enabling approved communications. (0.75 h)
- [ ] T42.05 — Guide landlord through core workflows, MFA recovery and support process. (0.5 h)
- [ ] T42.06 — Record acceptance, release version, rollback readiness and nonblocking issues. (0.5 h)

**Deliverable and acceptance:** All production gates passed; backup before import, authorised data entered and reconciled, landlord completes core flows; rollback ready. Release conditional on owner acceptance and privacy approval.

- [ ] T42 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F14 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F14 accepted (evidence: —).

<a id="f15"></a>
### F15 — Contingency and early support

**User story / purpose:** Engineering and business enabler: protect the release date against defects and confirm stability after launch.

**Phase:** P6 — Reserve and stabilisation  
**Components:** All  
**Indicative SRS families:** NFR-REL, NFR-MAIN  
**Technical window:** 22 Mar 2027 – 27 Mar 2027; **15 h**.  
**External dependencies:** T41.  
**Business inputs/reviews:** A25.

<a id="t43"></a>
#### T43 — Reserved contingency / post-launch stabilisation

**Priority:** P0 | **Start:** 22 Mar 2027 | **Deadline:** 27 Mar 2027 | **Budget:** 15 h  
**Dependencies:** T41  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T43.01 — Review outstanding release blockers or production monitoring and feedback. (3 h)
- [ ] T43.02 — Prioritise security, integrity and daily workflow defects. (3 h)
- [ ] T43.03 — Fix and retest within reserve without adding new features. (3 h)
- [ ] T43.04 — Repeat affected release gates and reconcile with A25. (3 h)
- [ ] T43.05 — Update handover/runbook and record final status. (3 h)

**Deliverable and acceptance:** If release blocked, close blockers and repeat gates; otherwise monitor, fix launch defects and confirm recovery and handover. No speculative features.

- [ ] T43 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F15 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F15 accepted (evidence: —).

<a id="f16"></a>
### F16 — Early release decisions and policy closure

**User story / purpose:** Engineering and business enabler: resolve decisions before affected features or production, without reopening settled scope.

**Phase:** Cross-cutting — execute at listed dates  
**Components:** All affected  
**Indicative SRS families:** Cross-cutting business rules and NFR-SEC  
**Technical window:** 23 Dec 2026 – 01 Mar 2027; **10 h**.  
**External dependencies:** A03, A05, A06, A14, A17, T03, T07, T10, T17, T28.  
**Business inputs/reviews:** A03, A05, A06, A14, A17, A26.

<a id="t44"></a>
#### T44 — Agree billing policy edge-case register and decision owners

**Priority:** P0 | **Start:** 23 Dec 2026 | **Deadline:** 24 Dec 2026 | **Budget:** 1 h  
**Dependencies:** A03  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T44.01 — Review A03 examples for month-end anniversaries, unusual partial rent and turnover. (0.5 h)
- [ ] T44.02 — Record signing vs commencement and initial/final fee decisions or explicit unresolved cases. (0.25 h)
- [ ] T44.03 — Assign owners and block unsupported billing cases in later tasks. (0.25 h)

**Deliverable and acceptance:** Record recommended month-end, turnover, signing vs commencement, initial/final fee cases and approvals or explicitly defer affected cases.

- [ ] T44 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t45"></a>
#### T45 — Record internal security and event protocol decisions

**Priority:** P0 | **Start:** 30 Dec 2026 | **Deadline:** 31 Dec 2026 | **Budget:** 1 h  
**Dependencies:** T07  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T45.01 — Record internal credential format, scopes, rotation and key handling decisions. (0.5 h)
- [ ] T45.02 — Specify sensitive field protection, event versions/order, job scopes and idempotency/replay retention. (0.25 h)
- [ ] T45.03 — Review T07/T06 implementation for gaps and track required fixes before dependent work. (0.25 h)

**Deliverable and acceptance:** Credential signing/key rotation, sensitive field encryption/key management, event schema versions, job scopes, replay/retention and safe error rules specified before dependent services.

- [ ] T45 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t46"></a>
#### T46 — Agree historical import and activation prerequisites

**Priority:** P0 | **Start:** 11 Jan 2027 | **Deadline:** 12 Jan 2027 | **Budget:** 2 h  
**Dependencies:** A05, T10  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T46.01 — Review A05 historical workbook and agree cutover vs detailed transaction reconciliation. (0.75 h)
- [ ] T46.02 — Specify activation prerequisites including signed evidence and finance verification. (0.75 h)
- [ ] T46.03 — Record state transitions, exceptions and unresolved policy blockers. (0.5 h)

**Deliverable and acceptance:** Document proposed cutover reconciliation, signed agreement and payment checks; unresolved matters block affected behaviour, not unrelated work.

- [ ] T46 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t47"></a>
#### T47 — Release legal scope checkpoint

**Priority:** P0 | **Start:** 25 Jan 2027 | **Deadline:** 26 Jan 2027 | **Budget:** 1 h  
**Dependencies:** T17  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T47.01 — Document live Documenso disabled and physical evidence requirements. (0.5 h)
- [ ] T47.02 — Record legal/privacy risks and owner approval needs. (0.25 h)
- [ ] T47.03 — Confirm development-only adapter boundary and production gate. (0.25 h)

**Deliverable and acceptance:** Record production Documenso off; physical evidence workflow, signing risks and privacy obligations tracked. Development-only electronic integration boundary documented.

- [ ] T47 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t48"></a>
#### T48 — Agree deposit deduction and rounding rules

**Priority:** P0 | **Start:** 08 Feb 2027 | **Deadline:** 09 Feb 2027 | **Budget:** 1 h  
**Dependencies:** A14, T44  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T48.01 — Review A14 expense/deposit examples and T44 unresolved policies. (0.5 h)
- [ ] T48.02 — Specify deterministic whole-FCFA remainder allocation and deduction accounting. (0.25 h)
- [ ] T48.03 — Record approval or block ambiguous adjustments/reporting. (0.25 h)

**Deliverable and acceptance:** Record deterministic expense remainder order and deposit deduction policy; unresolved cases flagged with release impact.

- [ ] T48 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t49"></a>
#### T49 — Start provider and backup selection research

**Priority:** P0 | **Start:** 15 Feb 2027 | **Deadline:** 16 Feb 2027 | **Budget:** 2 h  
**Dependencies:** T03  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T49.01 — Compare VPS/domain and encrypted off-host backup candidates against resource and cost needs. (0.75 h)
- [ ] T49.02 — Review hosting jurisdiction, privacy and recovery requirements. (0.75 h)
- [ ] T49.03 — Record shortlist/selection or escalate unresolved provider decisions without purchase. (0.5 h)

**Deliverable and acceptance:** Compare candidate VPS/domain/backup options and hosting/privacy obligations; select or escalate before release, no purchase implied.

- [ ] T49 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t50"></a>
#### T50 — Approve communal reminder configuration before enabling

**Priority:** P0 | **Start:** 24 Feb 2027 | **Deadline:** 24 Feb 2027 | **Budget:** 1 h  
**Dependencies:** A17  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T50.01 — Review A17 proposed communal intervals and recipients. (0.5 h)
- [ ] T50.02 — Record approved configuration and test cases or keep automation disabled. (0.25 h)
- [ ] T50.03 — Flag unresolved launch impact for joint review. (0.25 h)

**Deliverable and acceptance:** Document approved intervals and recipients before enabling communal reminders; if unresolved keep automation disabled and flag launch impact.

- [ ] T50 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

<a id="t51"></a>
#### T51 — Confirm report definitions and earned-income rounding

**Priority:** P0 | **Start:** 01 Mar 2027 | **Deadline:** 01 Mar 2027 | **Budget:** 1 h  
**Dependencies:** A06, T28  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T51.01 — Review KPI definitions and earned-income period/rounding examples. (0.5 h)
- [ ] T51.02 — Record approved recognition and rounding rules and reconcile sample totals. (0.25 h)
- [ ] T51.03 — Flag unresolved reporting policy without statutory accounting claims. (0.25 h)

**Deliverable and acceptance:** Confirm KPI definitions and earned-income rounding; resolve or flag policy before report coding; no statutory accounting claims.

- [ ] T51 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F16 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F16 accepted (evidence: —).

<a id="f17"></a>
### F17 — Release evidence and maintenance preparation

**User story / purpose:** Engineering enabler: prepare the production evidence and support process before launch.

**Phase:** Cross-cutting — execute at listed dates  
**Components:** All  
**Indicative SRS families:** NFR-SEC, NFR-REL  
**Technical window:** 08 Mar 2027 – 08 Mar 2027; **1 h**.  
**External dependencies:** T38.  
**Business inputs/reviews:** A28, A29, A30.

<a id="t52"></a>
#### T52 — Release evidence checkpoint

**Priority:** P0 | **Start:** 08 Mar 2027 | **Deadline:** 08 Mar 2027 | **Budget:** 1 h  
**Dependencies:** T38  
**Status:** Not started | **Actual hours:** — | **Evidence:** —

**Action checklist**

- [ ] T52.01 — Review T38 approval evidence and data processing/hosting status. (0.5 h)
- [ ] T52.02 — Record missing approvals, responsible owner and deadline. (0.25 h)
- [ ] T52.03 — Confirm no real-data import until all pre-production gates pass. (0.25 h)

**Deliverable and acceptance:** Confirm approved data processing and lawful hosting review is in progress; track evidence and approval owner, no real data import before approval.

- [ ] T52 completion — verify the deliverable, targeted tests and applicable security controls; update affected API/DB/event docs, record CI/evidence and unresolved issues. Included in parent budget.

**F17 definition of done:** all technical tasks above verified; applicable Asma review evidence received and blocking defects corrected; backend/frontend integrated where applicable; bilingual, responsive and accessibility checks pass; documentation and CI current. For engineering enablers, UI/business reviews are not required unless scheduled.

- [ ] F17 accepted (evidence: —).

## 5. Asma handovers

Asma owns the following deliverables, not the Technical Lead. Review by the dependent task start (same-day handovers before work); for review-only outputs, review on receipt or next joint review, and fix blocking findings before milestone acceptance. If delayed, use independent tests, mocks, security or documentation; never assume missing business decisions.

| ID | Due | Expected deliverable / acceptance | Lead use / review | Fallback while waiting |
|---|---|---|---|---|
| A01 | 15 Dec 2026 | Reference list, eight apartments and unresolved questions captured without repeated requests to Mum. | T01/T04 baseline review | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A02 | 19 Dec 2026 | Eight reference outputs or four type templates with eight completed examples; discrepancies in clauses, descriptions and prices flagged. | T13/T14/T15 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A03 | 23 Dec 2026 | Excel for all eight units with signing, quarterly, partial month, renewal and payment split examples; flag same-month turnover and month-end ambiguities. | T44/T13/T21 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A04 | 30 Dec 2026 | Excel with eight units, owner descriptions, facilities, equipment, field definitions and required/optional flags; unknowns marked, not fabricated. | T09 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A05 | 06 Jan 2027 | Linked sample workbook with realistic cases, no real PII, opening balance examples and mandatory/optional review. | T46/T35 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A06 | 09 Jan 2027 | KPI sheet with formulas, period, cash vs earned basis, expected inputs and example calculations; recommend simple charts and French labels. | T51/T33/T34 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A07 | 13 Jan 2027 | Short annotated review with prioritised usability issues, using existing knowledge of Mum's needs. | T12/T16 usability corrections | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A08 | 16 Jan 2027 | Acceptance checklist with pass/fail and actionable defects; no direct database access. | T12 defects; M3 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A09 | 23 Jan 2027 | Eight-output checklist; errors in amounts, descriptions, clause numbering and French amounts recorded; no legal approval claimed. | T15/T16 defects; M3 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A10 | 20 Jan 2027 | Fictional cases with expected status changes, signature rejection, expiry, termination and historical agreement behaviour. | T18/T19 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A11 | 30 Jan 2027 | Pass/fail for valid, rejected, wrong, expired and repeated upload; review instruction wording and readability. | T19/T20 defects; M3 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A12 | 27 Jan 2027 | Expected amounts for partial/advance/combined payments, deposit/refund, renewal, turnover and historical balances; unresolved policy flagged. | T21/T24 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A13 | 06 Feb 2027 | Check B2 mid-month schedule, renewal, overdue and communal examples; discrepancies logged. | T23 reconciliation; M4 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A14 | 03 Feb 2027 | Shared/direct expenses, paid/unpaid and refund examples; budgets separated from actuals. | T48/T27/T28 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A15 | 13 Feb 2027 | Check split payments, partial/advance/overpayments, reversals, remaining balances and French receipt fields; test results recorded. | T25/T26 reconciliation; M4 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A16 | 20 Feb 2027 | Validate deduction/refund limits, shared cost rounding, paid/unpaid and budget scenarios; defect list produced. | T29 reconciliation; M4 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A17 | 24 Feb 2027 | French/English message examples, proposed intervals and recipients; approval requested from technical lead, no repeated landlord questions. | T50/T31 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A18 | 27 Feb 2027 | Verify timing, language, balance, attachment and delivery status using test recipients; no real tenant messages. | T32 defects; M5 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A19 | 06 Mar 2027 | Manually check monthly/annual and apartment totals, cash vs earned, no deposit revenue or double-counted expenses; usability feedback. | T34 reconciliation; M6 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A20 | 10 Mar 2027 | Expected inputs, outcomes, pass/fail columns and known gaps; no real data in testing repository. | T37 UAT input | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A21 | 13 Mar 2027 | Reconcile example opening balances and contract history; business acceptance defects prioritised. | T41; M6 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A22 | 17 Mar 2027 | Short instructions for daily workflows, safe record handling and common errors; training script ready. | T42 training | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A23 | 18 Mar 2027 | One consolidated review: legal wording, core usability, required data and launch consent; privacy/hosting approvals coordinated with lead; no real data until gates satisfied. | T42 release gate | Restricted staging only; hold production handover and live data until approved. |
| A24 | 20 Mar 2027 | Compare authorised real-data totals in private environment; record owner acceptance and open nonblocking issues. | T42 reconciliation and acceptance | Restricted staging only; hold production handover and live data until approved. |
| A25 | 27 Mar 2027 | Retest corrected workflows, confirm reconciliation and record landlord feedback; if launch slips, support revised acceptance. | T43 retest | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A26 | 13 Jan 2027 | One short list for lead review; only essential owner approvals carried to final review. | T46 follow-up / T38 approval pack | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A28 | 10 Feb 2027 | Annotated receipt example and reconciliation checklist for T26; no real tenant data. | T26 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A29 | 17 Feb 2027 | Small example workbook with formulas, period definitions and rounding issues, delivered ahead of analytics work. | T33 | Independent implementation/tests with fictional data; hold affected business behaviour. |
| A30 | 03 Mar 2027 | One-page summary of revised legal wording, any unavoidable billing decisions and final review agenda; avoid repeated questions. | T38/A23 | Independent implementation/tests with fictional data; hold affected business behaviour. |

### Engineering-to-business review checkpoints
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

## 6. Security and quality gates

The following are verification references, not additional scheduled tasks or hours.

- [ ] Authentication/session/MFA/CSRF (T05/T06): No public signup, session expiry and logout, MFA/recovery, rate limiting, secure cookies and CSRF tests.
- [ ] Authorisation and service identity (T03/T06/T45): Denied cross-service access, scoped credentials, stripped client headers, key rotation procedure, no public internal APIs.
- [ ] Tenant PII and secrets (T01/T03/T10/T17/T39): Least privilege, sensitive identity field protection, redacted logs, private file metadata and secrets outside Git.
- [ ] Upload/download safety (T17/T18/T19): Size/type/content checks, safe names, expiry/revocation, no token leakage, contract/version-scoped access, protected download headers.
- [ ] Financial integrity (T21/T24/T27/T28): Atomic confirmation, row-lock and concurrency tests, append-only corrections, deposit and expense reconciliation.
- [ ] Event/jobs/retries (T07/T08/T22/T30/T31/T35): At-least-once delivery, inbox/outbox dedupe, bounded retries, leases, per-consumer tracking, failure recovery and reminder revalidation.
- [ ] API contract reliability (T04/T06/T37): OpenAPI and event schema validation, stable errors, 20/100 page sizes, polling not WebSockets, idempotency conflict checks.
- [ ] External providers (T20/T30/T31): Actual supported webhook verification, no secrets in logs, safe retries; Documenso production disabled.
- [ ] Network/HTTPS (T03/T39): TLS, private services/DB, firewall and secured admin access; safe public health only.
- [ ] Dependency and deployment security (T04/T41): Dependency scanning, secret scan, reviewed versions, tested rollback, no unresolved high/critical release risks.
- [ ] Data recovery and observability (T08/T40/T41): Automated encrypted off-host backup, clean restore of DBs and files, monitoring alerts, runbook and retention decision.

### Responsive and accessibility verification
Design each frontend slice just before building it. Establish the shared components at T11. Test at approximately 360px (small phone), 390px (phone), 768px (tablet), 1280px (laptop) and 1440px (desktop), plus one real mobile device when available. These are proposed test widths, not a new scope constraint.

- No horizontal page overflow; tables may use intentional horizontal scroll or mobile card layout. Forms, dialogs, navigation and upload controls work on touch and keyboard.
- Clear labelled inputs, visible focus, sufficient contrast, understandable validation, loading/empty/error states and meaningful button labels. Use accessible chart labels and table alternatives. Respect screen-reader semantics and reduced-motion settings where applicable.
- Long French labels and currency values must not truncate critical information. Test in French and English; use approved legal wording for contracts rather than auto-translation.
- Include responsive checks for login/MFA, apartment/tenant forms, contract preview, tenant upload, payment allocation, reports and onboarding. Record screenshots or automated viewport evidence with issues.
- Test current available Chrome/Chromium, Firefox and WebKit/Safari-compatible browser coverage using Playwright where practical. No claim of universal device compatibility without testing.

### Financial worked examples and acceptance scenarios
These examples are a baseline for Asma's independent workbook, not substitutes for the approved SRS. New agreements follow the revised policy; old signed agreements must retain their original terms. All amounts are whole FCFA (XAF).

#### 6.1 Apartment and payment checks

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

#### 6.2 Financial reporting baseline

Potential revenue at full occupancy and collection: base rent 4,450,000 monthly / 53,400,000 annually; communal fees 400,000 monthly / 4,800,000 annually; total 4,850,000 monthly / 58,200,000 annually. Annualised supplied expenses: AC 400,000; generator 800,000; gardening/pool/cleaning/security combined 1,900,000; general maintenance 3,000,000 every two years = 1,500,000 annualised. Total 4,600,000; estimated operating surplus 53,600,000, before other costs/taxes/vacancy and not verified net profit. Do not create actual transactions from estimates. Show cash vs earned income, due vs paid, budget vs actual and deposits separately. A06 and A29 define KPI formulas and exact worked examples; T51 closes recognition/rounding choices before implementation.

#### 6.3 Acceptance scenario pack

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

### Testing evidence by stage
| Stage | Engineering tests | Asma's contribution |
|---|---|---|
| Foundation | pytest/pytest-django, API permissions, CI, DB isolation, event schema validation | Business facts and sample data |
| Tenancy | Date constraints, concurrent occupancy, contract snapshots, PDF and signing security, Playwright flow | Expected contracts, validation and signing scenarios |
| Finance | Ledger math, concurrent allocations, idempotency, reversals, receipt uniqueness, expense rounding | Independent workbook and payment/deposit tests |
| Notifications | Test Brevo recipient, verified webhooks, duplicate/retry/settlement cases | Language and message timing |
| Reports/onboarding | Query reconciliation, import idempotency, partial Saga recovery, missing-data states | Independent reports and opening balances |
| Release | Security, dependency scans, restore, E2E, performance and responsive regression | Final UAT and training |

Performance targets are proposed for this small workload: core list/detail API requests normally within 1 second at modest concurrency in staging (excluding network variability), common screens usable within about 3 seconds on a reasonable connection, document generation and bulk import run asynchronously with visible progress. Measure on selected VPS and revise documented targets if necessary; never claim measured results before T41.

## 7. Production and handover
Production release is conditional. A date does not override these gates. T42 is the controlled release sequence, and A24 helps reconcile and obtain final acceptance. Reserve the contingency week if any gate fails.

### 7.1 Pre-production gates (must pass before introducing real data)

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

### 7.2 Controlled launch and acceptance sequence

1. Deploy the release candidate to a private or restricted staging environment with fictional data. Run final checks and demonstrate core workflows.
2. Obtain required owner approvals and confirm authorised data handling. Do not enter real tenant data before these and the pre-production gates pass.
3. Deploy approved version; take a verified backup; enable only approved functionality. Keep external signing disabled and notification sending restricted until reconciliation.
4. Onboard existing tenants, signed historical contracts, opening obligations/payments and deposits through the controlled workflow. Use one reconciled cutover per tenancy; no duplicate obligations or historical emails. Asma checks totals with the Lead using a secure workspace.
5. Enable approved live communications only after verification. Landlord completes login/MFA, apartment/tenant lookup, payment entry, receipt retrieval and dashboard review. Record final acceptance, known nonblocking issues and launch timestamp.
6. Hand over account recovery guidance, short French guide, support contact/process, backup/monitoring responsibilities and approved data-access arrangements. Store credentials and recovery codes securely; never attach them to issues.

If owner data is not available by launch, a fictional-data staging release is not a completed production handover. Record it as a release candidate and replan real onboarding. A launch blocker cannot be waived simply to hit a date.

### 7.3 Handover confirmation

- [ ] Owner can log in, recover access safely and complete core daily workflows.
- [ ] Asma’s French guide and training evidence delivered (A22/A24).
- [ ] Historical balances reconciled and live messages enabled only after approval.
- [ ] Backup/restore, rollback, monitoring, incident and support responsibilities handed over.
- [ ] Acceptance, release version and nonblocking issues recorded privately.

## 8. Risks and tracking

### 8.1 Schedule and estimate concerns

The roadmap is capacity-constrained. T05 (8 h for auth/MFA), T07 (9 h for event/job foundations), T13 (14 h for tenancy lifecycle), T18 (11 h for secure signing), T24 (12 h for the payment ledger), T35 (11 h for import/Saga), T41 (9 h for release testing) and T42 (4 h for real onboarding/handover) are especially optimistic. Re-estimate after T01 and at M2/M3; do not remove security or acceptance tests to fit estimates. Several same-day dependencies (A03/T44, A17/T50, T23/A13, T29/A16, T32/A18, T34/A19, T41/T42/A24) need explicit handover times. A15 starts before T25 deadline on 12 Feb; A24 starts before T41 deadline on 19 Mar: arrange delivery before review begins. Review evidence and owner approvals cannot be guaranteed within these windows.


### 8.2 Outstanding decisions and risks
#### Decision register Decision register — do not silently invent business rules

| Decision / open item | Responsible | Resolve by | Impact if unresolved |
|---|---|---|---|
| End-of-month rental anniversaries (29th/30th/31st), same-month turnover and unusual partial-period rent | Lead + Asma | 24 Dec / T44; A12 checks by 27 Jan | Block affected billing cases, not ordinary approved schedules |
| Exact activation prerequisites and contract status/notice rules | Lead + Asma | 12 Jan / T46 | Cannot activate noncompliant tenancy; record exception policy before implementation |
| Historical opening balance vs detailed import and cutover date | Lead + Asma | 12 Jan initial policy / T46; final dry-run by 13 Mar | Risk duplicate obligations/receipts; no production import until reconciled |
| Internal token format, signing, rotation, event ordering, Saga coordination, idempotency retention | Lead | 31 Dec / T45; refine before affected endpoints | Security and reliability blockers for internal service use |
| Exact native Allauth interfaces and selected release | Lead | 23 Dec / T05 | Authentication integration blocked until verified |
| Sensitive field encryption, lawful data processing and hosting jurisdiction | Lead (qualified advice if needed), Asma coordinates owner | Technical control before T10; production determination by T38/T52 and A23 | No real tenant data or production launch without required clearance |
| Final revised French legal template and physical signature process | Asma + landlord approval; Lead implements | Draft A02 by 19 Dec; consolidate A30 by 3 Mar; owner approve by 18 Mar | Use fictional templates until approved; no live new contracts without approval |
| Deposit deduction accounting and expense remainder policy | Lead + Asma | 9 Feb / T48 | Block ambiguous adjustments/reports, preserve evidence |
| Communal reminder schedule and recipients | Asma proposes, Lead approves | 24 Feb / A17/T50 | Keep unapproved automation off; confirm launch impact, do not invent intervals |
| Earned-income allocation and rounding | Lead + Asma | 1 Mar / T51 | Financial analytics must not misrepresent income |
| VPS/domain, backup storage and recovery objectives | Lead | Shortlist/decision T49 by 16 Feb; confirm T38 by 6 Mar; verify T39/T40 by 17 Mar | Launch blocked until actual infrastructure/restore tested |
| Brevo webhook authenticity and sending configuration | Lead | 24 Feb / T30; production DNS T39 | Do not enable unverified production callback; delivery reliability gate |
| Documenso licensing, certificate/legal equivalence and verified webhooks | Lead, appropriate legal review | Deferred beyond physical-signing MVP unless separately approved | Keep electronic signing disabled for real agreements; not a blocker to physical signing launch |
| Data retention, lawful deletion, actual tenant data access and approval | Lead + owner | T38/T52 and A23 by 18 Mar | No unauthorised real-data import; archive is not a substitute for lawful retention/deletion obligations |

#### Risk register Risk register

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

### 8.3 Weekly review template (copy for each review)

- Review ID / date:
- Planned tasks / hours:
- Completed tasks / evidence:
- Actual hours / variance:
- Remaining tasks and blockers:
- Asma handovers received / delayed:
- Decisions required / owner / due date:
- Defects and retest evidence:
- Next week’s commitments:
- Baseline changes proposed (not silently applied):

### 8.4 Repository integration

Place this file at `docs/PERSONAL_DEVELOPMENT_CHECKLIST.md`. Add `[Personal development checklist](docs/PERSONAL_DEVELOPMENT_CHECKLIST.md)` to root README.md and `[Personal development checklist](PERSONAL_DEVELOPMENT_CHECKLIST.md)` to docs/PROJECT_ROADMAP.md. These edits are not performed here because the actual repository was not available. Keep the roadmap as the schedule authority.

