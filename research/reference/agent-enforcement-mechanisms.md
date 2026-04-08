# Agent Enforcement Mechanisms: Reference

Detailed comparison of enforcement mechanisms across Cursor, Claude Code, and opencode. Compiled 2026-04-05.

---

## Cursor

### Advisory: Rules (.mdc files)

Cursor rules are `.mdc` files in `.cursor/rules/` with YAML frontmatter. They can be always-apply or glob-scoped to specific file patterns. Content is injected into the agent's context at session start.

```yaml
---
description: TypeScript conventions
globs: "**/*.ts"
alwaysApply: false
---
# Rules here
```

Compliance is advisory (~80%). The agent sees the rules but can choose to ignore them.

### Hooks: .cursor/hooks.json

Cursor recently introduced a hooks system. Configuration lives in `.cursor/hooks.json`:

```json
{
  "version": 1,
  "hooks": {
    "stop": [{ "command": "bun run .cursor/hooks/grind.ts" }]
  }
}
```

The `stop` hook runs when the agent tries to finish. If it exits non-zero, the agent continues iterating. This enables a "keep grinding until tests pass" pattern.

Cursor hooks are less mature than Claude Code's. Limited documentation on available lifecycle events beyond `stop` and `beforeShellExecution`.

### Skills

Cursor Skills (`.cursor/skills/SKILL.md`) package domain knowledge and workflows that agents load dynamically. Skills can include hooks in their frontmatter. Currently available on the nightly release channel.

### Limitations

- No mid-execution hooks (can't intercept individual tool calls)
- No injection hooks (can't remind the agent mid-task)
- No agent-type hooks (can't spawn a reviewer)
- The Task tool (sub-agents) is the only way to get mid-task orchestration

---

## Claude Code

### Advisory: CLAUDE.md

Similar to AGENTS.md. Placed in project root. Content is included in the agent's context. ~80% compliance.

### Hooks: .claude/settings.json

The most comprehensive hook system of the three tools. Configured in `.claude/settings.json` (project-level, committable to git) or `~/.claude/settings.json` (personal).

**12+ lifecycle events:**

| Event | When it fires | Can block? |
|-------|--------------|------------|
| SessionStart | Session begins or resumes | No |
| SessionEnd | Session ends | No |
| UserPromptSubmit | Before user prompt is processed | Yes |
| PreToolUse | Before a tool executes | Yes (exit 2) |
| PermissionRequest | Agent requests permission | Yes |
| PostToolUse | After a tool succeeds | No (but can inject context) |
| PostToolUseFailure | After a tool fails | No |
| Stop | Agent finishes responding | Yes (exit 2 = keep going) |
| PreCompact | Before context compaction | No |
| PostCompact | After compaction completes | No |
| SubagentStart | When Task tool spawns a subagent | Yes |
| SubagentStop | When subagent completes | No |
| TaskCreated | When a task is created | Yes (rolls back) |
| TaskCompleted | When a background task completes | No |
| FileChanged | File changes on disk (async) | No |
| CwdChanged | Working directory changes | No |
| ConfigChange | Config file changes | Yes (blocks the change) |

**Four handler types:**

1. **Command** -- Run a shell script. JSON event data on stdin. Exit 0 = pass, exit 2 = block.
2. **HTTP** -- POST to an endpoint, receive JSON back. For remote validation services.
3. **Prompt** -- Send to an LLM for evaluation. Returns `{"ok": true/false, "reason": "..."}`.
4. **Agent** -- Spawn a sub-agent with tool access (Read, Grep, Glob). Can explore the codebase before deciding. Most powerful but slowest.

**Matchers** filter when hooks fire. Regex against tool name (for PreToolUse/PostToolUse) or session type (for SessionStart).

**Example -- auto-lint after every edit:**
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/lint-check.sh",
        "timeout": 600,
        "statusMessage": "Running linter..."
      }]
    }]
  }
}
```

**Example -- block destructive git commands:**
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": ".claude/hooks/block-destructive.sh"
      }]
    }]
  }
}
```

**Example -- agent reviewer on Stop:**
```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{
        "type": "agent",
        "prompt": "Review all changed files. Verify tests exist for new code and documentation is updated. Return {\"ok\": false, \"reason\": \"...\"} if any check fails.",
        "timeout": 60
      }]
    }]
  }
}
```

**Async hooks:** Add `"async": true` to run hooks in the background without blocking the agent.

**Hook locations and precedence:**
1. `~/.claude/settings.json` -- personal, all projects
2. `.claude/settings.json` -- project-level, committable
3. Managed policy settings -- organization-wide, admin-controlled
4. Plugin/Skill frontmatter -- scoped to component lifetime

---

## opencode

### Advisory: AGENTS.md

opencode reads `AGENTS.md` from the project root (falls back to `CLAUDE.md` for Claude Code compatibility). Content is injected into agent context. Also supports global rules at `~/.config/opencode/AGENTS.md`.

Can also specify additional instruction files via `opencode.jsonc`:
```json
{
  "instructions": ["CONTRIBUTING.md", "docs/guidelines.md", ".cursor/rules/*.md"]
}
```

All instruction files are combined with AGENTS.md.

### Plugin system

Plugins are TypeScript/JavaScript modules. Place in `.opencode/plugins/` (project) or `~/.config/opencode/plugins/` (global). Configure in `opencode.jsonc`:

```json
{
  "plugin": ["./my-plugin.ts", "@company/opencode-plugin"]
}
```

npm plugins are auto-installed via Bun at startup.

**Plugin context:** Every plugin function receives `{ client, project, directory, worktree, $ }` where `$` is Bun's shell API.

**Full event list:**

| Category | Events |
|----------|--------|
| Command | `command.executed` |
| File | `file.edited`, `file.watcher.updated` |
| Permission | `permission.asked`, `permission.replied` |
| Server | `server.connected` |
| Session | `session.created`, `session.compacted`, `session.deleted`, `session.diff`, `session.error`, `session.idle`, `session.status`, `session.updated` |
| Todo | `todo.updated` |
| Shell | `shell.env` |
| Tool | `tool.execute.before`, `tool.execute.after` |
| TUI | `tui.prompt.append`, `tui.command.execute`, `tui.toast.show` |

**Hook handlers:**

`tool.execute.before` -- Intercept before any tool call. Can modify args or throw to block.
```typescript
"tool.execute.before": async (input, output) => {
  if (input.tool === "bash" && output.args.command.includes("rm -rf")) {
    throw new Error("Blocked: destructive command")
  }
  if (input.tool === "bash") {
    output.args.command = escape(output.args.command)  // modify args
  }
}
```

`tool.execute.after` -- React after any tool call completes. Currently cannot inject messages into the AI conversation (fire-and-forget for the AI).
```typescript
"tool.execute.after": async (input) => {
  if (input.tool === "edit") {
    await client.app.log("info", `File edited: ${input.args.filePath}`)
  }
}
```

`event` -- Subscribe to any event from the event list above.
```typescript
event: async ({ event }) => {
  if (event.type === "session.idle") {
    await $`osascript -e 'display notification "Done!" with title "opencode"'`
  }
}
```

`chat.params` -- Modify chat parameters per-agent.
```typescript
"chat.params": async (input, output) => {
  if (input.agent === "reviewer") {
    output.temperature = 0.1
  }
}
```

`experimental.session.compacting` -- Customize what context survives compaction. Inject state that should persist across long sessions.
```typescript
"experimental.session.compacting": async (input, output) => {
  output.context.push("## Current task status\n- Phase 2 of 5 complete")
}
```

### Custom tools

Define in `.opencode/tools/` (project) or `~/.config/opencode/tools/` (global). Filename becomes tool name.

```typescript
import { tool } from "@opencode-ai/plugin"

export default tool({
  description: "Query the project database",
  args: {
    query: tool.schema.string().describe("SQL query to execute"),
  },
  async execute(args, context) {
    const { agent, sessionID, directory, worktree } = context
    // implementation
    return "result"
  }
})
```

Can override built-in tools by using the same name. Can write tool logic in any language (shell out to Python, etc.).

Plugins can also register tools dynamically via the `tool` export:
```typescript
export const MyPlugin: Plugin = async (ctx) => ({
  tool: {
    my_custom_tool: tool({ description: "...", args: {...}, execute: async (args) => "..." })
  }
})
```

### Custom agents

Define in `.opencode/agents/` (project) or `~/.config/opencode/agents/` (global). Markdown files with YAML frontmatter:

```markdown
---
description: Reviews code for quality and best practices
mode: subagent
model: anthropic/claude-sonnet-4-20250514
temperature: 0.1
tools:
  write: false
  edit: false
  bash: false
---

You are a code reviewer. Focus on security, performance, and maintainability.
Provide constructive feedback without making direct changes.
```

Also configurable in `opencode.jsonc`:
```json
{
  "agent": {
    "reviewer": {
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-20250514",
      "tools": { "write": false, "edit": false }
    }
  }
}
```

Agent modes: `primary` (user can switch to via Tab) or `subagent` (spawned by task tool).

Per-agent permissions:
```yaml
permission:
  skill:
    "*": allow
    "internal-*": deny
  tool:
    "browser": ask
```

### MCP integration

Configure MCP servers in `opencode.jsonc` or via the `opencode-toolbox` plugin for on-demand tool loading (keeps context small by only loading tool schemas when searched for).

### Known gaps (as of April 2026)

1. **Cannot inject AI-visible messages from hooks.** `tool.execute.after` is fire-and-forget for the AI. Issue #17412, PR #19519 proposes `output.inject` field. Without this, hooks can't remind the agent of anything.

2. **No blocking post-task hook.** `session.idle` fires but the return promise is not awaited. Issue #16879 proposes `event.sync` for blocking idle handlers. `session.stopping` hook proposed in issue #16598 (draft PR #16626) but not shipped.

3. **No agent-type hooks.** Cannot spawn a sub-agent from a hook to review work. Issue #20387 proposes adding an `agent` option to `tool.execute.before` output. Not shipped.

4. **Subagent hook propagation was broken.** `tool.execute.before` didn't fire for subagent tool calls (issue #5894). Fixed via PRs #7473 and #13521 (centralized hook dispatch). Now works.

---

## Git hooks (universal)

Work regardless of which AI coding tool is used.

**Pre-commit:** Runs before `git commit`. Exit 1 blocks the commit.
```bash
#!/bin/bash
# Block commits without test changes when source changes
src=$(git diff --cached --name-only | grep '^src/' || true)
tests=$(git diff --cached --name-only | grep '^tests/' || true)
if [[ -n "$src" && -z "$tests" ]]; then
  echo "Source changed but no tests updated." >&2
  exit 1
fi
```

**Bypassing:** Agents can use `git commit --no-verify` to skip hooks. Mitigations:
- Claude Code: PreToolUse hook on Bash that blocks `--no-verify` flag
- Cursor: `.cursor/hooks.json` with `beforeShellExecution`
- npm package `block-no-verify` handles detection

**Setup:** `git config core.hooksPath scripts/hooks` -- repo-portable, no onboarding step can forget.

---

## Summary: what each tool can and cannot enforce

| Capability | Cursor | Claude Code | opencode |
|---|---|---|---|
| Advisory rules (context injection) | .mdc rules | CLAUDE.md | AGENTS.md + instructions config |
| Injection reminders (mid-task) | No | PostToolUse prompt type | Proposed (#17412) |
| Block tool calls | No | PreToolUse exit 2 | tool.execute.before throw |
| Block agent from finishing | .cursor/hooks.json stop | Stop exit 2 | Proposed (#16598) |
| Agent-as-reviewer hook | No | Stop + agent type | Proposed (#20387) |
| Custom tools | No | Built-in | .opencode/tools/ + plugin SDK |
| Custom agents (per-project) | No | Subagents + Agent Teams | .opencode/agents/ + opencode.jsonc |
| Per-agent tool/permission control | No | Per-agent config | Per-agent tools + permission config |
| MCP integration | Built-in | Built-in | opencode.jsonc + toolbox plugin |
| Compaction control | No | PreCompact/PostCompact | experimental.session.compacting |
| Async/background hooks | No | async: true | Event subscriptions are async |

---

## Sources

- Claude Code hooks reference: https://code.claude.com/docs/en/hooks
- Claude Code hooks guide: https://dev.to/vibehackers/claude-code-hooks-subagents-power-features-the-complete-guide-2026-c71
- opencode plugins docs: https://dev.opencode.ai/docs/plugins
- opencode custom tools docs: https://dev.opencode.ai/docs/custom-tools
- opencode agents docs: https://opencode.ai/docs/agents
- opencode rules docs: https://open-code.ai/docs/en/rules
- opencode issue #17412 (inject messages): https://github.com/anomalyco/opencode/issues/17412
- opencode issue #20387 (agent hooks): https://github.com/anomalyco/opencode/issues/20387
- opencode issue #5894 (subagent bypass fix): https://github.com/anomalyco/opencode/issues/5894
- Cursor agent best practices: https://cursor.com/blog/agent-best-practices
- "I Built the Guardrails Into the Repo": https://dev.to/wilddog64/i-built-the-guardrails-into-the-repo-not-the-prompt-4n3l
