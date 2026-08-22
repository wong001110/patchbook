# Patchbook Project Direction

## Positioning

Patchbook is a notebook-style, multi-agent coding workspace and orchestration layer built on DeepSeek Harness.

It is not merely a visual theme for an existing coding agent. The long-term product direction is to make software development state explicit and durable:

- Projects,
- Phases,
- Topics,
- Decisions,
- Patches,
- Agent Runs,
- Validation,
- Reviews,
- Dependencies,
- Integration Gates,
- Handoffs.

Chat remains useful, but it is not the primary information architecture.

## Product hierarchy

```text
Patchbook
├── Desk                     # global multi-project control surface
├── Inbox                    # quick capture and triage
├── Agent Pool               # shared execution/resource visibility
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

## Core concepts

### Project

A durable development workspace with its own source repository, roadmap, project memory, active phases, patches, and execution history.

### Phase

A bounded implementation stage with a goal, scope, invariants, acceptance criteria, validation plan, and completion gate.

### Topic

A discussion/research thread. Topics can remain exploratory and do not automatically become implementation work.

### Decision

A durable architectural/product conclusion extracted from discussion or execution. Important decisions should be available independently of the chat that produced them.

### Patch

A bounded execution unit. A Patch can originate from a Topic, Phase plan, Inbox item, review result, discovered dependency, or another Patch.

A Patch may be amended, queued, blocked, run concurrently, validated, reviewed, integrated, and archived.

### Agent Run

A concrete execution by an agent/role against a Patch or phase activity. Agent state should be observable rather than hidden in terminal logs.

### Handoff

A compact, durable summary emitted when a Phase closes so the next Phase can proceed without replaying historical sessions.

### Integration Gate

The verification stage that checks combined results from one or more approved Patches before the Main Agent closes a Phase.

## Main Agent responsibility

The Main Agent is the operational owner of the project workflow.

It should:

- triage incoming work,
- classify new requests,
- create/schedule Patches,
- choose sequential vs parallel execution,
- delegate to appropriate agents,
- track dependencies and conflicts,
- manage routine review/rework loops,
- maintain Phase checklists,
- evaluate Phase completion evidence,
- generate handoffs,
- advance to the next Phase automatically when safe.

The user is not expected to manually approve every routine transition.

## Human responsibility

Human attention is reserved primarily for high-impact choices:

- product direction,
- major architecture changes,
- large scope changes,
- material cost/provider choices,
- risk/security/privacy acceptance,
- destructive or irreversible operations,
- unresolved requirement conflicts,
- changes that invalidate established downstream assumptions.

## Multi-agent model

Patchbook should support multi-agent execution as a first-class development mode, while avoiding unnecessary agent fan-out for trivial tasks.

Preferred role model:

```text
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
Main Agent Gate
```

Roles may use subordinate/explorer/test agents internally when beneficial. The role model is about responsibility separation, not forcing a fixed number of agents for every task.

## Concurrency

Multiple Patches may run concurrently when dependencies and conflicts allow it.

Preferred execution isolation:

```text
one active Patch
= one branch
+ one Git worktree
+ its own agent execution context
```

The Main Agent acts as the scheduler and should avoid unsafe parallelism when Patches overlap materially.

## UI direction

Patchbook uses an anime/notebook/scrapbook visual language, but the interface should remain a serious development workspace.

Visual metaphors may include:

- notebook pages,
- index tabs,
- sticky notes,
- paper cards,
- stamps,
- tape,
- chibi/character representations for agent roles,
- handwritten accent typography.

Engineering state must remain clear and structured. Decorative elements should not obscure status, diffs, validation evidence, errors, dependencies, or approvals.

## Planned surfaces

### Global Desk

Cross-project view of:

- Needs You,
- active Patches,
- queued/blocked Patches,
- project summaries,
- shared agent/resource pool,
- concurrency/cost information.

### Inbox

Quick capture for ideas, requirements, bugs, and observations. The Main Agent triages each item into the appropriate Project/Phase and classifies it as Topic, Decision, Patch, or Note when possible.

### Project Overview

Shows current Phase, Phase checklist, pinned Decisions, active/queued/blocked Patches, project agents, and recent activity.

### Patch Detail

Shows:

- goal and scope,
- change log/amendments,
- branch/worktree,
- current agent workflow,
- agent-local todos,
- files changed,
- tests/validation,
- review notes,
- dependencies,
- final result.

### Agent / Activity views

Expose what the agents are doing without requiring users to read raw runtime logs. Technical trajectory should still remain inspectable when needed.

## DeepSeek Harness strategy

Patchbook should be developed as an out-of-tree extension/plugin suite whenever practical.

Preferred building blocks include:

- Cordis plugins,
- DeepSeek Harness bundles,
- profiles,
- patch layers,
- UI plugin/slot surfaces,
- theme extension mechanisms.

Compatibility-sensitive integrations should be isolated because DeepSeek Harness is in developer preview and may introduce breaking changes.

## Documentation strategy

Use an OpenWiki-style repository knowledge model:

- source documentation and code establish current truth,
- OpenWiki provides agent-readable linked documentation,
- `openwiki/INSTRUCTIONS.md` preserves the user's durable wiki brief,
- agents consult repository documentation before major changes,
- completed phases leave durable handoffs,
- implemented, planned, and exploratory behavior are clearly distinguished.

## Non-goals for early versions

Early Patchbook development should not attempt to:

- rewrite DeepSeek Harness core,
- implement every possible multi-agent pattern,
- force multi-agent execution for trivial changes,
- hide raw engineering details behind decorative UI,
- build multi-project scheduling before single-project Patch lifecycle is reliable,
- treat aspirational roadmap items as implemented behavior.

## Current implementation order

1. Documentation/source-of-truth foundation.
2. DeepSeek Harness extension proof of concept.
3. Notebook workspace/theme shell.
4. Agent/runtime observability.
5. Patch domain model and lifecycle.
6. Safe Patch concurrency/worktree execution.
7. Multi-agent orchestration and automatic Phase gates.
8. Integration gates and handoffs.
9. Multi-project Desk and shared scheduler.
