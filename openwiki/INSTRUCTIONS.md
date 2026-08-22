# Patchbook OpenWiki Instructions

This file is the durable, user-authored brief for Patchbook's OpenWiki documentation.

## Documentation goal

Maintain a concise, agent-readable wiki that helps coding agents understand Patchbook before making changes. Prefer linked, source-grounded documentation over long narrative pages.

The wiki should make it easy for an agent to answer:

- What is Patchbook?
- What problem is it solving?
- How does it extend DeepSeek Harness?
- What are the plugin/bundle boundaries?
- What are Project, Phase, Topic, Patch, Decision, Agent Run, Handoff, and Integration Gate?
- How does multi-agent development work?
- How does the Main Agent decide whether to advance a phase?
- When is human escalation required?
- How are multiple Patches run safely in parallel?
- How is multi-project state represented?
- What is source-of-truth documentation versus generated documentation?
- What tests and evidence are required before phase completion?

## Product direction

Patchbook is a notebook-style, multi-agent coding workspace built as an extension layer for DeepSeek Harness.

The product should treat project state, phases, patches, decisions, dependencies, validation, reviews, integration, and handoffs as first-class objects. Chat is one interaction surface, not the long-term source of truth.

The UI direction is an anime/notebook/scrapbook-inspired coding workspace, but visual style must not compromise engineering readability, observability, accessibility, or correctness.

## Architecture preference

Prefer out-of-tree DeepSeek Harness extensions instead of maintaining an invasive fork.

Document clearly:

- Cordis plugin boundaries,
- DeepSeek Harness bundle/profile composition,
- UI extension points,
- theme ownership,
- any compatibility adapter required because an upstream extension point is missing.

If Patchbook eventually requires a core fork, document exactly why the public extension surface was insufficient.

## Multi-agent development

Patchbook itself may be developed using multiple coding agents.

Document the responsibilities and evidence produced by:

- Main Agent / Orchestrator,
- Architecture / Lead Agent,
- Builder,
- Independent Validator,
- Reviewer.

The Main Agent owns routine phase progression. Human escalation is reserved for major/high-impact decisions.

## Phase-by-phase implementation

For each implementation phase, documentation should preserve:

- goal,
- scope,
- current architecture/source of truth,
- invariants,
- acceptance criteria,
- validation plan,
- patch/dependency plan,
- implementation outcome,
- validation/review evidence,
- integration result,
- known limitations,
- handoff to the next phase.

A completed phase should be understandable without replaying its chat history.

## Patch lifecycle

Document Patch behavior as the implementation evolves, including:

- creation from chat, roadmap, inbox, reviews, or discovered work,
- amendments,
- follow-up Patches,
- blocking child Patches,
- dependency/conflict analysis,
- worktree/branch isolation,
- parallel scheduling,
- validation/review cycles,
- integration gates,
- completion and archival.

## Documentation priorities

Prioritize these areas as the codebase grows:

1. Quickstart / repository map.
2. Architecture and plugin composition.
3. Domain model and lifecycle/state diagrams.
4. Multi-agent orchestration workflow.
5. Patch scheduling/concurrency/integration behavior.
6. UI architecture and event-to-visual-state mapping.
7. Testing and validation strategy.
8. Upstream DeepSeek Harness compatibility notes.
9. Source maps for important packages.
10. Operational/development setup.

## Update policy

Generated OpenWiki pages should reflect the repository as implemented, not aspirational features presented as completed behavior.

Clearly distinguish:

- **Current** — implemented and verified,
- **Planned** — accepted direction not yet implemented,
- **Exploratory** — ideas still under evaluation.

Do not erase important architectural decisions merely because old implementation details changed; preserve durable rationale in the appropriate decision/history page while keeping current-state pages accurate.
