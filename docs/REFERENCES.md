# References

This page records upstream systems and documentation that currently inform Patchbook's architecture and development approach.

## DeepSeek Harness

Patchbook is planned as an out-of-tree extension layer for DeepSeek Harness rather than a permanently invasive fork.

Relevant upstream concepts:

- DeepSeek Harness is built on Cordis and treats the model adapter, tool registry, session log, agent loop, and other capabilities as plugins.
- A running Harness profile is composed from ordered bundles plus profile/home patch layers.
- Bundles are distributable configuration/plugin layers; profiles are runnable compositions.
- Out-of-tree bundles can be installed into a profile.
- The Web UI has its own theme/styling ownership rules and extension architecture.
- DeepSeek Harness is currently in developer preview, so Patchbook should isolate compatibility-sensitive code.

Primary references:

- DeepSeek Harness repository: https://github.com/deepseek-ai/deepseek-harness
- Architecture: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md
- Publishing bundles/plugins: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/publish.md
- Bundle model: https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/bundle/README.md
- Web UI styling: https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/web-styling.md

## OpenWiki

Patchbook intends to use an OpenWiki-style repository documentation workflow: agent-readable Markdown knowledge lives with the codebase, generated wiki content is grounded in source state, and durable repository instructions live separately from generated documentation.

Relevant upstream concepts:

- OpenWiki maintains repository documentation under `openwiki/`.
- `openwiki/INSTRUCTIONS.md` is a user-authored repository brief and is not treated as normal generated documentation.
- Root `AGENTS.md`/`CLAUDE.md` integration can direct coding agents to consult the wiki before changing the codebase.
- OpenWiki's agent workflow grounds runs in repository/Git state and maintains update metadata.
- Documentation is intended to cover architecture, workflows, domain concepts, operations, integrations, testing guidance, and source maps.

Primary references:

- OpenWiki repository: https://github.com/langchain-ai/openwiki
- Quickstart: https://github.com/langchain-ai/openwiki/blob/main/openwiki/quickstart.md
- Agent workflow: https://github.com/langchain-ai/openwiki/blob/main/openwiki/agent/workflow.md
- Development guide: https://github.com/langchain-ai/openwiki/blob/main/DEVELOPMENT.md
- Example agent entry instructions: https://github.com/langchain-ai/openwiki/blob/main/CLAUDE.md

## Git worktrees

Patchbook's planned parallel Patch execution uses isolated working directories as a core safety mechanism. The preferred model is one branch/worktree per concurrently mutating Patch, followed by an explicit integration gate.

Reference:

- Git worktree documentation: https://git-scm.com/docs/git-worktree

## Reference policy

References describe upstream behavior and inspiration; they do not imply that every planned Patchbook feature already exists upstream.

When an implementation phase begins:

1. verify current upstream behavior,
2. record the exact extension point/API relied upon,
3. distinguish public/stable APIs from preview/internal behavior,
4. document compatibility assumptions,
5. avoid copying upstream implementation when composition or a plugin boundary is sufficient.
