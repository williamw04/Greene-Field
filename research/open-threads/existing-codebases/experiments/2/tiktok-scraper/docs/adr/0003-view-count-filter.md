# ADR-003: View Count Filter (2000-2100 Exclusion)

## Context
The scraper rejects view counts between 2000 and 2100.

## Decision
```typescript
if (num < 2000 || num > 2100) {
  viewCount = num;
}
```

## Why
[NEEDS HUMAN INPUT]

This appears to filter out ambiguous numeric values that may be misparsed text (e.g., "2.1K" parsed incorrectly, or date strings). The exact reason needs investigation.