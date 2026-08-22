# AGENTS.md

This repository is designed to be developed with coding agents, including multi-agent workflows.

## Before making changes

1. Read `README.md`.
2. Read `openwiki/INSTRUCTIONS.md`.
3. Read the relevant files under `docs/`.
4. If OpenWiki-generated documentation exists, start from `openwiki/quickstart.md` and follow links to the relevant architecture, workflow, domain, testing, and source-map pages.
5. Inspect the current implementation before proposing a redesign. Treat code and durable source docs as the current source of truth.

## Development style

Patchbook is implemented phase by phase.

Each phase should establish:

- scope,
- invariants,
- acceptance criteria,
- validation plan,
- expected integration impact,
- known dependencies and blockers.

Do not silently broaden scope. If additional work is discovered, classify it as one of:

- amendment to the current Patch,
- follow-up Patch,
- blocking child Patch,
- major decision requiring escalation.

## Multi-agent development is allowed and encouraged

The repository may be developed by multiple cooperating agents.

Preferred responsibilities:

- **Main Agent / Orchestrator** — owns the project state, phase progression, patch scheduling, delegation, handoffs, dependency handling, and routine gate decisions.
- **Architecture / Lead Agent** — audits the current system and defines scope, invariants, interfaces, acceptance criteria, and migration constraints.
- **Builder Agent** — implements changes, migrates callers, removes obsolete paths when required, and produces local test evidence.
- **Independent Validator** — validates behavior independently, including negative, regression, black-box, and repository-reference checks where appropriate.
- **Reviewer** — reviews the resulting diff, risks, evidence, architectural fit, and unresolved issues without merely trusting the Builder's self-assessment.

Roles may be combined for trivial work, but independent validation/review should be retained for higher-risk changes.

## Phase gate policy

Routine phase advancement belongs to the Main Agent, not the human user.

The Main Agent may automatically close a phase and advance when all required conditions are satisfied, including as applicable:

- implementation complete,
- migration complete,
- obsolete/duplicate flow removed,
- repository search confirms no unintended legacy references,
- unit/integration/regression/negative tests pass,
- independent validation passes,
- reviewer approves,
- integration gate passes,
- no unresolved blocker remains,
- a handoff for the next phase has been recorded.

The Main Agent should return work for repair automatically when these conditions are not met.

## Escalation policy

Escalate to the human only when a decision is materially consequential, such as:

- product direction changes,
- architecture-level changes that alter established invariants,
- substantial scope expansion,
- destructive or difficult-to-reverse operations,
- security/privacy/risk acceptance decisions,
- new paid services or material cost trade-offs,
- conflicting requirements that cannot be resolved from repository context,
- changes that invalidate future phase assumptions or previously accepted contracts.

Do not request human confirmation for routine implementation details, test fixes, review cycles, or normal phase transitions.

## Parallel Patch execution

Multiple Patches may run concurrently when safe.

Prefer one Git branch/worktree per active Patch. Before parallelizing, the Main Agent should inspect:

- expected file overlap,
- data/schema dependencies,
- build/test resource contention,
- dependency order,
- likely merge conflict risk,
- integration requirements.

A Patch passing in isolation does not imply the Phase passes. Concurrent results must still go through the appropriate integration gate.

## Documentation requirements

Durable architectural knowledge should not exist only in chat/session history.

When a change introduces or alters a stable concept, update the relevant source documentation. OpenWiki may then synthesize and maintain navigable agent documentation from the repository.

Do not manually rewrite generated OpenWiki pages as the primary way to change system truth. Prefer changing source code/source docs and regenerating/updating the wiki.

## DeepSeek Harness extension policy

Patchbook should prefer public DeepSeek Harness extension mechanisms:

- Cordis plugins,
- bundles,
- profiles,
- `cordis.patch.yml` layers,
- UI extension surfaces,
- theme/runtime extension points.

Avoid permanent invasive changes to DeepSeek Harness core unless there is no viable extension point. When an upstream extension point is missing, isolate compatibility code and consider an upstream contribution.
