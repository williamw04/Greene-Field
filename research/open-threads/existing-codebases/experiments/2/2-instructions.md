# Draft 2: Onboarding Instructions for Existing Codebases

## What changed from Draft 1
- AGENTS.md is a routing map, not an encyclopedia
- Component-level details go into component docs
- Code snippets and deep details in design.md, not AGENTS.md
- Code comments encouraged for "why this line" explanations
- ADRs for architectural decisions
- Information goes where it's needed, not all in one place

---

## Core Principle

**AGENTS.md routes, docs explain, code comments clarify.**

- AGENTS.md: What exists, where, and when to use it
- Component docs: How it works, why it works that way
- Code comments: Why this specific line exists
- ADRs: Why this architectural decision was made

---

## The Onboarding Algorithm

### Step 1: Generate AGENTS.md (Routing Map)

AGENTS.md should be concise. Include:
1. **One-sentence project identity**
2. **Capability list** - what the system can do (1-2 words each, no details)
3. **File map** - which file does what (brief)
4. **Critical constraints** - things that break things if violated (1-3 items max)
5. **Pointers** to detailed docs

```
## This repo does X

## Capabilities
- Google SERP search → TikTok videos
- VTT subtitle capture
- AI location extraction

## File Map
| File | Purpose |
|------|---------|
| src/x.ts | Does Y |

## Critical Constraints
- View counts < 2100 rejected (year filter)
- Auth via Google proxy, not TikTok

## See Also
- Architecture: docs/architecture.md
- Components: docs/*/design.md
- Decisions: docs/adr/
```

### Step 2: Generate Component Docs

For each major component, create `docs/<component>/design.md`:

```
# Component Name

## Purpose
What problem does this solve?

## Key Methods
- `methodName()`: what it does (file:line)

## How It Works
Brief explanation (no code snippets here unless critical)

## Weird Details
Only non-obvious things that would surprise another developer:
- Why this works (the trick)
- Edge cases handled

## Source
- Main file: src/file.ts
- Related: src/other.ts
```

### Step 3: Document Weird Implementation Details

For each weird/edge-case pattern found:
1. Add to component's design.md in "Weird Details" section
2. Optionally add code comment where it exists

The "weird" patterns to find:
- Workarounds (TikTok serves X as Y)
- Edge cases handled
- Non-obvious conditions
- Response handling for non-standard formats

### Step 4: Seed ADRs for Architectural Decisions

For decisions visible in code but not why:
```
docs/adr/NNNN-title.md

## Context
What the code does (observable)

## Decision
What's the approach (observable)

## Why
[NEEDS HUMAN INPUT]
```
Mark gaps clearly so they can be filled in later.

### Step 5: Add Code Comments Where Helpful

For non-obvious implementation details, add comments to code:
```typescript
// TikTok serves VTT with content-type: video/mp4. Filter by size < 2000.
const isVtt = contentType === 'video/mp4' && contentLength < 2000;
```

---

## Distribution of Information

| Content | Location | Example |
|---------|----------|---------|
| What files exist | AGENTS.md file map | src/x.ts does Y |
| What system can do | AGENTS.md capabilities | Video extraction |
| Component purpose | docs/x/design.md | Google scraper |
| Weird implementation | docs/x/design.md + code comment | VTT video/mp4 trick |
| Code-level explanation | Code comments | Why this line works |
| Architectural decisions | docs/adr/*.md | Google proxy for auth |
| Conventions | docs/conventions.md | Naming, patterns |

---

## Exit Conditions

1. AGENTS.md is a routing map (not a novel) - under 60 lines
2. Each major component has design.md with purpose + weird details
3. Weird code patterns documented in component docs
4. ADRs seeded for architectural decisions
5. Critical constraints in AGENTS.md (1-3 items)
6. Code has explanatory comments where helpful

---

## What This Does NOT Cover

- Greenfield repos
- Enforcement mechanisms
- Very large repos