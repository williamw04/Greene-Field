# Existing Codebases -- Execution Plan

## Goal

Design a set of instructions that can onboard an existing codebase for agent-driven development. Validate through iterative experiments against real repos.

## Workflow

### Test fixture

A clean copy of `tiktok-scraper` lives at `fixtures/tiktok-scraper/`. It contains only source code, docs, and config (no `node_modules`, `dist`, debug artifacts, or build output). This is a frozen snapshot from `hidden-gems-data/tiktok-scraper` (branch: `feature/scraper-quality-improvements`).

Ground truth: [compaction.md](../../reference/compaction.md) -- a human-curated summary of the repo's decisions, discoveries, and status.

The fixture is copied fresh into each experiment. It does not change between iterations -- only the instructions change.

### Running an experiment

1. Write `N-instructions.md` (iterate from the previous version's instructions)
2. Create `experiments/N/`
3. Copy `fixtures/tiktok-scraper/` into `experiments/N/tiktok-scraper/`
4. Add `N-instructions.md` to `experiments/N/`
5. Spawn a subagent pointed at `experiments/N/` with the instructions
6. Evaluate the subagent's output against ground truth (compaction.md)
7. Record findings in `thread.md`, update this file with what needs to change
8. Iterate

## Iterations

### Draft 0

**What it contains**: 7-phase discovery checklist, 3-layer documentation model (repo / component / code), onboarding algorithm with exit conditions, ADR guidance.

**Experiment**: Ran phases 1-7 via 3 parallel subagents against `tiktok-scraper`. Agents had no access to ground truth (compaction.md).

**Results**:
- Architecture: HIGH accuracy. Pipeline, module boundaries, architectural decisions found correctly.
- Implementation details: LOW accuracy. Missed VTT content-type trick, CSS hash rotation, year-as-viewcount bug, performance history.
- Every phase produced useful information (no noise).
- 5 of 7 missed items could have been caught by code comments.

**What needs to change for Draft 1**:
- Instructions don't tell the agent to actually produce the documentation tree -- they describe what the tree should look like but not how to generate each file
- No guidance on how deep to read code (the agents that read source files carefully found more)
- Component-level documentation (design.md) generation is not operationalized
- The exit conditions are aspirational -- no concrete checklist an agent can verify against

### Draft 1

**What it contains**: Claim-based documentation - every fact must cite source with code snippets. Explicit "weird code" search. Self-verification step.

**Experiment**: Spawned subagent with 1-instructions.md to onboard tiktok-scraper.

**Results**:
- AGENTS.md: 181 lines (too dense)
- Found 6/10 implementation details (VTT trick, __NEXT_DATA__ null, SpanLikes views, year rejection, CSS wildcards)
- Still missed: captcha wait, model fallback, performance history
- Code snippets included

**What needs to change for Draft 2**:
- AGENTS.md is too dense (181 lines) - context overload
- All weird details put in AGENTS.md - should be distributed to component docs
- Line numbers are fragile

### Draft 2

**What it contains**: AGENTS.md as routing map only (under 60 lines). Component docs get detailed info. Code comments for weird patterns.

**Experiment**: Spawned subagent with 2-instructions.md to onboard tiktok-scraper.

**Results**:
- AGENTS.md: 36 lines ✓
- Component docs: 3 created (google-scraper, ai-extractor, processor)
- Weird details: 6 found and documented in component design.md
- Code comments: Added

**What needs to change for Draft 3**:
- Didn't check for existing docs first
- Created new structure without adopting existing conventions
- requirements.md handling unclear for existing features

### Draft 3

**What it contains**: "Discover first, create second" - check existing docs before creating new ones. requirements.md marked as "inferred" for existing features.

**Experiment**: Spawned subagent with 3-instructions.md to onboard tiktok-scraper.

**Results**:
- AGENTS.md: 31 lines ✓
- Found existing `docs/build-and-run.md` and adopted its structure
- Created component docs: design.md + requirements.md for each
- requirements.md marked as "[x] Inferred from code - needs human verification"
- ADRs seeded with [NEEDS HUMAN INPUT]

**What needs to change for Draft 4**:
- Still using line numbers in references
- No explicit verification of existing docs
- No handling of deleted features

### Draft 4

**What it contains**: Function names not line numbers. Explicit verification of existing docs. Mark deleted features. Flag discrepancies.

**Experiment**: Spawned subagent with 4-instructions.md to onboard tiktok-scraper.

**Results**:
- AGENTS.md: 33 lines ✓
- Function name references (no line numbers) ✓
- Discrepancies found: 3 (README npm run login deleted, auth cookies not used, city field unused)
- Deleted features marked: login.ts explicitly noted
- Component docs use method names: `searchGoogle()`, `scrapeTikTokVideo()`, etc.

**Current status**: Draft 4 is the latest. Still open questions around doc sync during development.

## Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Experiment structure | `experiments/N/` matches instruction iteration N | Simple numbering, each experiment tests exactly one instruction set |
| Test fixture | tiktok-scraper copied fresh each time | Fixture doesn't change; only instructions iterate |
| Instructions live in experiments | Each `experiments/N/` contains its own `N-instructions.md` | Self-contained -- a subagent gets pointed at the folder and has everything it needs |
| Ground truth | compaction.md in reference/ | Human-curated summary of decisions, discoveries, status -- the baseline for evaluating agent output |
