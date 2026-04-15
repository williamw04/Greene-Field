# Thread: Documentation Scope

## Goal
Define what documentation should contain when code already explains what's happening.

## Question
How much documentation is just right? Code contains most of the explanation of what's going on. So what should documentation be?

## Status
Active -- 8 discoveries, 6 open questions

Started: 2026-04-13

---

## Discovery 1: The Divio Documentation System

The most cited framework for "what should documentation be" is the [Divio Documentation System](https://documentation.divio.com/). It identifies **four distinct types** of documentation, each serving a different purpose:

| Type | Purpose | Audience | Example |
|------|---------|----------|---------|
| **Tutorial** | Learn fundamentals | Beginners | "Getting started with Auth" |
| **How-to guide** | Accomplish a specific task | Intermediate | "Add a new auth provider" |
| **Reference** | Describe the system accurately | Developers | API docs, code patterns |
| **Explanation** | Explain why decisions were made | All | Architectural decisions |

**Key insight**: Code already serves as reference documentation (it describes what the system does). So user-facing documentation should focus on the other three types.

### Source
- [Divio Documentation System](https://documentation.divio.com/) - widely adopted framework

---

## Discovery 2: Docs as Code enables agent integration

[Write the Docs](https://www.writethedocs.org/guide/docs-as-code/) advocates treating documentation with the same tools as code:
- Issue trackers
- Version control (Git)
- Plain text markup (Markdown)
- Code reviews
- Automated tests

**Key insight**: This aligns perfectly with agent-driven development. Agents can:
1. Update docs in the same PR as code
2. Run linting on documentation
3. Block merges without docs (like code reviews)

### Source
- [Docs as Code](https://www.writethedocs.org/guide/docs-as-code/) - Write the Docs guide

---

## Discovery 3: Real-world example - opencode's AGENTS.md

The [opencode AGENTS.md](reference:opencode-AGENTS.md) is 128 lines and contains:
- **Build commands** (1 item)
- **Tool usage guidance** (2 items - parallelism, automation)
- **Branch conventions** (2 items)
- **Style guide** (92 lines) - not what the code does, but *how* to write code that matches the project
- **Testing guidance** (3 items)
- **Type checking guidance** (1 item)

**Key insight**: This documentation is **not** explaining what the code does. It's explaining:
1. How to interact with the repo (build, branches)
2. How to write code that fits the project (style rules)

The code itself explains what it does. The docs explain how to work *on* the project.

---

## Discovery 4: Code explains "what", docs explain "how" and "why"

Synthesizing from the above:

| What code explains | What docs should explain |
|-------------------|-------------------------|
| What the system does | How to use the system |
| How it works technically | How to work on the project |
| - | Why decisions were made |
| - | What's changing/added (changelog) |

**The documentation scope**: Docs = how to work on the codebase + why decisions were made + what changed.

Code = what the system does + how it works.

---

## Discovery 5: TanStack Query CONTRIBUTING.md - Detailed operational guidance

[TanStack Query's CONTRIBUTING.md](https://raw.githubusercontent.com/TanStack/query/main/CONTRIBUTING.md) is 200+ lines covering:
- Development setup (pnpm, nvm, build, watch commands)
- How to edit docs locally
- How to run examples
- Test commands
- Changesets for releases
- Pull request process

**Key insight**: This documentation explains *how to work on the codebase*, not what the code does. It's operational guidance for contributors.

---

## Discovery 6: ADRs - Document decisions, not just outcomes

[Michael Nygard's Architecture Decision Records](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) defines a format for documenting:
- **Context**: Forces at play (technological, political, project-specific)
- **Decision**: What was decided ("We will...")
- **Status**: Proposed/accepted/superseded
- **Consequences**: What happens after

**Key insight**: Documentation should capture *why* a decision was made, not just what was decided. Code shows what exists; docs should show what led to it.

### ADR Format example
```markdown
# ADR 1: Use PostgreSQL for user data

## Context
- Need relational data with strong consistency
- Team has PostgreSQL expertise
- Migration from MongoDB in progress

## Decision
We will use PostgreSQL for all user-related data storage.

## Status
Accepted

## Consequences
- Must maintain PostgreSQL expertise
- Migrations need careful planning
- Can use relational features (joins, constraints)
```

---

## Discovery 7: React README - Three types of content

React's README contains:
1. **What it is** - "React is a JavaScript library for building user interfaces"
2. **Value propositions** - Declarative, Component-Based, Learn Once Write Anywhere
3. **Getting started** - Pointers to installation, documentation, examples
4. **NOT** - How the code works internally

**Key insight**: README is for *users* of the library, not *contributors* to it. Different audiences need different docs.

---

## Discovery 8: Code explains what, but not why decisions were made

Synthesizing across all examples:

| Question | Code | Docs should answer |
|----------|------|-------------------|
| What does it do? | ✅ Yes | ❌ Redundant |
| How does it work? | ✅ Yes (if well-written) | ❌ Redundant |
| How do I use it? | Partially (API signatures) | ✅ Yes - usage examples |
| How do I work on it? | ❌ No | ✅ Yes - setup, testing, contribution |
| Why was it built this way? | ❌ No | ✅ Yes - decisions, context |
| What changed? | ❌ No | ✅ Yes - changelog, versioning |
| What's the structure? | Partial (file layout) | ✅ Yes - architecture overview |

---

## Open Questions

1. What's the minimum documentation a repo needs to be agent-operable?
2. When does documentation become maintenance burden vs. value?
3. How do you prevent documentation drift (docs getting out of sync with code)?
4. Is "just enough documentation" different for agent-driven vs. human-driven projects?
5. What documentation should exist *before* implementation vs. *during/after*?
6. Should documentation explain the code, or should it reference code and explain context?

---

## Reference Material
- [Divio Documentation System](https://documentation.divio.com/) -- Four types of documentation framework
- [Docs as Code](https://www.writethedocs.org/guide/docs-as-code/) -- Write the Docs guide on treating docs like code
- [user-agent-workflow.md](../../reference/user-agent-workflow.md) -- Agent workflow that includes documentation steps
- [opencode-AGENTS.md](../../reference/opencode-AGENTS.md) -- Real-world example of minimal repo documentation