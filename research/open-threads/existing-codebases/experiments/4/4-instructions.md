# Draft 4: Onboarding Instructions for Existing Codebases

## What changed from Draft 3
- **No line numbers** - use function/method names as anchors instead
- **Verify docs against code** - explicit step to catch drift
- **Mark deleted features** - don't let stale docs persist
- **Doc update workflow** - how to keep docs in sync with code changes
- **Verification step** - every claim must match current code

---

## Core Principle

**Code is truth. Docs are claims about code that must be verified. Use anchors, not line numbers.**

Line numbers change with every code edit. Function names are stable. Reference `searchGoogle()` method, not "line 280".

---

## The Onboarding Algorithm

### Step 1: Discover Existing Documentation

Before creating anything, check:
- What docs already exist?
- What naming conventions are used?
- Is there already an AGENTS.md?

**Adopt existing conventions.** If docs exist, extend them, don't replace.

### Step 2: Verify Existing Docs (CRITICAL)

For each existing document, check against current code:
1. Does every referenced function/method still exist?
2. Are there references to deleted files/functions?
3. Do the code examples match current syntax?
4. Are there TODO or comments about outdated info?

**Flag any discrepancies.** Mark stale sections clearly. Don't fix silently - document what needs updating.

### Step 3: Generate AGENTS.md (Routing Map Only)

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
```

**Keep under 50 lines.** Point to detailed docs, don't duplicate.

### Step 4: Create Feature Docs with Anchors (NOT line numbers)

Use function/method names as references:

**GOOD:**
- See the `searchGoogle()` method
- Handled by `parseSerpLinkText()`
- The `scrapeTikTokVideo()` function

**BAD:**
- See google-scraper.ts:280
- Line 159 has the logic

#### design.md template:
```
# Feature Name

## Purpose
What problem does this solve?

## Key Methods
- `methodName()`: what it does (file:location as function name)
- `anotherMethod()`: what it does

## How It Works
Brief explanation

## Weird Details
Only non-obvious things:
- The workaround in `handlerMethod()` - explains why
- Edge case handled in `validationMethod()`

## Source
- Main: src/file.ts
- Related: src/other.ts
```

### Step 5: Check for Deleted/Deprecated Features

When documenting, explicitly check:
- Are there references to files that don't exist? (e.g., login.ts was deleted)
- Are there TODO comments about removed features?
- Do any docs mention features not in current code?

**Mark deleted features clearly:**
```markdown
## Deleted Features

The following were removed:
- `login.ts` - deleted in [date/commit], auth now via Google proxy
- Feature X - deprecated, use Feature Y instead
```

### Step 6: Seed ADRs for Architectural Decisions

```
docs/adr/NNNN-title.md

## Context
What the code does (observable)

## Decision
What's the approach

## Why
[NEEDS HUMAN INPUT]
```

### Step 7: Add Code Comments for Weird Details

```typescript
// TikTok serves VTT with content-type: video/mp4. Filter by size < 2000.
const isVtt = contentType === 'video/mp4' && contentLength < 2000;
```

---

## Doc Update Workflow (How to Keep Docs In Sync)

When an agent makes code changes, it should:

1. **Before changing code**: Read relevant docs
2. **After changing code**: Update related docs in the SAME commit

### The Rule
> Every code change that affects behavior MUST include doc updates in the same commit.

**Template for doc update:**
```markdown
## Changelog (auto-generated from commits)

### [Date]: Changes made
- Modified `methodName()` - [what changed]
- Updated doc: docs/feature/design.md - [what changed]
```

---

## Distribution of Information

| Content | Location | Reference Style |
|---------|----------|----------------|
| What exists | AGENTS.md | Files, not lines |
| Feature overview | docs/<feature>/design.md | Function names |
| Implementation details | docs/<feature>/design.md | Method names |
| Deleted features | docs/CHANGELOG.md or in docs | Explicit list |
| Code-level why | Code comments | Inline |

---

## Exit Conditions

1. AGENTS.md is a routing map (under 50 lines)
2. Checked existing docs and adopted their conventions
3. All references use function/method names, NOT line numbers
4. Verified existing docs against code, flagged discrepancies
5. Each major feature has design.md
6. Weird implementation details in design.md + code comments
7. ADRs seeded with [NEEDS HUMAN INPUT] markers
8. Critical constraints in AGENTS.md (1-3 items)
9. Deleted features explicitly marked

---

## What This Does NOT Cover

- Greenfield repos
- Enforcement mechanisms
- Very large repos (untested)