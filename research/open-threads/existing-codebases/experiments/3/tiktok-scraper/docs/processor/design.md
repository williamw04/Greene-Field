# Results Processor

## Purpose
Processes scraped TikTok videos into deduplicated location extractions with social proof scoring.

## Key Methods
- `processResults(results, config)`: Main entry - orchestrates extraction pipeline
- `inferCategoryFromQuery(query, keywords)`: Maps search query to category (cafe, restaurant, etc.)
- `buildSocialProof(video)`: Calculates engagement metrics from video stats
- `deduplicateAndAggregate(locations)`: Deduplicates by normalized name, aggregates social proof

## How It Works
1. For each video with `locationTag`, create extraction entry (POI tag extraction)
2. If AI extractor configured, also extract locations via AI from description/subtitles
3. Normalize location names (lowercase, remove non-alphanumeric) for deduplication
4. Group locations by normalized name, aggregate social proof across duplicates
5. Sort by total engagement, apply minimum engagement filter

## Weird Details
- **Name normalization strips non-alphanumeric**: `"Central Perk"` → `"centralperk"` for matching (processor.ts:67-69)
- **Location name cleaning**: Removes trailing `· ...` suffixes from TikTok location tags (processor.ts:61-65)
- **AI rate limiting**: 500ms delay between AI extraction calls (processor.ts:194)
- **Two extraction methods**: `poi_tag` (TikTok's built-in location) vs `ai_extraction` (from description/subtitles)

## Source
- Main: src/processor.ts
- Used by: src/cli.ts, src/index.ts