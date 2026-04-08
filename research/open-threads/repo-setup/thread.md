# Thread: Repo Scaffolding for Agent-Driven Development

## Goal
Create a reproducible set of instructions that generates the scaffolding for a new repo so that agents can operate in it effectively. The instructions must also work for existing codebases with docs and code.

## Question
What is the minimal set of files, conventions, and structure that a repo needs -- and what is the process for generating it?

## Status
Open -- actively investigating.

Started: 2026-04-05
Last updated: 2026-04-05

---

## Discovery 1: Agents won't follow a multi-step meta-process voluntarily

### Context
The gathered research ([user-agent-workflow.md](../../reference/user-agent-workflow.md)) describes a 12-step workflow: read AGENTS.md, check product specs, check architecture, create a product spec, create an execution plan, implement, self-review, update docs, open PR, etc.

### Observation
Agents are focused on solving the immediate task. Once enough context is in the context window to implement, the agent implements. It has no self-interest in externalizing its understanding to documentation -- that understanding is already in its working memory.

This creates two problems:
1. The human becomes a project manager enforcing process steps -- the opposite of the productivity gain.
2. Documentation steps (specs, exec plans, post-merge cleanup) exist for persistence and coordination (future sessions, other agents, human review), but the current agent gains nothing from producing them.

### Conclusion
You cannot rely on agent discipline to follow steps it has no incentive to follow. The meta-process must be externalized from the implementing agent. This means the scaffolding we generate shouldn't prescribe a long agent workflow -- it should set up the environment and tooling to handle the meta-process.

---

## Discovery 2: Two approaches to externalizing the meta-process

Spun out into its own thread: [hooks-vs-orchestrator](../hooks-vs-orchestrator/thread.md)

Summary: Environment hooks (deterministic, structural checks) and orchestrator agents (semantic, intent-level review) are complements, not substitutes. The scaffolding may need to support both.

---

## Discovery 3: Enforcement capabilities vary significantly by tool

### Cursor
- Injection at start only (cursor rules). Agent can ignore them.
- No mid-execution or post-task enforcement.
- Orchestrator pattern (sub-agents) is the only mid-task control.

### opencode
- `tool.execute.before/after` hooks fire on every tool call -- real mid-execution enforcement.
- `session.idle` fires post-task.
- Plugin system allows arbitrary TypeScript logic.

### Implication
The scaffolding process may need to be tool-aware. A universal set of instructions won't cover enforcement -- that depends on what the tool supports.

---

## Open Questions

1. What is the minimal file set for the scaffolding? (AGENTS.md is clear; what else is truly needed vs. nice-to-have?)
2. Should the scaffolding instructions be a script, a prompt, or a template repo?
3. How do you adapt the scaffolding for an existing codebase that already has its own structure?

---

## Reference Material
- [user-agent-workflow.md](../../reference/user-agent-workflow.md) -- Gathered research on agent-driven development patterns. Source material, not authoritative.
- [opencode-AGENTS.md](../../reference/opencode-AGENTS.md) -- Real-world AGENTS.md from the opencode project. Example of how a production repo structures agent guidance.
