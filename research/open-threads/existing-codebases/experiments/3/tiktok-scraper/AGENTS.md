# TikTok Scraper

## What This Is
Playwright-based TikTok scraper for discovering NYC hidden gems via Google SERP → video scraping → AI location extraction.

## Capabilities
- Google SERP scraping to find TikTok video/discover links
- Individual TikTok video scraping (metadata, captions, location tags)
- AI-powered location extraction from descriptions/subtitles via OpenRouter
- Result processing with deduplication and social proof scoring

## File Map
| File | Purpose |
|------|---------|
| src/google-scraper.ts | Google SERP + TikTok video scraping |
| src/ai-extractor.ts | OpenRouter API location extraction |
| src/processor.ts | Results processing, deduplication |
| src/cli.ts | CLI entry point |
| src/tui.ts | Interactive TUI |

## Critical Constraints
- Requires TikTok login cookies (`auth/tiktok-cookies.json`)
- Needs OpenRouter API key for AI extraction
- Uses Playwright with anti-detection (headless:false)

## Documentation
- Build & Run: docs/build-and-run.md
- Feature: docs/google-scraper/design.md
- Feature: docs/ai-extractor/design.md
- Feature: docs/processor/design.md
- Decisions: docs/adr/