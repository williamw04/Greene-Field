# Architecture

## Overview

The TikTok Scraper extracts location data from TikTok videos by routing searches through Google SERP (avoiding TikTok's native search which has anti-bot measures).

## Data Flow

```
Input (searchQueries + config)
         │
         ▼
┌─────────────────────────┐
│   GoogleTikTokScraper   │  src/google-scraper.ts
│                         │
│  1. Google SERP search  │  - Appends "tiktok" to queries
│  2. Parse video links   │  - Classifies as video/discover/search
│  3. TikTok page scrape  │  - Extracts metadata, captions
│  4. AI location extract │  - Calls OpenRouter API
└─────────────────────────┘
         │
         ▼
Output (JSON files in output/)
  - tiktok-scrape-{timestamp}.json
  - locations-{timestamp}.json
```

## Key Components

### GoogleTikTokScraper (google-scraper.ts)
Main orchestrator class. Manages Playwright browser lifecycle, executes the scraping pipeline, and aggregates results.

**Responsibilities:**
- Browser init with stealth configuration
- Google SERP search and link parsing
- TikTok page navigation and data extraction
- AI location extraction coordination
- Stats tracking and error collection

### AiExtractor (ai-extractor.ts)
Calls OpenRouter API to extract location names from video descriptions and subtitles.

**Design decisions:**
- Fallback through multiple free models on failure
- Returns empty array on failure (graceful degradation)
- Parses JSON from model response with regex fallback

### Processor (processor.ts)
Post-processing of scraped data into structured location records.

### Types (types.ts)
All TypeScript interfaces. Defines input config, video/profile schemas, and output structures.

## External Dependencies

| Service | Purpose | Config |
|---------|---------|--------|
| Google SERP | Initial video discovery | None (public) |
| TikTok | Video metadata extraction | Requires auth cookies |
| OpenRouter | AI location extraction | `OPENROUTER_API_KEY` env var |
| Playwright | Browser automation | chromium only |

## Browser Configuration

Launches Chromium with:
- `headless: false` (always visible for auth)
- Automation detection disabled
- Custom user agent, viewport, locale (en-US), timezone (America/New_York)

## Output Structure

```
output/
├── tiktok-scrape-{timestamp}.json   # Full raw results
├── locations-{timestamp}.json        # Extracted locations
└── test-results-{timestamp}.json     # Test suite results
```