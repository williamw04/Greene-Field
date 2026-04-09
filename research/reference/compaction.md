Goal
Refactor a TikTok scraper to be a general-purpose location discovery tool that extracts famous places from TikTok videos ranked by social validation. The scraper finds TikTok videos via Google SERP → scrapes TikTok discover/search pages → scrapes individual video pages for engagement data + location names + VTT captions.
The immediate goal is fixing performance and data quality issues with the video scraping pipeline, then creating a real integration test to verify everything works.
Instructions
- Generalize for non-NYC use — all NYC-specific hardcoded defaults removed, city/region is a config parameter
- Fix social validation data capture — extract from TikTok's __NEXT_DATA__ embedded JSON + DOM fallbacks
- Location extraction: POI tags primary, AI secondary — use OpenRouter free models for AI extraction
- Social proof scoring — aggregate all engagement metrics per location
- Remove unused code — TikTokScraper (direct TikTok search) and login.ts are deleted. Only GoogleTikTokScraper remains
- No new npm dependencies — OpenRouter uses raw fetch
- Pipeline flow: Google SERP search → collect discover/search page URLs AND video URLs → scrape discover pages for video URLs + view counts → scrape individual video pages → extract engagement, VTT captions, location tags
- Google should find both video links AND discover page links — both are valid sources
- Discover pages have view counts using span[class*="SpanLikes"] (views/plays) and strong[class*="StrongLikes"] (likes) selectors on video containers [class*="DivItemContainer"]
- Google SERP view counts are in <cite class="qLRx3b tjvcx GvPZzd cHaqb"> elements near each link, format: "57.3K+ views · 6 months ago"
- VTT captions are served by TikTok as content-type: video/mp4 with small content-length (<2000 bytes), body starts with WEBVTT
- Test should use real scraping pipeline (not mocks), test each component individually (SERP, discover page, video scraping), and NOT include redundant full pipeline runs
Discoveries
Performance
- Original per-video time was ~73 seconds due to two bugs:
  1. Playwright default timeout is 30s — optional locators (poi-tag, collect-count, etc.) that don't exist would wait 30s each, sequentially (11 locators × 30s = 330s worst case)
  2. Response handler called response.text() on ALL 212+ tiktokcdn responses (JS bundles, CSS, images) just to check for VTT
- Fix: Added safeText()/safeAttr() helpers with 3s timeout, and Promise.all to run all 15 locators in parallel → worst case 3s total for locators
- Result: Per-video time dropped from ~73s to ~7-9s (goto=0.5s, delay=4s, extract+locators=3s)
VTT Captions
- TikTok serves VTT subtitles as content-type: video/mp4 with small content-length (e.g. 479 bytes, 1410 bytes)
- The response handler must check for video/mp4 with content-length > 0 && content-length < 2000, then read body and check startsWith('WEBVTT')
- VTT capture rate is ~50% — not all videos have captions
- The existing parseVtt() method correctly strips timestamps/indices and joins text lines
View Counts (playCount)
- __NEXT_DATA__ is null for most/all TikTok video pages (login wall) — no embedded data available
- There is NO data-e2e="video-views" selector on TikTok video pages — view count is not displayed as a DOM element
- data-e2e selectors that DO exist: like-count, comment-count, share-count, poi-tag, video-desc, video-music
- View counts come from two sources:
  1. Google SERP <cite> element — <cite class="qLRx3b tjvcx GvPZzd cHaqb">57.3K+ views · 6 months ago</cite> near each video link
  2. TikTok discover page — span[class*="SpanLikes"] inside [class*="DivItemContainer"] containers (this is the view/play count, ~10-40x larger than likes despite the misleading class name)
- Critical bug found: parseSerpLinkText() was parsing dates as view counts — "jeffreyinnycJan 1,, 2026 views" → viewCount=2026. Fix: reject numbers in range 2000-2100 as they're years
- CSS class hashes on TikTok rotate — use semantic suffix patterns like [class*="SpanLikes"] not specific hashes like css-1b4ixd7
Discover Page Structure
- Container: [class*="DivItemContainer"]
- Video link: a[href*="/video/"] inside container
- Views: span[class*="SpanLikes"] text (e.g. "43.5K", "143.5K") — actually view/play count
- Likes: strong[class*="StrongLikes"] text (e.g. "3372", "3413")
- Creator: p[data-e2e="video-user-name"]
- Image alt text: "3372 Likes, 25 Comments. TikTok video from @handle: Description..."
Google SERP
- Google frequently blocks/captchas after repeated automated searches
- A 15s wait + retry was added to searchGoogle() for captcha solving
- First query often returns 0 results; second query usually works
Accomplished
Completed
1. ✅ SafeText/SafeAttr helpers — 3s timeout locators, Promise.all for parallel execution
2. ✅ VTT response handler fix — checks video/mp4 with small content-length + body starts with WEBVTT
3. ✅ scrapeSearchPage() rewritten — returns GoogleSerpResult[] (not string[]), captures view counts + creator from discover page containers using [class*="SpanLikes"], [class*="StrongLikes"], img alt text
4. ✅ scrapeTikTokVideo() rewritten — Promise.all parallel locators, timing instrumentation logs [Xs: goto=Xs delay=Xs extract+locators=Xs]
5. ✅ Search page optimization — skips discover page scraping when Google SERP already has enough video URLs
6. ✅ SERP view count parsing — attempts <cite> element extraction + date-as-year rejection
7. ✅ Test suite (src/test-scrape.ts) — Tests SERP discovery, discover page scraping, individual video scraping with assertions
8. ✅ Captcha wait — 15s pause in searchGoogle() when 0 TikTok links found
In Progress / Not Yet Verified
- Google SERP <cite> view count extraction — the xpath lookup for the <cite> element hasn't been verified working yet. Two attempts: ancestor::div[@class="g"] and fallback ancestor::div[3]. Neither has been confirmed to find the cite element. The user provided the exact element: <cite class="qLRx3b tjvcx GvPZzd cHaqb" role="text">57.3K+ views · 6 months ago</cite>
- Discover page view count capture — implemented in scrapeSearchPage() but not yet verified in a successful test run
- Full integration test — blocked by Google captcha during testing. The test suite structure is correct but hasn't had a clean run with all components passing
Not Yet Done
- Verify SERP <cite> view count extraction works
- Verify discover page view count extraction works
- Successful end-to-end test with real data
- Update README.md for v2.0
- Fuzzy matching for location deduplication
- AI-based categorization expansion
Relevant files / directories
Project root
- /Users/williamwu/Documents/sandbox/hidden-gems-data/tiktok-scraper/ — Project root
Source files (all modified)
- src/google-scraper.ts — Main scraper with all fixes: safeText/safeAttr, Promise.all locators, VTT handler (video/mp4 <2000 bytes), scrapeSearchPage returns GoogleSerpResult[] with view counts, SERP cite element lookup, date-as-year rejection, 15s captcha wait, per-video timing instrumentation, search page optimization
- src/types.ts — Types, interfaces, defaults (TikTokScraperInput, SocialProof, AiExtractedLocation, DEFAULT_CATEGORY_KEYWORDS, DEFAULT_INPUT)
- src/ai-extractor.ts — OpenRouter AI extraction with model fallback chain
- src/processor.ts — Location extraction pipeline (POI + AI), social proof aggregation, dedup
- src/index.ts — Entry point, exports
- src/cli.ts — CLI runner
- src/tui.ts — Interactive TUI
- src/test-scrape.ts — Test suite: Tests SERP discovery, discover page scraping, video scraping with assertions. No full pipeline re-run (removed to avoid long runtime)
- example-input.json — Sample input with generic queries
- package.json — v2.0.0
- tsconfig.json — Added "DOM" to lib
Key internal types in google-scraper.ts
- GoogleSerpResult — { url, title, creator, viewCount, type: 'video'|'search'|'unknown' } — used for both SERP results and discover page results
- EmbeddedVideoData — parsed from __NEXT_DATA__ (usually null due to login wall)
Debug files (kept for reference, not part of production)
- src/debug.ts, src/debug-google.ts, src/debug-search.ts, src/debug-video.ts, src/debug-subtitles.ts, src/debug-captions.ts
Output directory
- output/discover-structure.json — Detailed analysis of discover page DOM structure with selectors
- output/test-results-*.json — Various test run results (6 files total)
- output/tiktok-scrape-*.json — Historical scrape results from earlier versions
Deleted files
- src/scraper.ts, src/login.ts, src/inspect-dom.ts, src/debug-timing.ts, src/debug-vtt.ts, src/debug-e2e.ts
What to do next
1. Get a successful test run — the captcha wait (15s) is implemented. Run npx tsx src/test-scrape.ts and give user time to solve captcha in the browser
2. Verify SERP <cite> view count — check if the xpath approach finds the cite element. If not, try alternative approaches (sibling traversal, parent container search). The cite has class qLRx3b
3. Verify discover page view counts — confirm scrapeSearchPage() extracts real view counts from span[class*="SpanLikes"]
4. Fix any remaining playCount issues — ensure dates aren't being parsed as view counts
5. Once tests pass, do a production scrape with npm run scrape -- --input example-input.json