# Processor

## Purpose
Processes raw TikTok video results into deduplicated, aggregated location extractions with social proof scores. Handles both explicit POI tags and AI-extracted locations.

## Key Methods
- `processResults()`: Main entry point, orchestrates extraction and deduplication
- `buildSocialProof()`: Calculates engagement metrics (likes + comments + shares + collects)
- `inferCategoryFromQuery()`: Maps search query to category (cafe, restaurant, nature, etc.)
- `deduplicateAndAggregate()`: Groups locations by normalized name, aggregates social proof

## How It Works
1. For each video in results:
   - If video has locationTag (POI), create location extraction
   - If AI extractor configured, call it to find additional locations
2. Group locations by normalized name (lowercase, alphanumeric only)
3. Aggregate social proof across duplicate locations
4. Sort by total engagement descending
5. Apply minimum engagement filter if configured

## Weird Details
- **Two extraction methods**: `poi_tag` (explicit TikTok location) vs `ai_extraction` (AI-discovered)
- **Normalization strips punctuation**: `normalizeLocationName()` removes all non-alphanumeric chars so "Joe's Pizza" and "Joe's Pizza " deduplicate
- **Clean location name removes suffixes**: `cleanLocationName()` removes anything after "·" (used in some TikTok location tags)
- **Category inference**: Uses keyword matching on query (e.g., "coffee" → "cafe"), defaults to "local"

## Source
- Main: src/processor.ts
- Related: src/index.ts (exports processResults), src/ai-extractor.ts (used for AI extraction), src/types.ts (LocationExtraction, SocialProof)