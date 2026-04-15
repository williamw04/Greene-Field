# Google Scraper Component

## Purpose
Discovers TikTok videos via Google SERP, then scrapes individual video pages for metadata including play counts, descriptions, POI tags, and subtitles.

## Key Methods

| Method | Purpose | File:Line |
|--------|---------|-----------|
| `init()` | Launch Playwright with anti-detection | google-scraper.ts:60 |
| `searchGoogle()` | Query Google for TikTok video URLs | google-scraper.ts:280 |
| `scrapeSearchPage()` | Extract videos from TikTok discover pages | google-scraper.ts:393 |
| `scrapeTikTokVideo()` | Extract metadata from single video page | google-scraper.ts:469 |
| `parseSerpLinkText()` | Extract title/creator/views from SERP link text | google-scraper.ts:159 |

## How It Works

1. **Discovery**: Searches Google for `query tiktok`, extracts TikTok URLs from SERP
2. **Classification**: Categorizes URLs as `video` or `search` (discover/tag pages)
3. **Fallback**: If insufficient direct video results, scrapes search/discover pages
4. **Extraction**: For each video, scrapes meta tags, DOM elements for engagement stats
5. **Subtitles**: Intercepts network responses to capture VTT caption files

## Weird Details

### 1. View Count Filter (2000-2100 rejection)
```typescript
// google-scraper.ts:185-200
if (num < 2000 || num > 2100) {
  viewCount = num;
}
```
**What it does**: Rejects view counts between 2000-2100.
**Why**: Unknown - may be legacy or inadvertently excludes date strings like "2.1K". Marked as [NEEDS HUMAN INPUT] in ADR.

### 2. SpanLikes Class Reuse
```typescript
// google-scraper.ts:424
// SpanLikes is misnamed — TikTok reuses this class for view/play count on discover pages
const viewsText = (await container.locator('span[class*="SpanLikes"]').first().textContent({ timeout: 2000 })) || '';
```
**What it does**: Uses `SpanLikes` class to get view counts on discover pages.
**Why**: TikTok misnames their CSS classes; `SpanLikes` actually contains play counts on discover/search pages.

### 3. VTT Served as video/mp4
```typescript
// google-scraper.ts:485-488
// TikTok serves VTT with content-type: video/mp4. Filter by size < 2000.
const isVttCandidate =
  contentType.includes('text/vtt') ||
  contentType.includes('text/plain') ||
  (contentType.includes('video/mp4') && contentLength > 0 && contentLength < 2000);
```
**What it does**: Detects VTT files by checking for video/mp4 content-type AND small file size.
**Why**: TikTok serves subtitle files with wrong MIME type. Small size distinguishes captions from actual video files.

### 4. __NEXT_DATA__ Blocked
```typescript
// google-scraper.ts:516-519
// __NEXT_DATA__ is skipped — TikTok blocks it for unauthenticated sessions.
// There is no playCount/viewCount element in the DOM on individual video pages.
// playCount comes from serpData (discover page or SERP <cite> element) instead.
const embedded = null as EmbeddedVideoData | null;
```
**What it does**: Bypasses embedded JSON extraction entirely.
**Why**: TikTok returns null for __NEXT_DATA__ on individual video pages when unauthenticated. Fall back to SERP-provided view counts or zero.

### 5. View Count Fallback Chain
```typescript
// google-scraper.ts:565
let playCount = embedded?.stats?.playCount || serpData?.viewCount || 0;
```
**What it does**: Tries multiple sources for view count.
**Why**: Single video pages don't expose view counts; must use SERP cite data or discover page data.

## Source
- Main file: src/google-scraper.ts
- Related: src/types.ts, src/index.ts