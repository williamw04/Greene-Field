# Thread: Sub-Feature Documentation

## Goal
Define how to document features that contain sub-features.

## Question
For features with sub-features how should that be documented?

## Status
Open -- not yet investigated.

Started: 2026-04-13

---

## Context

Features often decompose into sub-features:
```
features/auth/
  product-spec.md
  subfeatures/
    login/
    password-reset/
    mfa/
```

Questions arise:
1. Where do shared docs live?
2. How do you avoid duplication?
3. What's the relationship between feature-level and sub-feature-level docs?

---

## Hypotheses

### Hypothesis 1: Tree structure mirrors documentation

Each sub-feature has its own spec files, with parent feature docs referencing children.

```
features/auth/
  README.md              -- overview, links to subfeatures
  product-spec.md        -- high-level auth vision
  subfeatures/
    login/
      product-spec.md
      design-spec.md
    password-reset/
      product-spec.md
      design-spec.md
```

### Hypothesis 2: Parent feature is an aggregator

Parent feature docs summarize sub-features rather than containing detailed specs. Sub-features are self-contained.

- Parent: "Auth has 3 sub-features: login, password-reset, mfa"
- Sub-feature: full spec for that piece

### Hypothesis 3: Only document leaf features

If a feature has no sub-features, it gets full docs. If it only decomposes, docs live at leaves.

- Rationale: avoid redundancy
- Risk: lose high-level context

---

## Open Questions

1. At what level of nesting does documentation become unwieldy?
2. How do you handle shared decisions across sub-features?
3. Should sub-feature specs reference parent, or stand alone?
4. How do you prevent copy-paste between sibling sub-feature docs?
5. Is there a pattern for "documentation inheritance"?

---

## Related Threads
- [feature-spec-lifecycle](feature-spec-lifecycle/thread.md) -- what happens to specs after implementation
- [documentation-scope](documentation-scope/thread.md) -- what docs should contain