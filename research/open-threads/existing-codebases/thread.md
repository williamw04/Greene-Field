# Thread: Applying Agent Setup to Existing Codebases

## Question
How do you set up agent-driven development in a repo that already has code, docs, conventions, and history? The scaffolding process can't assume a blank slate.

## Status
Open -- active. 6 discoveries, 7-phase checklist validated by experiment. Checklist is necessary but not sufficient -- misses implementation-level knowledge.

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

## Discovery 6: The documentation tree needs component-level specs

### Evidence: the TikTok scraper case

A real project ([compaction.md](../../reference/compaction.md)) demonstrated exactly the failure mode the checklist is trying to prevent. When a new agent session started on a TikTok scraper codebase:
- It didn't know the previous agent had discovered `__NEXT_DATA__` is null (login wall) and tried to use it anyway
- It didn't understand the VTT caption trick (served as `video/mp4` with small content-length)
- It misunderstood the pipeline (Google SERP -> discover pages -> video pages) and implemented unnecessary features

A repo-level architecture doc would say "the scraper has a pipeline." But the agent needed **component-level** knowledge: what was tried, what failed, why the current approach works the way it does.

### Component specs as nested AGENTS.md

The compaction.md has a natural structure that mirrors AGENTS.md but scoped to a component:

| Section | What it captures |
|---------|-----------------|
| Goal | What this component does in the system |
| Instructions | Constraints and design decisions |
| Discoveries | What was tried, what failed, what works |
| Pipeline flow | Data flow through the component |
| Relevant files | File map scoped to this component |
| Status / next steps | What's done, in progress, blocked |

This is the same pattern -- orientation, constraints, routing -- but at a different level of granularity.

### Alternative: well-commented code

Component specs aren't the only way to preserve this knowledge. Well-commented code places the context where the agent will encounter it -- inline, at the point of use. A comment above the VTT handler explaining the `video/mp4` trick would be seen by any agent reading that file.

The trade-off:
- **Component specs**: more structured, survives refactoring, readable without opening every file. But the agent must know to read the spec first.
- **Inline comments**: zero indirection, seen at point of use. But scattered across files, hard to get a complete picture, and can become stale during refactoring.

These may be complementary rather than competing. Comments for "why this line works this way," component specs for "how this subsystem fits together and what was tried."

---

## Discovery 7: The good-state definition and onboarding algorithm

### System model (starting assumptions)

1. The repo may or may not have documentation
2. If documentation exists, it may or may not be accurate or up to date
3. There may or may not be code comments
4. The code itself has semantic meaning -- classes, functions, data flow -- that an agent can read

Given this, the onboarding process is a loop that brings the repo from whatever state it's in to a defined "good state."

### The good state: three documentation layers

**Layer 1: Repo level** -- how the whole codebase fits together

| Document | Purpose | Who reads it |
|----------|---------|-------------|
| AGENTS.md | Entry point. File map, critical constraints, links to everything else. | Every agent, every session |
| Architecture doc | How components connect, data flow, module boundaries | Agents making cross-component changes |
| ADRs (see below) | Why repo-wide decisions were made, what alternatives were rejected | Agents questioning or modifying architecture |
| Conventions doc | Explicit and implicit conventions (or reference existing CONTRIBUTING.md) | Agents writing new code |

**Layer 2: Component level** -- how each feature/subsystem works

Each component/feature gets its own documentation directory:

```
docs/<component-name>/
  requirements.md    # What this component should do, acceptance criteria
  design.md          # How it works, implementation details, discoveries, what was tried and failed
  task.md            # Current status: what's done, in progress, blocked, next steps
```

This maps directly onto the experiment findings:
- `requirements.md` answers "what should I build?" (prevents implementing unnecessary features)
- `design.md` answers "why does it work this way?" (prevents redoing failed approaches -- the VTT trick, the `__NEXT_DATA__` discovery, CSS hash rotation)
- `task.md` answers "where did the last agent leave off?" (prevents redoing completed work or missing blocked items)

The compaction.md from the tiktok-scraper case is essentially all three documents combined.

**Layer 3: Code level** -- point-of-use context

- Comments on non-obvious implementation choices
- Explains WHY a line works the way it does, not WHAT it does
- Zero indirection -- the agent sees it when reading the file

The experiment showed 5 of 7 missed items could have been caught by comments alone. Comments are the cheapest, most reliable way to preserve implementation tricks.

### ADRs: yes, but scoped to repo-wide decisions

ADRs and component design docs serve the same purpose (preserve reasoning) at different scopes:

| Scope | Document | Example |
|-------|----------|---------|
| Repo-wide | ADR | "Use Google as a proxy for TikTok search because TikTok's login wall blocks direct search" |
| Component | design.md | "VTT is served as content-type video/mp4 with small content-length because TikTok doesn't use a standard subtitle format" |

ADRs capture decisions that affect multiple components or the overall architecture. Component design docs capture decisions within a single subsystem.

**Practical constraint**: ADRs require knowing the reasoning, not just the outcome. An agent analyzing existing code can *identify* that a decision was made ("they route through Google") but can't always *explain why* unless the reasoning is somewhere. This means:
- During development: the agent that makes a decision should write the ADR or update the design doc
- During onboarding: the discovery agent can *seed* ADRs by identifying observable decisions, then flag them for human review to fill in the reasoning

### Should agents verify or create documentation when exploring components?

Both, in sequence:

1. **Discover**: Run the 7-phase checklist. Identify existing documentation.
2. **Verify**: For each existing doc, check it against the code. Flag discrepancies (like the tiktok-scraper's README mentioning `npm run login` when that script doesn't exist).
3. **Create**: For components with no documentation, generate it from code analysis. The discovery agent can produce a draft `requirements.md` (from observable behavior) and `design.md` (from code structure), but these are drafts -- they'll miss the WHY unless the code has comments.
4. **Flag gaps**: Identify where documentation exists but reasoning is missing. These become items for human review or for the developing agent to fill in over time.

### The onboarding algorithm

```
LOOP until exit conditions met:
  1. Run discovery checklist (phases 1-7)
  2. Check for existing documentation at repo and component level
  3. For each existing doc:
     - Verify against code
     - Flag stale/inaccurate sections
     - Update or recommend updates
  4. For each undocumented component:
     - Generate draft docs from code analysis
     - Flag as "agent-generated, needs human review" for reasoning gaps
  5. Generate/update AGENTS.md (file map, constraints, links)
  6. Check exit conditions

EXIT CONDITIONS:
  1. AGENTS.md exists with accurate file map and routes to all documentation
  2. Each component has requirements.md, design.md, and task.md (or equivalents)
  3. Documentation reflects current code (no stale references)
  4. Non-obvious code has explanatory comments
  5. Repo-wide architectural decisions are captured in ADRs
  6. The agent did NOT impose new conventions -- it adopted existing ones (Discovery 1)
```

Condition 2 is the most ambitious. For existing codebases with many components, the initial pass will produce incomplete design docs. That's acceptable -- the algorithm is iterative. Each development session can improve the documentation for the components it touches.

### Principle: the agent does not critique the codebase

This is exit condition 6 restated: the onboarding process describes reality. It doesn't judge whether the architecture is good. If the codebase uses a pattern the agent considers suboptimal, the documentation should explain the pattern, not recommend changing it. The people who built it made decisions with context the agent doesn't have.

Exceptions: stale documentation that contradicts code should be flagged. That's not critique -- that's accuracy.

---

## Open Questions

1. ~~Can an agent reliably execute the checklist and produce a useful AGENTS.md?~~ **Answered by Experiment 1**: Yes for architecture, no for implementation details.
2. Which phases can truly run in parallel, and which have hidden dependencies?
3. How does the checklist scale to very large repos (100k+ lines)? Does Phase 5 (implicit conventions) break down when sampling can't be representative?
4. What's the right format for the discovery report -- structured data (JSON/YAML) that a synthesis agent consumes, or freeform markdown?
5. How do you handle repos with multiple distinct areas that have different conventions? (e.g., a monorepo where the frontend uses PascalCase and the backend uses snake_case)
6. Should the scaffolding instructions diverge into two paths (greenfield vs. existing codebase), or can a single set of instructions handle both by branching on what it discovers? This question becomes answerable once both this thread and [repo-setup](../repo-setup/thread.md) have matured.
7. ~~Where is the line between "belongs in a component spec" vs. "belongs in a code comment"?~~ **Answered**: Comments for "why this line works this way." Design docs for "how this subsystem evolved, what was tried, what failed." ADRs for "why this repo-wide decision was made."
8. ~~Can an agent discover component-level knowledge?~~ **Answered by Experiment 1**: It discovers architecture-level knowledge well. Implementation-level discoveries require either code comments or development experience.
9. How many iterations of the onboarding loop are needed in practice? Does the algorithm converge?
10. What's the minimum viable component documentation? Is `design.md` alone sufficient, or are all three docs (requirements, design, task) needed from day one?
11. How should agent-generated documentation be marked to distinguish it from human-verified documentation?

---

## Experiments

### Experiment 1: Discovery checklist on a real codebase

**Repo**: `hidden-gems-data/tiktok-scraper` (local, cloned into `experiments/`)
**Ground truth**: [compaction.md](../../reference/compaction.md) -- a human-curated summary of the repo's state, decisions, and discoveries.

**What we're testing**:
1. **Accuracy** -- Does the discovery agent find what matters? Compare its output against the compaction as ground truth.
2. **Necessity** -- Does each phase produce information the agent actually needs? Or is some of it noise?
3. **Completeness** -- Does the agent catch the things that tripped up the naive agent (VTT trick, `__NEXT_DATA__` being null, pipeline flow)?

**Method**:
- Copy repo into `experiments/tiktok-scraper/`
- Run phases in parallel via 3 subagents (Phases 1-3, 4-5, 6-7). Agents get NO access to compaction.md.
- Compare each agent's output against compaction.md as ground truth
- Score what was found, missed, and found beyond the compaction

**Status**: Complete. Results below.

#### Results: What the discovery agents found

**Phases 1-3 (Identity, Structure, Docs):**
- Correctly identified: TypeScript + Playwright, ESM, npm, purpose (TikTok location scraper)
- Mapped all source files, entry points, and npm scripts
- Found the README/code discrepancies (e.g., `npm run login` exists in docs but not in package.json)
- Found the parent repo doesn't reference tiktok-scraper in its AGENTS.md or ARCHITECTURE.md
- Noted: no LICENSE, no CONTRIBUTING.md, no ADRs

**Phases 4-5 (Explicit + Implicit Conventions):**
- Found: no linter/formatter, no editorconfig, no PR template
- Correctly identified naming patterns (kebab-case files, PascalCase classes, camelCase functions, UPPER_SNAKE constants)
- Found the ESM `.js` extension import pattern
- Cataloged error handling patterns (stats.errors + console.error, silent catches for DOM robustness)
- Detected inconsistencies: catch style varies (`catch (_)` vs `catch (error)` vs `catch {}`), README code samples are stale
- Found: tests are a single colocated integration script, not a test framework

**Phases 6-7 (Tooling + Architecture):**
- Mapped the full 5-stage pipeline with a detailed diagram (SERP → discover → video → extraction → output)
- Found that `__NEXT_DATA__` is deliberately disabled (line 519)
- Found VTT capture via network interception on tiktokcdn responses
- Found the Google-as-proxy architecture (avoids TikTok login wall)
- Found two-pass URL discovery (fallback to discover pages)
- Found dual extraction strategy (POI tags + AI)
- Found model fallback chain (Gemma → Llama → Mistral → Qwen)
- Found clean module boundaries: scraping layer, processing layer, AI layer, interface layer, debug layer
- Identified every external service dependency (Google, TikTok, TikTok CDN, OpenRouter)

#### Results: What the discovery agents MISSED

Compared against compaction.md ground truth, the agents failed to discover:

| Missed item | Why it matters | Could code comments fix it? |
|-------------|----------------|---------------------------|
| VTT is served as content-type `video/mp4` with small content-length (<2000 bytes) | A new agent reimplementing VTT capture would filter by `text/vtt` and find nothing | Yes -- a comment on the response handler explaining the trick |
| CSS class hashes on TikTok rotate -- must use suffix patterns like `[class*="SpanLikes"]` | A new agent might hardcode specific class hashes | Yes -- a comment on the selector explaining why |
| `SpanLikes` is actually view/play count (10-40x larger than likes), not likes | A new agent would misinterpret the data | Yes -- a comment on the selector |
| Performance history: 73s → 7-9s per video, caused by 30s timeouts on missing locators | A new agent might undo the optimization without understanding why it exists | Partially -- a comment could explain the 3s timeout, but the full story (11 locators x 30s) is better in a spec |
| `parseSerpLinkText()` year-as-viewcount bug (rejecting 2000-2100 range) | A new agent might remove the "weird" range check | Yes -- a comment on the rejection logic |
| Google captcha frequency + 15s wait workaround | A new agent might not understand why there's a sleep | Partially -- comment helps, but the flakiness pattern is contextual |
| Project status: what's done, what's in progress, what's blocked | Discovery can't infer handoff state from code alone | No -- this requires a separate status document |

#### Analysis

**Accuracy: HIGH for architecture, LOW for implementation tricks.**
The agents reconstructed the pipeline, module boundaries, and architectural decisions accurately. Phase 7 produced a pipeline diagram that matches the compaction almost exactly. But the implementation-level discoveries (VTT content-type trick, CSS hash rotation, year-as-viewcount bug) were invisible to code analysis.

**Necessity: Every phase contributed useful information.**
No phase produced pure noise. Phases 1-3 caught documentation gaps. Phases 4-5 found real inconsistencies. Phases 6-7 produced the architectural understanding that prevents the "misunderstanding the pipeline" failure mode.

**Completeness: The checklist catches architecture failures but not implementation failures.**
The discovery process would have prevented problem #2 (misunderstanding the pipeline) -- the Phase 7 output clearly shows the pipeline flow and why Google is used as a proxy. But it would NOT have prevented problem #1 (not knowing about the VTT trick or `__NEXT_DATA__` being null) -- those are implementation discoveries that only surface from development experience.

#### Conclusion

The 7-phase checklist is **necessary but not sufficient**. It produces the repo-level and architecture-level documentation that orients an agent. But it misses the component-level, implementation-level knowledge that prevents agents from repeating known mistakes.

This validates Discovery 6: the documentation tree needs **component-level specs** alongside the repo-level AGENTS.md. The checklist produces the first layer; human or agent development experience produces the second.

It also validates the "well-commented code" hypothesis: 5 of the 7 missed items could have been caught if the relevant code had explanatory comments. The remaining 2 (performance history, project status) require separate documentation. **Code comments and component specs are complementary** -- comments for "why this line," specs for "how this subsystem evolved and what's left to do."

### Experiment ideas (not yet designed)

- Compare agent performance on the same repo with and without the generated AGENTS.md.
- Test Option A vs. Option B execution models on the same repo and compare output quality.
- Try Phase 5 (implicit conventions) on repos of varying sizes to find where sampling breaks down.
- Test whether well-commented code alone (no component spec) is sufficient for a fresh agent to avoid known mistakes.
