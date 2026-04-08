# Thread: Cursor Rules vs. AGENTS.md -- Where Does What Go?

## Question
Both cursor rules (`.cursor/rules/*.mdc`) and `AGENTS.md` provide guidance to agents. What should go in each, and where is the boundary?

## Status
Open -- not yet investigated.

Started: 2026-04-05
Last updated: 2026-04-05

---

## Context

We currently have both in this repo:
- `.cursor/rules/repo-conventions.mdc` -- always-apply rule injected into Cursor's context
- `AGENTS.md` -- file the agent reads (if it reads it)

They overlap. Both mention commit message format. Both mention where files go. This raises the question: are they redundant, or do they serve different purposes?

---

## Key Differences

| Property | Cursor rules | AGENTS.md |
|----------|-------------|-----------|
| Delivery | Auto-injected into context | Agent must choose to read it |
| Tool scope | Cursor only | Any agent tool (opencode, Claude Code, Copilot, etc.) |
| Reliability | Higher -- always present | Lower -- agent may skip it |
| Format | .mdc with frontmatter | Standard markdown |
| Size constraint | Should be concise (injected into every prompt) | Can be longer (read on demand) |
| Glob scoping | Can target specific file patterns | Applies globally |

---

## Initial Hypotheses

1. **Cursor rules for behavior; AGENTS.md for orientation.** Rules enforce how the agent should act (commit format, file placement). AGENTS.md explains what the repo is and where things are (file map, purpose, context). Rules are imperatives; AGENTS.md is a map.

2. **Cursor rules are the "reliable subset."** Anything that absolutely must be followed goes in rules (because they're auto-injected). AGENTS.md contains the broader context that's helpful but not critical.

3. **AGENTS.md is the portable layer.** If you switch from Cursor to opencode or Claude Code, AGENTS.md still works. Cursor rules don't. So AGENTS.md should be self-sufficient -- cursor rules are a Cursor-specific enhancement on top.

---

## Open Questions

1. If AGENTS.md should be self-sufficient, are cursor rules just a reliability optimization (ensuring key instructions aren't skipped)?
2. Should cursor rules contain anything that isn't also in AGENTS.md?
3. How do glob-scoped rules (file-pattern-specific) fit? Those have no equivalent in AGENTS.md.
4. What's the right content budget for each? (Cursor rules consume context on every message; AGENTS.md is read once.)
