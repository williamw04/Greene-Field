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

**Status**: Not yet written.

## Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Experiment structure | `experiments/N/` matches instruction iteration N | Simple numbering, each experiment tests exactly one instruction set |
| Test fixture | tiktok-scraper copied fresh each time | Fixture doesn't change; only instructions iterate |
| Instructions live in experiments | Each `experiments/N/` contains its own `N-instructions.md` | Self-contained -- a subagent gets pointed at the folder and has everything it needs |
| Ground truth | compaction.md in reference/ | Human-curated summary of decisions, discoveries, status -- the baseline for evaluating agent output |
