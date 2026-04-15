# Google Scraper

## Purpose
Discovers TikTok videos via Google SERP (Search Engine Results Page), avoiding TikTok's login requirement.

## Key Methods
- `searchGoogle()`: Queries Google for "query tiktok", extracts TikTok video and discover page URLs
- `classifyTikTokUrl()`: Determines if URL is a direct video or discover/search page
- `parseSerpLinkText()`: Extracts title, creator, view count from SERP link text
- `scrapeSearchPage()`: Scrapes TikTok discover pages for additional video URLs
- `scrapeTikTokVideo()`: Scrapes individual video pages for metadata

## How It Works
1. Query Google with search term + "tiktok"
2. Extract all TikTok URLs from SERP
3. Classify as video or discover page
4. If insufficient videos, scrape discover pages for more
5. For each video, scrape metadata (description, engagement, location tags, captions)

## Weird Details
- The `scrapeTikTokVideo()` method skips `__NEXT_DATA__` extraction - TikTok blocks this for unauthenticated sessions. Play count comes from SERP `<cite>` elements instead.
- VTT captions are captured via response interception: TikTok serves VTT with `content-type: video/mp4` and size < 2000 bytes (see the `handleResponse` method).
- Uses 15-second pause on captcha detection: browser stays open for manual solving.
- The `parseSerpLinkText()` method filters out view counts between 2000-2100 (often false positives from page numbers).

## Source
- Main: src/google-scraper.ts
- Related: src/types.ts, src/index.ts