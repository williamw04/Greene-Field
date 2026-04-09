# Draft 0: Onboarding Instructions for Existing Codebases

## What changed in this iteration
First draft. Synthesizes Discoveries 1-7 and Experiment 1 from the existing-codebases thread into actionable instructions. This is the initial attempt to turn research findings into a document an agent could actually follow.

Known gaps:
- Not yet tested end-to-end on a real repo
- Component documentation structure is theoretical (not validated by experiment)
- The algorithm's exit conditions may be too strict for a first pass
- Unclear how to handle very large repos (100k+ lines)

---

## Core Principle

**Adopt existing standards. Do not impose new ones.**

The codebase already has conventions, structure, and decisions made by people with context you don't have. Your job is to discover and document what exists, not to judge or restructure it. When existing structure contradicts what you consider best practice, existing structure wins.

Exception: stale documentation that contradicts code should be flagged. That's accuracy, not critique.

---

## What You're Building

Three layers of documentation that bring the repo to a state where any agent or human can orient, understand, and contribute.

### Layer 1: Repo Level

| Document | Purpose |
|----------|---------|
| `AGENTS.md` | Entry point. File map, critical constraints, links to everything else. |
| Architecture doc | How components connect, data flow, module boundaries. |
| ADRs | Why repo-wide decisions were made, what alternatives were rejected. |
| Conventions doc | Explicit and implicit conventions. Reference existing CONTRIBUTING.md if present. |

**AGENTS.md must stay concise.** It's an entry point, not a container. Its sections:
1. Project identity (1-2 sentences: what this repo is, what it's built with)
2. File map (table: path, purpose, when to read it)
3. Critical constraints (things that cause damage if violated)
4. Links to architecture doc, conventions, component docs, ADRs

### Layer 2: Component Level

Each major component/feature gets a documentation directory:

```
docs/<component-name>/
  requirements.md    # What this component should do
  design.md          # How it works, implementation details, discoveries, what failed
  task.md            # Current status: done, in progress, blocked, next steps
```

- `requirements.md` prevents agents from building unnecessary features
- `design.md` prevents agents from repeating failed approaches
- `task.md` prevents agents from redoing completed work

For an initial pass, `design.md` alone may be sufficient. Create `requirements.md` and `task.md` when active development on that component begins.

### Layer 3: Code Level

Comments on non-obvious implementation choices. Explains WHY, not WHAT. An agent reading the file sees the context immediately, with zero indirection.

---

## The Onboarding Algorithm

### Step 1: Discovery

Run these 7 phases to understand the codebase. Phases 1-6 can run in parallel. Phase 7 benefits from earlier phases but can run independently.

**Phase 1: Project Identity**
- What language(s) and framework(s)?
- What does this project do?
- What's the license/ownership?
- Where to look: README, manifest files (package.json, Cargo.toml, pyproject.toml, go.mod)

**Phase 2: Structure Map**
- Top-level directory layout?
- Source vs. tests vs. docs vs. config vs. scripts?
- Monorepo? Multiple packages?
- Key entry points?
- Where to look: root listing 2 levels deep, workspace configs

**Phase 3: Existing Documentation**
- README? CONTRIBUTING.md? Architecture doc?
- Already an AGENTS.md or equivalent?
- ADR directory?
- Where to look: root markdown files, docs/, .github/

**Phase 4: Conventions (Explicit)**
- Linter/formatter config?
- .editorconfig?
- Commit message convention? (check last 20 commits + commitlint config)
- Branch naming? PR template?
- Where to look: config files at root, .github/, git log

**Phase 5: Conventions (Implicit)**
- File/directory naming patterns? (kebab-case, PascalCase, snake_case)
- Import style? (relative vs. absolute, barrel files)
- Test organization? (colocated, separate tree, naming pattern)
- Recurring code patterns? (error handling, logging, async style)
- Where to look: sample 5-10 representative files across directories

**Phase 6: Tooling and Workflow**
- Package manager / build system?
- How to run tests, build, lint, format?
- CI/CD? What does it check?
- Git hooks?
- Where to look: CI configs, Makefile/justfile/package.json scripts, .husky/

**Phase 7: Architecture**
- Key abstractions / domain concepts?
- Data flow through the system?
- External service dependencies?
- Module boundaries?
- Where to look: entry points from Phase 2, dependency graph, architecture docs from Phase 3

### Step 2: Verify Existing Documentation

For each document found in Phase 3:
- Check it against the current code
- Flag discrepancies (e.g., README references scripts that don't exist)
- Note what's accurate and what's stale
- Do NOT delete or overwrite existing docs

### Step 3: Generate Missing Documentation

For repo-level docs:
- Generate AGENTS.md with file map, constraints, and links
- Generate architecture doc from Phase 7 findings
- Generate conventions doc from Phases 4-5 findings (or note that existing CONTRIBUTING.md covers it)
- Seed ADRs: identify observable architectural decisions, write what you can, flag reasoning gaps for human review

For component-level docs:
- For each major component identified in Phase 2/7:
  - Generate draft `design.md` from code analysis
  - Mark as "agent-generated draft" where reasoning is inferred rather than documented
  - Create `requirements.md` and `task.md` only if active development is underway

### Step 4: Flag Gaps

Produce a gap analysis (separate from the scaffolding):
- Missing tests? Note it.
- No CI? Flag it.
- Conventions purely implicit? The discovery made them explicit -- that's the value.
- No architecture doc existed? The Phase 7 output is the first draft.
- Code lacks comments on non-obvious logic? List the specific locations.

### Step 5: Verify Exit Conditions

The repo is in good state when:
1. AGENTS.md exists with accurate file map routing to all documentation
2. Each major component has at least a `design.md`
3. Documentation reflects current code (no stale references)
4. Non-obvious code has explanatory comments
5. Repo-wide architectural decisions are captured in ADRs (at least seeded)
6. No new conventions were imposed -- only existing ones were documented

If conditions are not met, iterate on the specific gaps. The algorithm is designed to converge: each pass should reduce the number of unmet conditions.

---

## ADR Format

```
docs/adr/NNNN-<short-title>.md

# NNNN: <Title>

## Status
Accepted | Proposed | Superseded by NNNN

## Context
What situation or problem prompted this decision?

## Decision
What was decided?

## Consequences
What follows from this decision? Trade-offs, things that become easier or harder.
```

ADRs capture repo-wide decisions. Component-level decisions go in the component's `design.md`.

An agent analyzing existing code can identify WHAT decision was made but often not WHY. When seeding ADRs during onboarding, write what's observable and mark reasoning gaps:
```
## Context
[NEEDS HUMAN INPUT: The code routes all searches through Google SERP rather than
TikTok's native search. The specific reasoning for this choice is not documented.]
```

---

## What This Does NOT Cover

- **Greenfield repos**: These instructions assume an existing codebase. Greenfield setup may share the same good-state definition but has a different process (define conventions rather than discover them).
- **Enforcement**: These instructions generate documentation. They don't enforce that agents read or follow it. Enforcement mechanisms (cursor rules, git hooks, orchestrator agents) are a separate concern.
- **Very large repos**: The checklist's Phase 5 (implicit conventions) may not scale when sampling can't be representative. Untested above ~1000 lines of source.
