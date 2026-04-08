# Agent Modes

## Question

How do opencode agent modes work, and what does this mean for repo setup? Can custom agent modes improve agent-driven development workflows?

## Discoveries

### 1. Two types of agents: primary and subagent

OpenCode distinguishes between **primary agents** (interactive, user-facing) and **subagents** (invoked programmatically or via @ mention).

- **Primary agents**: The main assistants you interact with directly. Switched via **Tab key** or `switch_agent` keybind. Built-in: **Build** (full tools) and **Plan** (read-only, file edits and bash set to `ask`).
- **Subagents**: Specialized assistants invoked by primary agents for specific tasks, or manually via `@mention`. Built-in: **General** (full tool access, for multi-step research) and **Explore** (read-only, fast codebase search).

The `mode` config option controls this: `primary`, `subagent`, or `all`.

### 2. Agents are fully configurable via JSON or Markdown

Each agent can be configured with:

| Option | Purpose |
|--------|---------|
| `description` | What the agent does and when to use it (required) |
| `mode` | `primary`, `subagent`, or `all` |
| `model` | Override the model for this agent |
| `prompt` | Custom system prompt (file reference or inline) |
| `temperature` | Response randomness (0.0-1.0) |
| `top_p` | Alternative randomness control |
| `steps` | Max agentic iterations before forced text-only response |
| `permission` | Fine-grained tool access (`ask`/`allow`/`deny`) |
| `color` | UI color for the agent |
| `hidden` | Hide from @ autocomplete (subagents only) |

Agents can be defined in:
- `opencode.json` under the `agent` key
- Markdown files in `~/.config/opencode/agents/` (global) or `.opencode/agents/` (per-project)
- Created interactively via `opencode agent create`

### 3. Permission system is per-agent with glob patterns

Permissions control tool access at a fine-grained level:
- `edit`: `ask` / `allow` / `deny`
- `bash`: `ask` / `allow` / `deny`, with glob patterns for specific commands (e.g., `"git status *": "allow"`)
- `webfetch`: `ask` / `allow` / `deny`
- `task`: glob patterns controlling which subagents can be invoked

The Plan agent uses `ask` for file edits and bash by default -- it can suggest changes but requires approval. Build has everything set to `allow`.

### 4. Per-project agents enable workflow-specific setups

Agents defined in `.opencode/agents/` are project-specific. This means a repo can ship purpose-built agents tailored to its workflow -- e.g., a "test runner" agent, a "docs writer" agent, or a "security auditor" agent.

This is a powerful mechanism for repo setup: instead of just `AGENTS.md` instructions, a repo can provide fully-configured agents with specific prompts, tool restrictions, and model preferences.

### 5. Subagent orchestration via task permissions

Primary agents can invoke subagents through the Task tool. The `permission.task` option controls which subagents an agent can invoke, using glob patterns. Rules are evaluated in order, last matching rule wins.

Example: an "orchestrator" primary agent that can only invoke `orchestrator-*` subagents:
```json
{
  "permission": {
    "task": {
      "*": "deny",
      "orchestrator-*": "allow"
    }
  }
}
```

### 6. The switching UX

- **Tab key** cycles between primary agents during a session
- **@ mention** invokes subagents inline in a message
- `default_agent` config sets which agent starts by default
- Navigation between parent/child sessions uses leader key combinations

## Arguments

### Agent modes are a repo-setup primitive

If a repo can ship `.opencode/agents/*.md` files alongside `AGENTS.md`, this changes the repo-setup calculus. Instead of relying purely on prompt instructions, repos can enforce tool restrictions, model choices, and orchestration patterns through agent configuration.

### Custom agents complement but don't replace AGENTS.md

`AGENTS.md` provides general orientation (file map, conventions, constraints). Custom agents provide task-specific behavior (tool access, prompts, model). Both are needed -- AGENTS.md is the "what and why", agents are the "how".

## Open Questions

1. **How do custom agents interact with AGENTS.md?** Does the agent's custom prompt override or supplement AGENTS.md instructions?
2. **What are the best practices for per-project agents?** Which agent archetypes (reviewer, tester, docs writer) actually provide value vs. just using Build/Plan?
3. **Can agent modes enforce workflow discipline?** E.g., can a repo mandate that code changes must go through a review agent first?
4. **How does the `opencode agent create` CLI command work?** Does it generate useful defaults, or is manual configuration preferred?
5. **What is the `modes/` directory?** The config docs reference `.opencode/modes/` alongside `agents/` -- is this a separate feature or an alias?
