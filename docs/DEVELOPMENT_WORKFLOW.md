# Development Workflow

Patchbook is developed phase by phase. The process is designed for agent-led execution with selective human escalation.

## Operating model

```text
Human
  ↑ major decisions only
Main Agent / Orchestrator
  ↓
Architecture / Lead
  ↓
Builder
  ↓
Independent Validator
  ↓
Reviewer
  ↓
Main Agent Phase Gate
  ├─ PASS → handoff → next phase
  ├─ FIX  → rework loop
  └─ MAJOR DECISION → human
```

The Main Agent is responsible for routine delivery flow and may advance phases autonomously when the phase contract is satisfied.

## Phase contract

Before implementation starts, establish:

- phase goal,
- in-scope and out-of-scope work,
- current implementation/source of truth,
- architectural invariants,
- interfaces/contracts affected,
- acceptance criteria,
- validation strategy,
- expected migrations/cleanup,
- dependency and integration risks.

## Recommended phase sequence

1. Audit the current implementation.
2. Confirm source of truth and invariants.
3. Define/refresh phase architecture and scope.
4. Define acceptance criteria and validation plan.
5. Split work into Patches.
6. Analyze Patch dependencies and safe concurrency.
7. Implement through Builder agents.
8. Migrate callers and remove obsolete/duplicate flows when required.
9. Search for remaining unintended references.
10. Run local tests and deterministic checks.
11. Run independent validation, including negative/regression scenarios.
12. Review implementation, evidence, risks, and architectural fit.
13. Integrate concurrent Patches and run integration/regression gates.
14. Main Agent decides PASS, FIX, or ESCALATE.
15. Generate/update the phase handoff.
16. Advance to the next phase automatically on PASS.

## Patch model

A Patch is an executable development unit. It does not need to originate from chat.

A Patch may be created from:

- a Topic discussion,
- a roadmap/phase plan,
- Inbox/quick capture,
- a reviewer finding,
- a discovered dependency,
- another Patch.

During execution, new input is classified as:

### Amendment

Small, directly related work that belongs inside the current Patch. Update the Patch scope and acceptance criteria explicitly; retain a change log.

### Follow-up Patch

Related but independent work that does not block the current Patch. Add it to the queue and let current work continue.

### Blocking child Patch

Required prerequisite work discovered during execution. Pause the parent only when necessary, complete the blocker, then resume.

### Major decision

A change that alters product direction, established architecture, major scope, risk/cost posture, or future-phase assumptions. Escalate to the human.

## Parallel execution

Multiple Patches may execute concurrently when the Main Agent determines it is safe.

Preferred isolation:

```text
Patch = dedicated Git branch + dedicated Git worktree
```

Before parallelizing, evaluate:

- likely file overlap,
- schema/data dependencies,
- logical sequencing,
- shared generated artifacts,
- test/build resource contention,
- migration order,
- merge-conflict probability,
- integration risk.

Represent explicit dependencies between Patches. Do not parallelize merely because spare agents exist.

## Integration gate

A Patch passing alone is not enough to mark a Phase complete.

When multiple Patches contribute to one Phase:

1. integrate approved Patch results into the appropriate integration target,
2. resolve conflicts deliberately,
3. run integration tests,
4. run regression checks,
5. re-run validation/review where integration changed behavior,
6. ensure no unresolved blocker remains.

Only then may the Main Agent close the Phase.

## Phase checklist behavior

Phase checklists are durable development contracts, not an agent scratchpad.

Each item should have a measurable completion condition where practical. The Main Agent may mark an item complete when sufficient evidence exists.

Agent-local todos are temporary execution details and should not be confused with the Project/Phase checklist.

## Human escalation

The human should normally be interrupted only for consequential decisions, including:

- product behavior choices with meaningful user impact,
- architecture changes that overturn established decisions,
- substantial scope growth,
- destructive/irreversible operations,
- material security/privacy concerns,
- paid-provider/cost decisions,
- ambiguous or conflicting requirements without a repository-grounded answer,
- decisions that invalidate downstream phase assumptions.

Normal coding choices, test repairs, review fixes, agent retries, checklist updates, and phase transitions belong to the Main Agent.

## Handoff

Every completed Phase should leave a compact handoff containing:

- what was completed,
- key architectural decisions,
- important changed areas,
- validation/review evidence,
- remaining limitations/debt,
- contracts/invariants the next Phase must preserve,
- recommended next Phase context.

The next Phase should consume the Project summary + latest relevant handoff + current source, rather than replaying all historical chat.

## Multi-agent repository development

This repository explicitly permits and encourages multi-agent development. Agents should cooperate through clear responsibility boundaries and shared durable state. Avoid having multiple agents concurrently mutate the same working tree unless a specific controlled workflow requires it.
