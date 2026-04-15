# TikTok Scraper

## What This Is
Playwright-based TikTok scraper that discovers videos via Google SERP, bypassing TikTok login.

## Capabilities
- Google SERP video discovery (no TikTok auth required)
- Individual TikTok video metadata extraction
- AI-powered location extraction from video descriptions
- Social proof scoring (likes, comments, views, shares)

## File Map
| File | Purpose |
|------|---------|
| src/index.ts | Main entry, `runScraper()` function |
| src/google-scraper.ts | Google SERP discovery + video scraping |
| src/ai-extractor.ts | OpenRouter-based location extraction |
| src/processor.ts | Deduplication, aggregation, category inference |
| src/types.ts | TypeScript interfaces |
| src/cli.ts | Command-line interface |
| src/tui.ts | Interactive TUI |

## Critical Constraints
- Uses Google SERP to avoid TikTok login (auth was removed)
- Playwright with stealth mode for anti-detection
- Random delays between requests to avoid rate limiting

## Deleted Features
- `npm run login` - deleted, auth now via Google proxy

## Documentation
- Feature docs: docs/google-scraper/design.md, docs/ai-extractor/design.md, docs/processor/design.md
- Build/run: docs/build-and-run.md