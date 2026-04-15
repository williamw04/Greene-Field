# Thread: Feature Spec Lifecycle

## Goal
Understand what happens after implementation when using product-spec-driven development.

## Question
When creating product spec driven development i.e. feature-name directory containing product spec, design spec, and todo spec, after finishing implementation of the todo and everything for the product then what?

## Status
Open -- not yet investigated.

Started: 2026-04-13

---

## Context

The repo appears to use a pattern where each feature has:
```
features/<feature-name>/
  product-spec.md    -- what we're building and why
  design-spec.md     -- how it works architecturally
  todo.md            -- implementation tasks
```

This is a common pattern for spec-driven development. The question is: what happens after implementation is complete?

---

## Observations

1. The spec files remain in place after implementation
2. They might become stale (not reflecting what was actually built)
3. There's no clear "done" state or cleanup process

---

## Hypotheses

### Hypothesis 1: Specs become living documents
- After implementation, specs are updated to reflect what was actually built
- This keeps them as ongoing reference
- Risk: drift between spec and implementation

### Hypothesis 2: Specs are archived after completion
- Move to a `completed/` or `archive/` subdirectory
- Or delete/move to separate `specs-archive/` directory
- Rationale: implementation is the source of truth, specs were planning tools

### Hypothesis 3: Specs are merged into documentation
- Key decisions from specs are extracted to README or architecture docs
- Spec files are cleaned up or consolidated
- Rationale: keep docs at repo level, not buried in feature directories

---

## Open Questions

1. What's the lifecycle of spec files post-implementation?
2. Should implementation update the spec, or should spec be considered "done" at implementation start?
3. How do you prevent spec files from becoming outdated documentation?
4. Is there value in keeping spec artifacts after the feature ships?
5. How does this interact with versioning -- do old specs matter for understanding history?

---

## Related Threads
- [documentation-scope](documentation-scope/thread.md) -- what docs should contain
- [subfeature-documentation](subfeature-documentation/thread.md) -- nested feature documentation