# Draft 5: Onboarding Instructions for Existing Codebases

## What changed from Draft 4
- **Update stale docs** - not just flag, but fix them
- **Verify AND fix** - verification without action is incomplete
- **Reference function names** - not line numbers (carried forward)
- **Mark deleted features** (carried forward)

---

## Core Principle

**Code is truth. Docs must match code. If docs are stale, update them.**

Don't just flag discrepancies - fix them. A stale doc that says "npm run login" when login was deleted is a bug in the documentation.

---

## The Onboarding Algorithm

### Step 1: Discover Existing Documentation

Before creating anything, check:
- What docs already exist?
- What naming conventions are used?
- Is there already an AGENTS.md?

**Adopt existing conventions.** If docs exist, extend them, don't replace.

### Step 2: Verify Existing Docs AND Fix Stale Content (CRITICAL)

For each existing document, check against current code:
1. Does every referenced function/method still exist?
2. Are there references to deleted files/functions?
3. Do the code examples match current syntax?
4. Are there TODO or comments about outdated info?

**For each discrepancy, UPDATE the doc:**
- If a feature is deleted, mark it as deleted or remove the reference
- If a function no longer exists, remove or update the reference
- If an example is stale, update it to match current code

**Example fix for deleted login:**
```markdown
### Before (stale)
Run `npm run login` to authenticate before scraping.

### After (fixed)
Auth is no longer required - the scraper uses Google SERP to discover videos, bypassing TikTok's login wall.
```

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

### Step 4: Create Feature Docs with Function Name References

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
- `methodName()`: what it does
- `anotherMethod()`: what it does

## How It Works
Brief explanation

## Weird Details
- The workaround in `handlerMethod()` - explains why
- Edge case handled in `validationMethod()`

## Source
- Main: src/file.ts
- Related: src/other.ts
```

### Step 5: Mark Deleted Features

If you find deleted features, mark them clearly in docs:

```markdown
## Deleted Features

- `login.ts` - deleted, auth now via Google proxy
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

## Distribution of Information

| Content | Location | Reference Style |
|---------|----------|----------------|
| What exists | AGENTS.md | Files, not lines |
| Feature overview | docs/<feature>/design.md | Function names |
| Implementation details | docs/<feature>/design.md | Method names |
| Deleted features | In relevant doc | Explicitly marked |
| Code-level why | Code comments | Inline |

---

## Exit Conditions

1. AGENTS.md is a routing map (under 50 lines)
2. Checked existing docs and adopted their conventions
3. All references use function/method names, NOT line numbers
4. **Verified existing docs AND fixed stale content**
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