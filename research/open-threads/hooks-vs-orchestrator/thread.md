# Thread: Hooks + Orchestrator as Complements

## Thesis
Environment hooks (git hooks, CI, cursor rules) and orchestrator agents (top-level agent that delegates and reviews) are complements, not substitutes. Hooks handle structural compliance; orchestrators handle semantic validation. A repo setup that uses both will produce better agent outcomes than either alone.

## Status
Open -- thesis stated, enforcement mechanisms researched, not yet experimentally tested.

Started: 2026-04-05
Last updated: 2026-04-05

---

## Background

Spun out from [repo-setup](../repo-setup/thread.md) Discovery 2.

### The core argument

| | Hooks | Orchestrator |
|---|---|---|
| Structural compliance | Strong | Overkill |
| Semantic validation | Cannot do this | Strong |
| Reliability | Deterministic | Probabilistic |
| Cost per check | Near zero | Token-expensive |
| Adaptability | Rigid | Flexible |
| Novel situations | Blind | Handles well |

Hooks verify form (does a spec file exist? do tests pass?). The orchestrator verifies meaning (does the implementation match the user's intent?). Neither alone covers both.

### Arguments against the thesis

- The orchestrator's review is itself fallible -- you're replacing one reliability problem with another.
- For simple tasks, the orchestrator's coordination overhead exceeds the value.
- If the orchestrator passes full context to the sub-agent, the spec becomes redundant and the orchestrator adds only review value -- which a human already provides.

---

## Discovery 4: The enforcement spectrum has four levels

Research into Claude Code, opencode, and Cursor reveals enforcement isn't binary (advisory vs. blocking). There are four distinct levels, each with different tradeoffs.

### Level 1: Advisory (agent sees it, may ignore)

AGENTS.md, CLAUDE.md, cursor rules (.mdc). The instruction is in the agent's context window. Anthropic's own documentation acknowledges ~80% compliance. Fine for style preferences; insufficient for critical constraints.

### Level 2: Injection hooks (reminder at a specific moment)

Fire at a lifecycle event and inject a message into context. More reliable than a static file because the reminder arrives at the right moment. Still advisory -- the agent can ignore it.

**Claude Code**: PostToolUse prompt hooks. After every file edit, an LLM evaluates a question and the result is fed to the agent.

**opencode gap**: `tool.execute.after` can intercept but currently cannot inject messages back into the AI conversation. There is an open feature request (issue #17412) and a PR (#19519) to add an `output.inject` field. Without this, opencode hooks can block or modify tool calls but cannot remind the agent of anything.

### Level 3: Blocking hooks (deterministic enforcement)

Fire at a lifecycle event and stop the agent if a condition isn't met. 100% enforcement for whatever the check covers.

**Claude Code**: Exit code 2 from any hook blocks the action. The agent is told why (via stderr). The `Stop` hook is particularly powerful -- if it exits 2, the agent continues working instead of finishing. This is post-task enforcement.

**opencode**: `throw new Error()` in `tool.execute.before` blocks the tool call. However, `session.idle` is currently fire-and-forget -- there is no blocking post-task hook yet. A `session.stopping` hook has been proposed (issue #16598, draft PR #16626) but is not shipped.

**Cursor**: `.cursor/hooks.json` with a `stop` hook was recently documented. Limited compared to Claude Code but exists.

**Git pre-commit hooks**: Universal across all tools. Block commits if conditions aren't met. Caveat: agents can bypass with `--no-verify`. The `block-no-verify` npm package solves this by intercepting the flag before the shell command runs.

### Level 4: Agent hooks (intelligent enforcement)

Spawn a sub-agent with tool access (Read, Grep, Glob) to review the agent's work before allowing it to proceed. This is the orchestrator pattern built into the hook system.

**Claude Code**: `"type": "agent"` handler on any hook event. The sub-agent can read files, search code, make semantic judgments. Used on `Stop` to verify all tasks are complete before the agent finishes.

**opencode**: Reactive sub-agent spawning from hooks is proposed (issue #20387) but not shipped. Would add an `agent` option to `tool.execute.before` output to pause execution, create a child session, run analysis, and inject results.

**Cursor**: Not available.

### Implication for the thesis

Agent hooks (Level 4) blur the line between hooks and orchestrator. Claude Code's `Stop` hook with `"type": "agent"` is essentially a post-implementation reviewer that's deterministically triggered -- combining the reliability of hooks with the semantic capability of an orchestrator. This suggests the "hybrid" isn't just hooks + a separate orchestrator; the hook system itself can embed orchestration.

---

## Discovery 5: Practical enforcement patterns for workflow steps

Given the enforcement spectrum, here's how each step of the 12-step workflow can be automated without relying on agent discipline:

| Workflow step | Enforcement mechanism | Level |
|---|---|---|
| Agent reads AGENTS.md | SessionStart hook injects key context | 2 (Injection) |
| Agent creates a spec before implementing | PreToolUse on Edit: block if no spec file exists | 3 (Blocking) |
| Agent runs tests after changes | PostToolUse on Edit: auto-run test suite | 3 (Blocking) |
| Agent follows architecture | PreToolUse on Write: check file path against allowed structure | 3 (Blocking) |
| Agent updates docs when source changes | Pre-commit hook: block if src/ changed but docs/ didn't | 3 (Blocking) |
| Agent self-reviews before finishing | Stop hook with agent type: spawn reviewer sub-agent | 4 (Agent) |
| Post-merge cleanup | CI/post-merge GitHub Action: automated, agent not involved | Automation |

The pattern: **the agent implements freely; the environment enforces everything else.**

---

## Tool comparison (detailed)

Full comparison in [agent-enforcement-mechanisms.md](../../reference/agent-enforcement-mechanisms.md).

| Capability | Cursor | Claude Code | opencode |
|---|---|---|---|
| Advisory rules | .mdc rules | CLAUDE.md | AGENTS.md |
| Injection reminders | Not mid-task | PostToolUse prompt hooks | Proposed (issue #17412) |
| Blocking hooks | .cursor/hooks.json (limited) | PreToolUse/Stop exit 2 | tool.execute.before throw |
| Agent-level review hooks | Not available | Stop + agent type | Proposed (issue #20387) |
| Post-task enforcement | Not available | Stop hook (exit 2 = keep going) | session.idle (fire-and-forget) |
| Custom tools | Not available | Built-in | .opencode/tools/ + plugin tool registration |
| Custom agents | Sub-agents via Task tool | Subagents + Agent Teams | .opencode/agents/ with per-agent tool/permission config |
| MCP integration | Built-in | Built-in | opencode.jsonc + toolbox plugin |

---

## Updated experiment design

Given Discovery 4, the experiment should test across enforcement levels, not just "hooks vs. orchestrator":

**Conditions (revised):**
1. Advisory only (AGENTS.md / rules, no hooks)
2. Blocking hooks only (pre-commit, PreToolUse blocking)
3. Agent hooks only (Stop hook with agent reviewer)
4. Full hybrid (blocking hooks for structure + agent hook for intent)
5. Control (no guidance at all)

---

## Open Questions

1. What test repo and feature should we use for the experiment?
2. How do we control for variance in LLM outputs across runs?
3. Does Claude Code's agent hook on Stop make a standalone orchestrator redundant?
4. How do we handle the cross-tool portability problem? (hooks configured for Claude Code don't work in Cursor)

---

## Reference Material
- [user-agent-workflow.md](../../reference/user-agent-workflow.md) -- The 12-step workflow that motivated this investigation.
- [opencode-AGENTS.md](../../reference/opencode-AGENTS.md) -- Example of a production repo's agent guidance.
- [agent-enforcement-mechanisms.md](../../reference/agent-enforcement-mechanisms.md) -- Detailed reference on enforcement mechanisms across Cursor, Claude Code, and opencode.
