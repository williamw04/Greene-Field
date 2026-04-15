# Google TikTok Scraper

## Purpose
Discovers TikTok videos via Google SERP, then scrapes individual videos for metadata, captions, and location tags.

## Key Methods
- `searchGoogle(query, page)`: Searches Google for "query tiktok", extracts TikTok URLs, classifies as video/discover/search
- `scrapeSearchPage(searchUrl, page)`: Scrapes TikTok discover/search pages for video containers
- `scrapeTikTokVideo(videoUrl, page, serpData)`: Scrapes individual video page for metadata
- `extractEmbeddedData(page)`: Extracts JSON from `__NEXT_DATA__` script (only works with auth)
- `parseSerpLinkText(text)`: Parses Google SERP link text for title/creator/viewCount
- `classifyTikTokUrl(url)`: Regex-based URL classification

## How It Works
1. Search Google for each query + "tiktok"
2. Extract TikTok links, classify as video or search/discover pages
3. If insufficient videos, scrape discover pages for more
4. For each video URL, scrape metadata (description, stats, location tag, VTT captions)
5. VTT captions captured via response interceptor on tiktokcdn

## Weird Details
- **VTT detection workaround**: TikTok serves VTT with `content-type: video/mp4`. Filter by `contentLength < 2000` to detect VTT vs actual video (google-scraper.ts:485-488)
- **`__NEXT_DATA__` blocked for unauthenticated**: TikTok returns empty `itemStruct` for unauthenticated sessions. Fallback to meta tags and DOM selectors (google-scraper.ts:516-519)
- **View count from SERP**: Since `__NEXT_DATA__` is blocked, view counts come from Google SERP `<cite>` element or discover page, not video page (google-scraper.ts:517-518)
- **SpanLikes class misnamed**: TikTok uses `SpanLikes` class for view/play count on discover pages (google-scraper.ts:423)
- **Captcha handling**: 15s pause if no TikTok links found - allows manual captcha solving (google-scraper.ts:306-308)
- **View count filtering**: Ignores 2000-2100 range to avoid false positives from "2.0K" format (google-scraper.ts:185-187)

## Source
- Main: src/google-scraper.ts
- Entry: src/cli.ts, src/index.ts