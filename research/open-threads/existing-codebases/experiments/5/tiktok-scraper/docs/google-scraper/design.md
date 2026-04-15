# Google Scraper

## Purpose
Discovers TikTok videos via Google Search Engine Results Pages (SERP), avoiding TikTok's authentication wall. Scrapes both video URLs from SERP and supplementary discover pages.

## Key Methods
- `searchGoogle()`: Performs Google search for each query, extracts TikTok video and search page URLs
- `scrapeSearchPage()`: Scrapes TikTok discover pages for additional video URLs
- `scrapeTikTokVideo()`: Extracts metadata from individual TikTok video pages
- `classifyTikTokUrl()`: Determines if URL is a video or search/discover page
- `parseSerpLinkText()`: Extracts title, creator, and view count from SERP link text

## How It Works
1. For each query, search Google with "query tiktok"
2. Extract all TikTok.com links from SERP results
3. Classify as video URL or discover page URL
4. If insufficient videos, scrape discover pages for more
5. For each video URL, scrape metadata (description, engagement, location tag)

## Weird Details
- **No `__NEXT_DATA__` for unauthenticated users**: The `scrapeTikTokVideo()` method notes that TikTok blocks `__NEXT_DATA__` JSON for unauthenticated sessions, so play count comes from SERP `<cite>` elements instead
- **VTT captions via response interception**: Captures VTT by intercepting responses to `tiktokcdn` and detecting small "video/mp4" responses that are actually VTT (TikTok serves VTT with content-type: video/mp4)
- **Misnamed class `SpanLikes`**: TikTok reuses this class for view/play count on discover pages (see line 424 in google-scraper.ts)
- **View count fallback chain**: Tries multiple sources (embedded data, meta tags, `<cite>` elements, alt text) since no single source is reliable
- **Anti-captcha pause**: If no links found, waits 15s with browser open for manual captcha solving

## Source
- Main: src/google-scraper.ts
- Related: src/index.ts (entry point), src/types.ts (interfaces)