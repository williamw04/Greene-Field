# Draft 3: Onboarding Instructions for Existing Codebases

## What changed from Draft 2
- **Adopt existing conventions first** - discover what docs already exist before creating new ones
- **Clear guidance on what can be reverse-engineered** vs. what needs human input
- **requirements.md is optional** - don't fake requirements for existing features
- **Focus on design.md** - can be accurately derived from code
- **task.md only for active development** - not for existing features
- **AGENTS.md routes only** - no documentation content, just pointers

---

## Core Principle

**Discover first, create second. AGENTS.md routes, detailed docs explain.**

1. Check what already exists
2. Adopt existing structure/naming
3. Only create new structure if needed
4. Don't fake requirements - mark gaps for humans

---

## The Onboarding Algorithm

### Step 1: Discover Existing Documentation

Before creating anything, check:
- What docs already exist? (`ls docs/`, root .md files)
- What naming conventions are used? (SPEC.md? design.md? architecture.md?)
- What's the directory structure for docs?
- Is there already an AGENTS.md or equivalent?

**Adopt existing conventions.** If `docs/specs/` exists, use that. If they use `SPEC.md`, don't create `design.md`.

### Step 2: Generate AGENTS.md (Routing Map Only)

AGENTS.md should NOT contain documentation content. It should route to it.

```
# Project Name

## What This Is
One sentence description

## Capabilities (brief)
- Capability 1
- Capability 2

## File Map
| File | Purpose |
|------|---------|
| src/x.ts | Does Y |

## Critical Constraints (1-3 max)
- Constraint 1
- Constraint 2

## Documentation
- Feature docs: docs/<feature>/
- Decisions: docs/adr/
- More: docs/README.md or similar
```

**Keep under 50 lines.** The detailed content goes elsewhere.

### Step 3: Create or Update Feature Docs

For each major feature/component, decide:

| If... | Then... |
|-------|---------|
| Feature has existing docs | Update/verify them, don't replace |
| Feature has partial docs | Extend them, note what's added |
| Feature has no docs | Create new docs |

**Directory structure for new features:**
```
docs/<feature>/
  design.md      # Required - how it works (from code)
  requirements.md # Optional - what it should do (mark "inferred")
  task.md       # Optional - only if actively developing
```

### Step 4: What Goes in Each File

#### design.md (REQUIRED for existing features)
```
# Feature Name

## Purpose
What problem does this solve? (derived from code analysis)

## Key Methods/Functions
- `method()`: what it does (file:line)

## How It Works
Brief explanation of the flow

## Weird Details (IMPORTANT)
Non-obvious implementation details that would surprise another developer:
- Why this works (the trick)
- Edge cases handled
- Workarounds for external systems

## Source
- Main: src/file.ts
```

**Can be accurately derived from code.** Focus here.

#### requirements.md (OPTIONAL - mark as inferred)
```
# Feature: [Name]

## Purpose
[What the feature does - inferred from code]

## User Scenarios
[If visible from code - e.g., "user searches for X, gets Y"]
[If not visible: Mark as "NEEDS HUMAN INPUT - cannot determine from code"]

## What Should Happen
[What the code currently does vs what it should do - may differ]

## Status
[ ] Inferred from code - needs human verification
```

**Don't fake requirements.** If you can't determine from code, mark as needing human input.

#### task.md (ONLY if actively developing)
```
# Feature: [Name]

## Current Status
- [ ] Not started
- [x] Completed
- [ ] In progress
- [ ] Blocked

## What's Done
- What has been implemented

## Next Steps
- What's left to do

## Blockers
- Any known issues
```

**Only for active development.** Not needed for existing features.

### Step 5: Seed ADRs for Architectural Decisions

For decisions visible in code but not why:
```
docs/adr/NNNN-title.md

## Context
What the code does (observable)

## Decision
What's the approach

## Why
[NEEDS HUMAN INPUT - reason not documented]
```

Mark gaps clearly.

### Step 6: Add Code Comments for Weird Details

For non-obvious implementation details, add comments to code:
```typescript
// TikTok serves VTT with content-type: video/mp4. Filter by size < 2000.
const isVtt = contentType === 'video/mp4' && contentLength < 2000;
```

---

## Distribution of Information

| Content | Location | Notes |
|---------|----------|-------|
| What exists | AGENTS.md (routing) | Brief pointers |
| Feature overview | docs/<feature>/design.md | Required |
| Implementation details | docs/<feature>/design.md | Weird details here |
| Requirements (inferred) | docs/<feature>/requirements.md | Mark as inferred |
| Requirements (verified) | docs/<feature>/requirements.md | From humans |
| Active tasks | docs/<feature>/task.md | Only if developing |
| Architectural decisions | docs/adr/*.md | Seed with gaps |
| Code-level why | Code comments | Where logic exists |

---

## Exit Conditions

1. AGENTS.md is a routing map (under 50 lines)
2. Checked existing docs and adopted their conventions
3. Each major feature has design.md
4. requirements.md marked as "inferred" or omitted (no fake content)
5. Weird implementation details in design.md + code comments
6. ADRs seeded for architectural decisions
7. Critical constraints in AGENTS.md (1-3 items)

---

## What This Does NOT Cover

- Greenfield repos
- Enforcement mechanisms
- Very large repos (untested)
- Active feature development (use task.md for those)