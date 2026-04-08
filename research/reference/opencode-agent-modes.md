# OpenCode Agent Modes -- Source Material

Source: https://opencode.ai/docs/agents/

## Overview

Agents are specialized AI assistants that can be configured for specific tasks and workflows. They allow you to create focused tools with custom prompts, models, and tool access.

## Agent Types

### Primary Agents
- Main assistants you interact with directly
- Cycle through using **Tab key** or `switch_agent` keybind
- Handle main conversation
- Tool access configured via permissions

### Subagents
- Specialized assistants that primary agents can invoke
- Can be manually invoked by **@ mentioning** them
- Example: `@general help me search for this function`

## Built-in Agents

| Agent | Mode | Description |
|-------|------|-------------|
| Build | primary | Default agent with all tools enabled |
| Plan | primary | Restricted -- file edits and bash set to `ask` |
| General | subagent | Full tool access (except todo), for multi-step research |
| Explore | subagent | Read-only, fast codebase search |
| Compaction | primary | Hidden system agent for context compression |
| Title | primary | Hidden system agent for session titles |
| Summary | primary | Hidden system agent for session summaries |

## Configuration

### JSON (opencode.json)
```json
{
  "agent": {
    "build": {
      "mode": "primary",
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "{file:./prompts/build.txt}",
      "tools": { "write": true, "edit": true, "bash": true }
    },
    "code-reviewer": {
      "description": "Reviews code for best practices",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "You are a code reviewer...",
      "tools": { "write": false, "edit": false }
    }
  }
}
```

### Markdown (per-agent files)
- Global: `~/.config/opencode/agents/`
- Per-project: `.opencode/agents/`
- Filename becomes agent name (e.g., `review.md` -> `review` agent)

```markdown
---
description: Reviews code for quality
mode: subagent
model: anthropic/claude-sonnet-4-20250514
temperature: 0.1
tools:
  write: false
  edit: false
  bash: false
---
You are in code review mode...
```

## Agent Options

| Option | Description |
|--------|-------------|
| `description` | Required. What the agent does |
| `mode` | `primary`, `subagent`, or `all` |
| `model` | Override model for this agent |
| `prompt` | Custom system prompt |
| `temperature` | Randomness (0.0-1.0) |
| `steps` | Max agentic iterations |
| `permission` | Fine-grained tool access |
| `color` | UI color (hex or theme color name) |
| `hidden` | Hide from @ autocomplete (subagents only) |
| `top_p` | Response diversity |
| Additional keys | Passed through to provider as model options |

## Permissions

Per-agent permission overrides:
- `edit`: ask / allow / deny
- `bash`: ask / allow / deny, with glob patterns for specific commands
- `webfetch`: ask / allow / deny
- `task`: glob patterns for which subagents can be invoked

Glob patterns for bash:
```json
{
  "bash": {
    "*": "ask",
    "git status *": "allow",
    "git push": "ask"
  }
}
```

Task permissions:
```json
{
  "task": {
    "*": "deny",
    "orchestrator-*": "allow",
    "code-reviewer": "ask"
  }
}
```
Rules evaluated in order, last matching rule wins.

## CLI

```
opencode agent create
```
Interactive command that creates a markdown agent file.

## Default Agent

```json
{ "default_agent": "plan" }
```
Must be a primary agent. Applies across all interfaces.

## Switching UX

- Tab key cycles through primary agents
- @ mention invokes subagents
- Leader key combinations navigate parent/child sessions

## Source

- Agents docs: https://opencode.ai/docs/agents/
- Config docs: https://opencode.ai/docs/config/
- Intro docs: https://opencode.ai/docs/
- TUI docs: https://opencode.ai/docs/tui/
