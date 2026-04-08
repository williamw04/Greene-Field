# Thread: Applying Agent Setup to Existing Codebases

## Question
How do you set up agent-driven development in a repo that already has code, docs, conventions, and history? The scaffolding process can't assume a blank slate.

## Status
Open -- active. Core principle established, 7-phase discovery checklist drafted, execution model proposed.

Started: 2026-04-05
Last updated: 2026-04-08

---

## Context

All discussion in [repo-setup](../repo-setup/thread.md) has focused on greenfield structure. But the requirements state the setup must work for existing codebases too.

Existing codebases present problems that greenfield doesn't:
- There's already a directory structure that may conflict with any scaffolding we propose
- There may already be a README, contributing guide, or equivalent of AGENTS.md
- Conventions already exist (implicit or explicit) -- the agent guidance must discover and respect them, not overwrite them
- The codebase may be large enough that no agent can hold full context

---

## Initial Hypotheses

1. **Additive, not prescriptive:** The setup process for existing repos should add files (AGENTS.md, cursor rules) without restructuring what's already there. The AGENTS.md becomes a map of the existing structure, not a new structure.

2. **Discovery step required:** Before generating scaffolding, an agent (or script) must analyze the existing repo -- directory layout, existing docs, conventions in use, tech stack -- and generate guidance that fits.

3. **The AGENTS.md for an existing repo is harder to write:** For greenfield, we define the structure. For existing, we must describe an already-complex structure concisely enough for an agent's context window.

---

## Discovery 1: The setup must adopt existing standards, not impose new ones

The scaffolding for an existing repo is fundamentally different from greenfield. For greenfield, the setup *defines* conventions. For existing codebases, the setup must *discover and codify* conventions that are already in practice.

This means: when existing structure contradicts what we think is best practice, **existing structure wins**. The scaffolding describes reality. It doesn't prescribe a new reality.

This resolves initial hypothesis 1 ("additive, not prescriptive") and open question 4 ("what happens when existing structure contradicts best practice?") with a clear principle: the setup file is a map, not an opinion.

---

## Discovery 2: The codebase discovery checklist

Before any scaffolding can be written, an agent must answer a specific set of questions about the repo. These questions are organized into 7 phases. Each phase has: what to discover, where to look, and what it produces for the scaffolding.

### Phase 1: Project Identity

Questions:
- What language(s) and framework(s)?
- What does this project do?
- What's the license / ownership model?

Where to look: `README.md`, manifest files (`package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, etc.), repo metadata

Produces: The preamble of AGENTS.md ("This repo is X, built with Y")

### Phase 2: Structure Map

Questions:
- What is the top-level directory layout?
- Where does source code live vs. tests vs. docs vs. config vs. scripts?
- Are there multiple packages/services (monorepo)?
- What are the key entry points?

Where to look: Root listing, 2 levels deep scan, workspace configs (`pnpm-workspace.yaml`, Cargo workspace, etc.)

Produces: The **file map** section of AGENTS.md -- the most important section for agent orientation

### Phase 3: Existing Documentation

Questions:
- Is there a README? CONTRIBUTING.md? Architecture doc?
- Is there already an AGENTS.md or equivalent?
- Is there an ADR (Architecture Decision Records) directory?

Where to look: Root-level markdown files, `docs/`, `.github/`

Produces: A decision -- **reference** existing docs from AGENTS.md, never duplicate or override them. If CONTRIBUTING.md already specifies commit format, AGENTS.md points to it rather than restating it.

### Phase 4: Conventions (Explicit)

Questions:
- Is there a linter/formatter config? (`.eslintrc`, `rustfmt.toml`, `.prettierrc`, `ruff.toml`, etc.)
- Is there a `.editorconfig`?
- What's the commit message convention? (Check last 20 commits for patterns, check for commitlint config)
- Is there a branch naming convention? (Check existing branches)
- Is there a PR template?

Where to look: Config files at root, `.github/`, recent git history

Produces: The **conventions** section of AGENTS.md, and any cursor rules that reinforce existing conventions (not invent new ones)

### Phase 5: Conventions (Implicit)

Questions:
- What naming patterns do files/directories follow? (kebab-case? PascalCase? snake_case?)
- What's the import style? (relative vs. absolute, barrel files?)
- How are tests organized? (colocated? separate tree? naming pattern like `*.test.ts`?)
- What patterns recur in the code? (error handling style, logging, DI approach)

Where to look: Sample 5-10 representative files across different directories, git log for test file patterns

Produces: Implicit conventions made explicit in AGENTS.md. This is arguably the highest-value output -- it captures knowledge that exists nowhere else in the repo.

### Phase 6: Tooling and Workflow

Questions:
- What's the package manager / build system?
- How do you run tests? Build? Lint? Format?
- Is there CI/CD? What does it check?
- Are there git hooks? (`pre-commit`, `husky`, `lefthook`)
- What's the deployment model?

Where to look: CI configs (`.github/workflows/`, `.gitlab-ci.yml`), `Makefile` / `justfile` / `package.json` scripts, `.husky/`, `.pre-commit-config.yaml`

Produces: The **"how to run things"** section of AGENTS.md -- critical for agents that need to verify their changes

### Phase 7: Architecture

Questions:
- What are the key abstractions / domain concepts?
- How does data flow through the system?
- What external services/APIs does it depend on?
- Are there clear module boundaries, or is it a monolith?

Where to look: Entry points identified in Phase 2, dependency graph, existing architecture docs from Phase 3

Produces: The **architecture** section of AGENTS.md -- brief, focused on what an agent needs to know to make changes without breaking things

---

## Discovery 3: Gap analysis follows discovery, but stays separate from scaffolding

After the checklist is complete, the agent can identify what's missing:
- No test runner configured? Note it.
- No CI? Flag it.
- Conventions are purely implicit? The discovery itself has now made them explicit -- that's the value.
- No documented architecture? The agent's summary from Phase 7 becomes the first draft.

The gap analysis should be a **separate recommendation**, not baked into the core scaffolding. The scaffolding describes what exists. The gap analysis suggests what could be added. Mixing them violates Discovery 1 (adopt, don't impose).

---

## Discovery 4: The checklist produces a documentation tree, not a single file

The checklist as originally written implies everything feeds into AGENTS.md. That doesn't scale. Architecture details, convention examples, and workflow instructions can easily exceed any reasonable context budget for a single file.

Looking at real-world examples:
- **opencode's AGENTS.md** is 128 lines, mostly a style rulebook with code examples. No file map, no architecture.
- **This repo's AGENTS.md** is 48 lines, mostly a routing map. Points elsewhere for detail.

These represent two models -- AGENTS.md as rulebook vs. AGENTS.md as map. The map model scales better because it doesn't try to contain everything.

### What AGENTS.md should contain

AGENTS.md is the **entry point**, not the container. Its job is to orient the agent quickly and route it to detailed docs:

1. **Project identity** -- what this repo is, in 1-2 sentences (Phase 1 output)
2. **File map** -- the routing table of what's where and when to read it (Phase 2 output). This is the core value of AGENTS.md.
3. **Critical constraints** -- things that cause damage if violated (distilled from Phases 4-6)
4. **Pointers** -- links to architecture doc, conventions doc, workflow doc, vision doc

### What lives in separate documents

The discovery process produces a documentation tree. The exact structure depends on what already exists (Discovery 1: adopt, don't impose), but the categories are:

| Document | Source phase | Content |
|----------|-------------|---------|
| Architecture doc | Phase 7 | Key abstractions, data flow, module boundaries, external dependencies |
| Conventions doc | Phases 4-5 | Explicit and implicit conventions, with examples. May merge with existing CONTRIBUTING.md |
| Workflow doc | Phase 6 | How to build, test, lint, deploy. May merge with existing README sections |
| Vision / direction | Phase 1 + human input | Where the project is heading, what trade-offs to favor. Guides judgment calls. |

If the repo already has a CONTRIBUTING.md, architecture doc, or detailed README, the discovery process doesn't duplicate them -- it references them from AGENTS.md's file map.

### Vision as a distinct concept

An agent making a judgment call ("add this to module A or create module B?") needs to know where the project is heading. That's distinct from architecture (what exists now) and conventions (how to write code). Vision could be:
- Brief enough for the AGENTS.md preamble
- Detailed enough to warrant its own doc
- Already captured in an existing README or product spec

Whether vision belongs in AGENTS.md or a separate file depends on length. The principle: AGENTS.md stays concise; anything that would push it past a reasonable context budget gets linked instead.

---

## Discovery 5: Execution model -- who runs the checklist?

This connects directly to repo-setup [Discovery 1](../repo-setup/thread.md) ("agents won't follow a multi-step meta-process voluntarily"). The checklist can't be instructions the implementing agent follows out of goodwill. Two options:

### Option A: Dedicated discovery agent
A single agent session whose only prompt is "answer these questions about this repo." It produces a report. A second step (human or agent) turns the report into the documentation tree (AGENTS.md + supporting docs).

### Option B: Phased prompting (team of agents)
Each phase is a separate prompt to a lightweight/fast agent. Phases 1-6 are independent enough to run in parallel. Phase 7 may depend on earlier phases. A final synthesis agent combines the results into the documentation tree.

Option B aligns better with what we know -- agents do focused tasks well. A team where each agent handles one phase, with a final synthesis step, is likely more reliable than one agent doing all 7. It also handles large codebases better, since each agent only needs context relevant to its phase.

---

## Open Questions

1. Can an agent reliably execute the checklist and produce a useful AGENTS.md? (Needs experiment)
2. Which phases can truly run in parallel, and which have hidden dependencies?
3. How does the checklist scale to very large repos (100k+ lines)? Does Phase 5 (implicit conventions) break down when sampling can't be representative?
4. What's the right format for the discovery report -- structured data (JSON/YAML) that a synthesis agent consumes, or freeform markdown?
5. How do you handle repos with multiple distinct areas that have different conventions? (e.g., a monorepo where the frontend uses PascalCase and the backend uses snake_case)
6. Should the scaffolding instructions diverge into two paths (greenfield vs. existing codebase), or can a single set of instructions handle both by branching on what it discovers? This question becomes answerable once both this thread and [repo-setup](../repo-setup/thread.md) have matured.

---

## Experiment Ideas

- Take a real open-source repo, run the 7-phase checklist, generate an AGENTS.md, then test whether an agent can complete a task using that guidance.
- Compare agent performance on the same repo with and without the generated AGENTS.md.
- Test Option A vs. Option B execution models on the same repo and compare output quality.
- Try Phase 5 (implicit conventions) on repos of varying sizes to find where sampling breaks down.
