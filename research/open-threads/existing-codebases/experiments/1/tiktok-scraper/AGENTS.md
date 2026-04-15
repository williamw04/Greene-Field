# TikTok Scraper

A TikTok location scraper that uses Google search to find TikTok videos, then extracts location tags and uses AI to identify locations mentioned in video descriptions.

## Verified: 2026-04-09

## Capability Map

The system can:

1. **Find TikTok videos via Google SERP** - searches Google for queries + "tiktok", extracts video URLs and discover/search page URLs
   - Proof: `src/google-scraper.ts:280-391` (`searchGoogle` method)

2. **Classify TikTok URLs** - distinguishes between direct video URLs (`/video/\d+`, `/t/\w+`) and search/discover pages (`/discover/`, `/tag/`, `/category/`, `/f/`)
   - Proof: `src/google-scraper.ts:149-157` (`classifyTikTokUrl` method)

3. **Scrape TikTok discover pages** - when SERP doesn't have enough videos, scrapes Google-hosted TikTok discover pages for more video URLs
   - Proof: `src/google-scraper.ts:393-467` (`scrapeSearchPage` method)

4. **Extract video metadata from TikTok pages** - gets description, engagement counts (likes, comments, shares, collects), location tags, music info, and subtitles
   - Proof: `src/google-scraper.ts:469-677` (`scrapeTikTokVideo` method)

5. **Capture VTT subtitles via response interception** - intercepts TikTok CDN responses to capture subtitle files
   - Proof: `src/google-scraper.ts:478-496` (response handler with content-type check)

6. **Parse engagement from multiple sources** - extracts likes/comments/views from: embedded JSON, meta tags, DOM elements, and SERP cite text
   - Proof: `src/google-scraper.ts:561-594` (multiple fallback sources)

7. **Extract AI-defined locations** - uses OpenRouter API to call LLMs to find location names in video descriptions and subtitles
   - Proof: `src/ai-extractor.ts:21-39` (`extractLocations` method)

8. **Deduplicate and aggregate locations** - normalizes location names, groups duplicates, aggregates social proof across videos
   - Proof: `src/processor.ts:82-122` (`deduplicateAndAggregate` function)

9. **Categorize locations by keyword** - infers category (cafe, restaurant, nature, etc.) from search query keywords
   - Proof: `src/processor.ts:45-59` (`inferCategoryFromQuery` function)

10. **Anti-detection via browser automation** - uses Playwright with stealth settings (disables automation flags, sets custom user-agent, locale, timezone)
    - Proof: `src/google-scraper.ts:60-83` (`init` method)

---

## Critical Constraints (With Proof)

### 1. View counts < 2100 are rejected
**Source**: `src/google-scraper.ts:185-187, 199-203`
```typescript
if (num < 2000 || num > 2100) {
  viewCount = num;
}
```
**Why**: Google SERP shows dates like "2024" which parse as view counts. This filters out years.

### 2. __NEXT_DATA__ is unavailable on video pages
**Source**: `src/google-scraper.ts:516-519`
```typescript
// __NEXT_DATA__ is skipped — TikTok blocks it for unauthenticated sessions.
// There is no playCount/viewCount element in the DOM on individual video pages.
// playCount comes from serpData (discover page or SERP <cite> element) instead.
const embedded = null as EmbeddedVideoData | null;
```
**Why**: TikTok's React hydration data is blocked for non-logged-in users. Play count must come from SERP/Google.

### 3. Location names must be ≥3 characters
**Source**: `src/processor.ts:139`
```typescript
if (cleanedName.length >= 3) {
  allLocations.push({...});
}
```
**Why**: Filters out noise like single characters or empty strings from location tags.

---

## Weird Implementation Details

### 1. VTT served with video/mp4 content-type
**Source**: `src/google-scraper.ts:485-488`
```typescript
const isVttCandidate =
  contentType.includes('text/vtt') ||
  contentType.includes('text/plain') ||
  (contentType.includes('video/mp4') && contentLength > 0 && contentLength < 2000);
```
**Why**: TikTok serves subtitle files (VTT) with incorrect `content-type: video/mp4`. The code detects this by checking for small file sizes (< 2000 bytes) when content-type is mp4.

### 2. SpanLikes class contains view counts
**Source**: `src/google-scraper.ts:424`
```typescript
// SpanLikes is misnamed — TikTok reuses this class for view/play count on discover pages
const viewsText = (await container.locator('span[class*="SpanLikes"]').first().textContent({ timeout: 2000 })) || '';
```
**Why**: TikTok's CSS class naming is inconsistent. The class `SpanLikes` is reused for play counts on discover/search result containers.

### 3. Wildcard class selector for Google containers
**Source**: `src/google-scraper.ts:402`
```typescript
const containers = await page.locator('[class*="DivItemContainer"]').all();
```
**Why**: Google generates dynamic class names with hash suffixes. Using `[class*="DivItemContainer"]` matches any variant.

### 4. Location name cleaning removes suffix after "·"
**Source**: `src/processor.ts:61-65`
```typescript
function cleanLocationName(name: string): string {
  return name
    .replace(/\s*·\s*.*$/, '')
    .trim();
}
```
**Why**: TikTok location tags sometimes include extra info after a bullet point (e.g., "Central Park · NYC Park"), which needs stripping.

### 5. 500ms delay between AI extractions
**Source**: `src/processor.ts:194`
```typescript
await new Promise((resolve) => setTimeout(resolve, 500));
```
**Why**: Rate limiting prevention for AI API calls.

### 6. Random delays between actions
**Source**: `src/google-scraper.ts:94-97`
```typescript
private async randomDelay(min: number = 1000, max: number = 3000): Promise<void> {
  const ms = Math.floor(Math.random() * (max - min + 1)) + min;
  await new Promise((resolve) => setTimeout(resolve, ms));
}
```
**Why**: Mimics human behavior to avoid bot detection. Delays range from 1-3 seconds randomly.

---

## File Map

| Path | Purpose |
|------|---------|
| `src/index.ts` | Entry point, exports `runScraper()` |
| `src/google-scraper.ts` | Core scraping logic (Google SERP, TikTok pages) |
| `src/processor.ts` | Location extraction, deduplication, categorization |
| `src/ai-extractor.ts` | OpenRouter API integration for location extraction |
| `src/types.ts` | TypeScript interfaces and default configs |
| `src/cli.ts` | Command-line interface |
| `src/tui.ts` | Interactive text UI |
| `docs/build-and-run.md` | Build and usage instructions |

---

## Key Interfaces

### TikTokScraperInput
- `searchQueries`: Google search terms
- `resultsPerPage`: Max videos per query
- `maxItems`: Total video cap
- `openRouterApiKey`: Enables AI extraction
- `minEngagement`: Filters low-engagement videos

### TikTokScraperOutput
- `results[]`: Per-query videos and profiles
- `stats`: Duration, error count, videos processed

### LocationExtraction (from processResults)
- `name`: Location name
- `category`: Inferred type (cafe, restaurant, etc.)
- `socialProof`: Aggregated likes/comments/shares/collects
- `extractionMethod`: 'poi_tag' or 'ai_extraction'

---

## Usage

```bash
# Full pipeline with AI extraction
OPENROUTER_API_KEY=sk-xxx npm run scrape -- --input example-input.json

# Programmatic
import { runScraper } from './index.js';
const output = await runScraper({
  searchQueries: ['best coffee shops nyc'],
  resultsPerPage: 10,
  maxItems: 50,
});
```