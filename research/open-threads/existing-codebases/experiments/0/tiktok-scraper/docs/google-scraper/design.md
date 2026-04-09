# GoogleTikTokScraper Design

## Purpose
Main orchestrator class that coordinates the entire scraping pipeline: Google SERP search → TikTok page scrape → AI location extraction.

## Class Structure

```typescript
class GoogleTikTokScraper {
  private browser: Browser | null = null
  private context: BrowserContext | null = null
  private input: TikTokScraperInput
  private stats: ScraperStats

  async init(): void      // Browser setup with stealth
  async scrape(): TikTokScraperOutput  // Main pipeline
  async close(): void     // Cleanup
}
```

## Pipeline Stages

### 1. Browser Init
- Launch Chromium with anti-detection args
- Set custom user agent and viewport
- Add init script to hide webdriver property

### 2. Google SERP Search
- For each search query, append "tiktok"
- Navigate to Google and parse results
- Classify URLs as video/discover/search type
- Extract view counts where available

### 3. TikTok Page Scrape
- Navigate to discovered TikTok URLs
- Extract video metadata (views, likes, comments)
- Extract author info
- Extract hashtags, mentions
- Capture VTT subtitles if enabled

### 4. AI Extraction
- For each video with description, call AiExtractor
- Parse response for location names
- Aggregate into locations output

## Key Implementation Details

- **Random delays**: 1000-3000ms between requests
- **Error handling**: Collects errors in stats.errors, continues processing
- **Safe selectors**: Helper methods handle missing DOM elements gracefully

## Gaps (Agent-Generated Draft)

- No unit tests exist
- Browser always runs headless:false (not configurable)
- Cookie auth flow not implemented in package.json scripts
- No retry logic for failed TikTok page loads (relies on exponential-backoff dep but not used)