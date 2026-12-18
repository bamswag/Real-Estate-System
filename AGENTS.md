# DASSO project instructions

Read [README.md](README.md), [the central roadmap](docs/PROJECT_ROADMAP.md) and [the delivery workflow](docs/WORKFLOW.md) first. For feature work, also read the approved brief and relevant code, SRS, architecture, database and decision records; expand inspection according to risk. Do not treat proposed documentation as implemented functionality.

- Roadmap Organisation owns the central plan and feature-status record. A feature requires explicit owner approval before implementation; significant UI direction also requires design approval. Acceptance requires the required independent verification and explicit owner approval.
- Feature Implementation owns the approved feature end to end. Preserve working behaviour; escalate conflicting requirements, material scope changes and serious safety concerns. No feature work is authorised by this workflow setup.
- Testing is independent of the implementer and reports revision, environment, checks, evidence, blockers and unverified items. Self-review is not independent review. Preserve all applicable security, financial, database, integration, accessibility and release gates.
- Respect the approved four-service architecture, database ownership, business rules and existing release restrictions. Do not invent business rules, introduce unapproved infrastructure or expand MVP scope.
- Use fictional or anonymised data; never commit secrets, real tenant information, signed agreements or private business records. The repository is public. Production data requires approved data handling and operational, tested backups and restoration.
- Git operations require user authorisation in the current task or earlier applicable instructions. Tests passing does not authorise commit, push, PR, merge or deployment. Follow the [Git workflow](docs/PROJECT_ROADMAP.md#101-lightweight-github-workflow); Feature Implementation may perform authorised operations without a mandatory GitHub-chat handoff.
- After an authorised commit, push, PR or merge, follow the [handoff protocol](docs/WORKFLOW.md#git-event-handoff). Chat communication is not automatic; report truthfully whether it was delivered.
- Reuse test evidence only for the same relevant revision and environment. Preserve unrelated working-tree changes. Do not mark planning, implementation, testing, Git, acceptance or deployment states as equivalent.
