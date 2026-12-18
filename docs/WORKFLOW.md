# DASSO project chat workflow

This document defines coordination, not a new product feature. [PROJECT_ROADMAP.md](PROJECT_ROADMAP.md) is the single authoritative plan and live feature-status record. The [SRS](SRS.md), [architecture](ARCHITECTURE.md), [decisions](DECISIONS.md), [database design](DATABASE.md) and release gates remain authoritative in their domains. Resolve conflicts with the owner; preserve past decisions and evidence. The public repository must not contain tenant information, private business documents or secrets.

## Chat responsibilities

| Chat | Responsibility |
|---|---|
| Roadmap Organisation | Own planning, feature briefs, sequencing and the central status record. Check relevant GitHub evidence and coordinate handoffs. Recommend acceptance after verification; record it only after the owner's explicit approval. |
| GitHub | When requested, inspect repository state, branches, commits, pushes, PRs, merges and CI; perform authorised Git operations and report exact outcomes. Feature Implementation may also perform authorised Git operations. |
| Feature Implementation | Own one approved feature end to end, including necessary frontend, backend, API and database work. Reuse relevant code, select the simplest safe design, test and request independent review. Escalate conflicts, material scope changes and serious safety concerns. Do not split routine work across specialist chats by default. |
| Context Management | Provide short, evidence-based context packs, distinguishing verified facts, assumptions, unknowns and authoritative links. Make no product decisions and keep no competing roadmap. |
| Documentation | Maintain clear, consistent records, contracts and instructions while preserving decision history. Roadmap Organisation owns planning decisions and live status. |
| Testing | Independently check acceptance criteria and coordinate applicable security, database, integration, browser and release checks. Report exact revision or diff, environment, results, gaps and blockers. Do not accept features for the owner; implementer self-review is not independent. |

## Delivery sequence

1. **Plan:** Roadmap prepares a concise brief with feature ID, user outcome, existing functionality to reuse, scope and exclusions, acceptance criteria, dependencies, tests and required independent reviews. Record where evidence will live.
2. **Approve:** The owner explicitly approves the feature before implementation. Significant UI direction also requires owner design approval. Record approval and its scope in the central record; do not infer it from a schedule or a previous feature.
3. **Implement:** Feature Implementation reads the approved brief and relevant code and decisions, plans and builds the entire approved outcome. Run focused checks during development and report deviations or blockers.
4. **Test and verify:** Testing coordinates required independent reviews and appropriate checks at each gate. Identify the exact revision or diff, environment and test evidence; repeat checks when later changes invalidate them. An implementer's self-review is not independent verification.
5. **Accept:** Roadmap inspects verification and available GitHub facts, recommends acceptance only when requirements and gates are met, and records acceptance only after explicit owner approval. Deployment remains a separate authorised action.

Appropriate checks include financial correctness, transaction and cross-service integrity, security, privacy, accessibility, database constraints, integration, browser flows and release readiness when relevant. Existing mandatory gates in the [roadmap](PROJECT_ROADMAP.md#9-release-gates-and-handover) are not waived by this workflow. Significant UI direction is reviewed before implementation. Use existing functionality and minimise assumptions; ask the owner when requirements conflict or a material choice would change scope.

## Status and evidence

Roadmap Organisation maintains the feature-status record in [the roadmap](PROJECT_ROADMAP.md#feature-status-and-evidence-record). Record each dimension separately: authorisation and design approval, implementation, testing and independent reviews, commit, push, PR, merge, acceptance and deployment. An outcome in one dimension never implies another. Record links, branch, SHA or exact diff, environment, date and owner where applicable; use “unknown” or “not applicable” explicitly. A test pass is valid only for the relevant revision and environment. Preserve old evidence and record superseding revisions rather than silently replacing history.

Git operations, including commit, push, PR, merge and deployment, require applicable user authorisation. A passed test, completed feature or handoff is not authorisation. The project uses stable `main` and `feature/*`, `fix/*`, `docs/*` branches; use PR review practices and CI where applicable, while respecting any explicit owner instruction. Feature Implementation can execute authorised Git operations directly.

## Git event handoff

After each authorised commit, push, PR or merge, send the following to Roadmap Organisation when a permitted communication channel is available; otherwise give the owner a ready-to-forward message. Never claim delivery without confirmation. Roadmap checks available GitHub evidence and updates the central record; absent or inaccessible evidence remains unverified.

```text
Feature / ID:
Branch:
Commit SHA (or exact diff if no commit):
Operation: commit | push | PR | merge
Local or published status:
Link: URL or not applicable
Change summary:
Tests and CI: checks, results, revision/environment; pending or not applicable
Outstanding independent reviews / blockers:
Next action:
```

Chats do not automatically share context. A context pack or handoff identifies the authoritative source, verified facts, assumptions, relevant branch/revision, outstanding decisions and next action. Do not send confidential information through public issues or chat handoffs without appropriate authorisation.
