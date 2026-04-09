# AGENTS.md

This repo investigates how to set up repositories for agent-driven development. We are iterating on methods, validating through research and experiments. This is a research project, not a code project (yet).

## File Map

| Path | Purpose | When to read |
|------|---------|--------------|
| `AGENTS.md` | This file -- repo orientation and conventions | Always read first |
| `README.md` | Project goal, method, requirements, and current status | For background context |
| `research/index.md` | Master index of all research threads and reference material | To find any research topic or source material |
| `research/open-threads/` | Active research topics, each in its own directory | Before starting new work (check what's underway) |
| `research/closed-threads/` | Completed research threads | For context on past findings |
| `research/reference/` | Raw source material (papers, blogs, gathered research) | When you need source material to analyze |

## Conventions

### File Naming
- Markdown files: `kebab-case.md`
- Directories: `kebab-case/`

### Commit Messages
- Format: `<type>: <short description>`
- Types: `docs`, `research`, `structure`, `fix`, `experiment`

### Research Threads
Each research topic gets its own directory under `open-threads/`:
```
research/open-threads/<topic-name>/
  thread.md       # Main document: question, discoveries, arguments, open questions
  exec-plan.md    # Task tracking (phases, status, decisions)
  experiments/    # Workspace for running experiments related to this thread
```

Some threads validate ideas through experiments. Check a thread's `exec-plan.md` to understand how its experiments are structured and what's being tested.

When a thread is resolved, move its directory from `open-threads/` to `closed-threads/` and update `research/index.md`.

### Where New Work Goes
- New research topic: create a directory in `research/open-threads/` with at least `thread.md`
- Raw source material: `research/reference/`
- Always update `research/index.md` when adding threads or reference material

## Constraints

- **Do not delete or overwrite** existing research, threads, or reference material
- **Do not create files** outside the documented structure without updating this file map
- **Keep AGENTS.md under 100 lines** -- link to detailed docs instead of inlining content
- **Update `research/index.md`** whenever you add a thread or reference document
