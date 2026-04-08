# REPO-WORKFLOW

How do you set up a repository so that AI agents can operate in it effectively?

This repo is an ongoing investigation into that question. We are iterating on methods to guide agents through repo setup for agent-driven development -- testing what works, what doesn't, and why.

## Method

Every decision follows the same loop:

1. **Thought experiment** -- reason about what should work and why
2. **Form a thesis** -- state a testable claim
3. **Validate** -- prove or disprove through research (papers, blogs) and experiments

## Requirements

Whatever we arrive at must:
- Work for **new codebases** (greenfield) and **existing codebases** (with docs and code already present)
- Be **reproducible** -- another person or agent can follow the same process and get a comparable result

## Current Status

**Phase: Foundation** -- Investigating how agents interact with repo structure, whether they follow meta-processes, and what enforcement mechanisms exist across tools.

## Repo Structure

```
README.md                               # You are here
AGENTS.md                               # Entry point for agents working on this repo
research/
  index.md                              # Master index of all threads and reference material
  open-threads/                         # Active research topics
    repo-setup/                         # Each topic gets its own workspace
      thread.md                         # Discoveries, arguments, open questions
      exec-plan.md                      # Task tracking for this thread
  closed-threads/                       # Completed research
  reference/                            # Raw source material (papers, blogs, gathered research)
    user-agent-workflow.md              # Gathered research on agent-driven workflow patterns
.cursor/
  rules/                                # Cursor-specific agent conventions
```

## For Agents

Start with [AGENTS.md](AGENTS.md).

## For Humans

Start with the [research index](research/index.md) to see what's being investigated.
