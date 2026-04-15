# TikTok Scraper - Agent Documentation

## Project Identity
Playwright-based TikTok scraper that discovers NYC hidden gems via Google SERP + TikTok video metadata + AI location extraction.

## Capabilities
- Google SERP → TikTok video URL discovery
- TikTok video metadata extraction (playCount, description, captions, POI tags)
- VTT subtitle capture via content-type workaround
- AI location extraction from video descriptions via OpenRouter
- Location deduplication and aggregation by engagement

## File Map

| File | Purpose |
|------|---------|
| src/index.ts | Entry point: runScraper(), saveResults() |
| src/google-scraper.ts | Main scraper: Google search, TikTok page scraping, VTT capture |
| src/ai-extractor.ts | OpenRouter API client for location extraction |
| src/processor.ts | Deduplicate/aggregate locations by engagement |
| src/types.ts | TypeScript interfaces, DEFAULT_INPUT |
| src/cli.ts | CLI entry point |
| src/tui.ts | Interactive TUI |

## Critical Constraints
- View counts 2000-2100 are rejected (weird filter at google-scraper.ts:185-200)
- Auth via manual TikTok login required - cookies expire periodically
- TikTok blocks __NEXT_DATA__ for unauthenticated sessions (use serpData for viewCounts)
- VTT served as video/mp4 content-type - filter by size < 2000 bytes

## See Also
- Google Scraper: docs/google-scraper/design.md
- AI Extractor: docs/ai-extractor/design.md
- Processor: docs/processor/design.md
- Architectural Decisions: docs/adr/
- Build/Run: docs/build-and-run.md