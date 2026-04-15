# Processor Component

## Purpose
Processes raw scraped videos into deduplicated, aggregated location entries with engagement metrics. Combines POI tag extraction and AI extraction results.

## Key Methods

| Method | Purpose | File:Line |
|--------|---------|-----------|
| `processResults()` | Main entry: converts scraping results to locations | processor.ts:124 |
| `inferCategoryFromQuery()` | Map search query to location category | processor.ts:45 |
| `buildSocialProof()` | Calculate total engagement from video stats | processor.ts:28 |
| `deduplicateAndAggregate()` | Merge locations by normalized name, sum engagement | processor.ts:82 |

## How It Works

1. **Categorization**: Maps search query to category (cafe, restaurant, nature, etc.) using keyword matching
2. **POI Extraction**: For each video with `locationTag`, creates a location entry
3. **AI Extraction**: If AI extractor configured, extracts locations from description/subtitles
4. **Deduplication**: Normalizes location names (lowercase, strip non-alphanumeric), merges entries
5. **Aggregation**: Sums engagement metrics (likes + comments + shares + collects) across duplicate locations
6. **Filtering**: Optionally filters by minimum engagement threshold

## Weird Details

### 1. Location Name Cleaning
```typescript
// processor.ts:61-65
function cleanLocationName(name: string): string {
  return name
    .replace(/\s*·\s*.*$/, '')
    .trim();
}
```
**What it does**: Removes anything after "·" (bullet separator) in location names.
**Why**: TikTok POI tags sometimes include secondary info after bullet (e.g., "Central Park·NYC").

### 2. Normalization for Deduplication
```typescript
// processor.ts:67-69
function normalizeLocationName(name: string): string {
  return name.toLowerCase().trim().replace(/[^a-z0-9]/g, '');
}
```
**What it does**: Converts name to lowercase, removes all non-alphanumeric characters.
**Why**: Handles variations like "Starbucks", "starbucks ", "STARBUCKS" as same location.

### 3. Engagement Calculation
```typescript
// processor.ts:41
totalEngagement: likes + comments + shares + collects,
```
**What it does**: Sums all engagement metrics.
**Why**: Provides single sortable metric for location popularity.

## Source
- Main file: src/processor.ts
- Related: src/types.ts, src/ai-extractor.ts