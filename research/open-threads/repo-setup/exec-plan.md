# Execution Plan: Initial Repo Setup

## Goal
Establish the foundational structure and conventions so that agents can discover context, follow conventions, and have their work tracked in this repo.

## Phases
- [x] Phase 1: Initialize git with .gitignore
- [x] Phase 2: Create README.md with project goal, method, requirements, and structure
- [x] Phase 3: Create AGENTS.md with file map, conventions, work tracking, and constraints
- [x] Phase 4: Create directory scaffolding (docs/exec-plans/, docs/research/)
- [x] Phase 5: Create .cursor/rules/repo-conventions.mdc
- [x] Phase 6: Create this execution plan
- [x] Phase 7: Correct framing -- rewrite README as open investigation (not premature thesis), move USER_AGENT_WORKFLOW.md to docs/research/ as raw input material

## Status
Started: 2026-04-05
Last updated: 2026-04-05
Progress: 7/7 phases complete

## Decisions & Notes
- Kept the structure minimal -- only files with an immediate purpose.
- AGENTS.md is capped at ~100 lines to stay within agent context window constraints.
- .gitkeep files used to preserve empty directories in git.
- .cursor/plans/ added to .gitignore since plan files are ephemeral session artifacts.
- USER_AGENT_WORKFLOW.md moved to docs/research/user-agent-workflow.md -- it is raw gathered research to be analyzed, not the repo's authoritative methodology.
- README rewritten to frame the project as an open question ("how do you set up a repo for agents?") with a clear method (thought experiment -> thesis -> validation) rather than stating a premature conclusion.
