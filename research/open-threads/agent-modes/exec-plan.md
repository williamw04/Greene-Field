# Agent Modes -- Execution Plan

## Goal

Understand opencode's agent mode feature and assess its relevance to repo-setup methodology.

## Phases

### Phase 1: Gather facts (current)
- [x] Fetch opencode docs on agents: https://opencode.ai/docs/agents/
- [x] Fetch opencode config docs: https://opencode.ai/docs/config/
- [x] Fetch opencode intro docs (Plan/Build mode mentions): https://opencode.ai/docs/
- [x] Fetch opencode TUI docs (switching UX): https://opencode.ai/docs/tui/
- [ ] Investigate the `modes/` directory mentioned in config docs
- [ ] Check if agent prompts supplement or override AGENTS.md

### Phase 2: Analyze
- [ ] Map agent modes to repo-setup requirements (greenfield vs. existing)
- [ ] Identify agent archetypes that provide real workflow value
- [ ] Determine if custom agents should be part of the recommended repo-setup process

### Phase 3: Experiment
- [ ] Create a sample repo with custom `.opencode/agents/` files
- [ ] Test whether agents follow AGENTS.md alongside custom prompts
- [ ] Evaluate the `opencode agent create` CLI command

## Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Research scope | Focus on how agent modes affect repo-setup, not general opencode features | Aligns with project goal |
