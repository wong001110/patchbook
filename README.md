# Patchbook

**Patchbook is a notebook-style, multi-agent coding workspace built as an extension layer for DeepSeek Harness.**

It explores a different way to work with coding agents: project state, phases, patches, decisions, validation, and agent activity are first-class concepts instead of being buried inside chat history.

> Status: early design / architecture stage.

## What Patchbook is

Patchbook is intended to become a DeepSeek Harness plugin/bundle suite that provides:

- A notebook / scrapbook-inspired workspace UI.
- Multi-project development from a global desk.
- Phase-by-phase implementation and progress tracking.
- Patch-based execution units that can run independently or in parallel when safe.
- Multi-agent development workflows with clear role separation.
- A main agent that owns routine orchestration, phase progression, patch scheduling, and handoffs.
- Human escalation only for major product, architecture, scope, cost, risk, or irreversible decisions.
- Observable agent work: plans, tool usage, validation, reviews, dependencies, and integration gates.
- Structured project memory that survives beyond individual chat sessions.

Patchbook is **not** intended to be a fork that permanently patches DeepSeek Harness core. The preferred architecture is an out-of-tree plugin/bundle suite composed through DeepSeek Harness profiles, bundles, Cordis plugins, and patch layers wherever the public extension surface allows it.

## Core product model

```text
Patchbook
├── Desk
│   ├── Needs You
│   ├── Active Patches
│   ├── Queue
│   └── Agent Pool
├── Inbox
│   └── Quick capture / triage
└── Projects
    └── Project
        ├── Overview
        ├── Roadmap
        │   └── Phase
        │       ├── Checklist
        │       ├── Decisions
        │       ├── Patches
        │       └── Handoff
        ├── Topics
        ├── Patches
        ├── Agents
        ├── Files
        └── Activity
```

A **Topic** is for discussion and exploration. A **Patch** is an execution unit. A Patch may be created from chat, a phase plan, a review finding, an inbox item, or another Patch.

## Development model

Patchbook itself is explicitly designed to be developed with **multi-agent collaboration**.

A typical implementation phase may use:

```text
Main Agent / Orchestrator
        ↓
Architecture / Lead Agent
        ↓
Builder Agent
        ↓
Independent Validator
        ↓
Reviewer
        ↓
Main Agent Phase Gate
        ├── PASS → next phase
        ├── FIX  → return to implementation
        └── MAJOR DECISION → escalate to human
```

The Main Agent should autonomously advance to the next phase when the agreed acceptance criteria, validation evidence, review requirements, cleanup checks, and integration gates are satisfied. Routine phase transitions should not require manual approval.

See [`docs/DEVELOPMENT_WORKFLOW.md`](docs/DEVELOPMENT_WORKFLOW.md) for the working contract.

## OpenWiki-first documentation

Patchbook will follow an **OpenWiki-style agent documentation workflow**:

- Documentation lives with the repository.
- Agents should consult repository documentation before making architectural changes.
- Architecture, workflows, domain concepts, source maps, testing expectations, and decisions should be maintained as navigable Markdown knowledge rather than hidden in chat history.
- `openwiki/INSTRUCTIONS.md` is the durable user-authored brief for OpenWiki and should not be treated as generated documentation.
- Generated OpenWiki pages should be refreshed from the codebase and source docs instead of being manually patched as the primary source of truth.

See [`openwiki/INSTRUCTIONS.md`](openwiki/INSTRUCTIONS.md).

## Planned implementation direction

### Phase 0 — Foundation

- Establish source-of-truth docs.
- Define plugin/bundle boundaries.
- Define Patch, Phase, Project, Decision, Agent Run, and Integration Gate contracts.
- Establish development and validation rules.

### Phase 1 — Visual workspace shell

- Notebook visual system and theme tokens.
- Workspace shell and navigation.
- Project selector / library.
- Desk, Inbox, and project overview surfaces.
- Preserve existing DeepSeek Harness behavior underneath.

### Phase 2 — Observability

- Agent cards and status projection.
- Tool/result cards.
- Patch execution timeline.
- Patch detail page.
- Structured activity and trajectory views.

### Phase 3 — Patch orchestration

- Patch queue.
- Dependencies and conflicts.
- Git branch/worktree isolation.
- Safe parallel Patch execution.
- Amendments, follow-up patches, blockers, and resumable execution.

### Phase 4 — Multi-agent development workflow

- Main Agent orchestration.
- Architecture / Lead role.
- Builder role.
- Independent Validator role.
- Reviewer role.
- Automatic phase gates and handoffs.
- Escalation policy for high-impact decisions.

### Phase 5 — Integration and project-scale automation

- Integration branches / integration gates.
- Cross-patch regression validation.
- Multi-project scheduling.
- Global agent/resource pool.
- Cost and concurrency controls.

The roadmap is expected to evolve as DeepSeek Harness itself is currently in developer preview.

## Design principles

1. **Project state over chat history.** Chat is an interface, not the source of truth.
2. **Simple tasks stay simple.** Multi-agent workflows are used only when they add value.
3. **One Patch, one isolated execution context.** Prefer branch/worktree isolation for concurrent work.
4. **Independent validation matters.** The implementer should not be the sole verifier.
5. **Phase completion requires evidence.** Passing a Patch does not automatically mean an integrated Phase passes.
6. **Main Agent owns routine progression.** Human attention is reserved for consequential decisions.
7. **Extend, do not unnecessarily fork.** Prefer DeepSeek Harness plugins, bundles, profiles, and patch layers.
8. **Docs are agent-readable infrastructure.** Keep architecture and workflow knowledge current.

## References

See [`docs/REFERENCES.md`](docs/REFERENCES.md) for the current technical references and upstream materials that inform Patchbook.

## License

License has not been selected yet for Patchbook-specific code. Upstream projects and referenced materials retain their own licenses.
