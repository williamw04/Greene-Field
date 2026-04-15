# Processor

## Purpose
Processes raw TikTok scraping results into deduplicated location extractions with social proof scores.

## Key Methods
- `processResults()`: Main entry point - converts scraping results to location extractions
- `inferCategoryFromQuery()`: Maps search query to category (cafe, restaurant, etc.)
- `buildSocialProof()`: Calculates engagement score from video metrics
- `deduplicateAndAggregate()`: Merges duplicate locations, sums engagement
- `cleanLocationName()`: Removes separator characters from POI tags

## How It Works
1. For each video, extract location from `locationTag` (POI) if present
2. If AI extractor configured, also extract via LLM from description/subtitles
3. Build social proof from engagement metrics (likes, comments, shares, plays)
4. Deduplicate by normalizing names (lowercase, remove non-alphanumeric)
5. Aggregate social proof for duplicates
6. Sort by total engagement

## Weird Details
- Location deduplication uses normalized name as key: lowercased with all non-alphanumeric removed.
- AI extraction uses 500ms delay between calls to avoid rate limiting.
- POI tags often contain "·" separators with address info - `cleanLocationName()` strips everything after the "·".

## Source
- Main: src/processor.ts
- Related: src/ai-extractor.ts, src/index.ts, src/types.ts