# Draft 1: Onboarding Instructions for Existing Codebases

## What changed from Draft 0
- Claims must be verified against code, not just discovered
- Every fact in documentation must cite its source (file:line)
- Code snippets required - show the actual logic, don't summarize
- Probe for "weird" code: workarounds, edge cases, non-obvious patterns
- Self-verification step: confirm each claim matches code before finishing
- Feature tree, not just file tree

---

## Core Principle

**Code is truth. Documentation is a claim about code that must be verified.**

Every statement in docs must be traceable to code. If you can't prove it with a code snippet, don't include it.

---

## The Onboarding Algorithm

### Step 1: Claim-Based Discovery

For each component, generate claims with proof:

```
## [Component Name]

### Capability: [what it does]
**Claim**: [what the code does]
**Proof**: src/file.ts:LINE
```typescript
[actual code snippet]
```

### Edge Cases
- What happens when X is null/undefined?
- What are the bounds checks?
- What errors are caught and how?
```

### Step 2: Find the "Weird" Code

Search specifically for patterns that reveal implementation details:
- Code with unusual conditions (bounds checks, type guards, null checks)
- Workarounds or hacks (e.g., "TikTok does X so we must Y")
- Browser-specific or version-specific handling
- Any code that handles errors in non-standard ways
- Response handlers with unexpected content-type checks
- Selectors using wildcards like `[class*="..."]`

### Step 3: Feature Tree Generation

Instead of file map, document capabilities:

```
The system can:
1. [Capability 1] - how? prove with code
2. [Capability 2] - how? prove with code
...
```

### Step 4: Verify Claims

Before finishing, re-read every claim in your docs and:
1. Find the exact code that proves it
2. Confirm no edge cases contradict the claim
3. Note when the code was last verified

---

## What to Document

### Layer 1: Repo Level (AGENTS.md)

- Project identity (1-2 sentences)
- Capability map (what the system can do, not just what files exist)
- Critical constraints WITH proof (cite code that enforces them)
- Links to detailed docs

### Layer 2: Component Level

For each major component:
- What problem it solves
- How it works (with code snippets)
- Edge cases it handles (with code snippets)
- What assumptions it makes

### Layer 3: Code Level

Find the non-obvious implementation details and document WITH proof:
- The weird content-type check (video/mp4 for VTT)
- The year rejection logic
- The CSS selector pattern with wildcards
- Any timeout or delay logic

---

## The Verification Template

Every capability document should follow this:

```
## [Capability Name]

**Verified**: [date]
**Source**: src/file.ts:LINE

**How it works**:
```typescript
// Exact code that implements this
const result = someFunction()
```

**Edge cases**:
- [Case 1]: handled by [code location]
- [Case 2]: handled by [code location]

**What breaks if removed**: [answer]
```

---

## Exit Conditions

The repo is in good state when:
1. Every claim in AGENTS.md cites source code
2. Each capability has code snippets proving it works
3. "Weird" code patterns are documented with explanation
4. Documentation can be verified by reading the cited code
5. No unsubstantiated claims ("how it works" without proof)

---

## What This Does NOT Cover

- Greenfield repos
- Enforcement mechanisms (separate concern)
- Very large repos (untested)