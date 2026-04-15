# TikTok Scraper

## What This Is
Playwright-based TikTok scraper that discovers hidden gem locations via Google SERP.

## Capabilities
- Google SERP discovery (avoids TikTok login)
- Video metadata extraction from TikTok pages
- AI-powered location extraction from descriptions/subtitles
- Deduplication and social proof scoring

## File Map
| File | Purpose |
|------|---------|
| src/google-scraper.ts | Main scraper: Google SERP → TikTok video discovery |
| src/ai-extractor.ts | AI location extraction via OpenRouter |
| src/processor.ts | Results processing, deduplication, social proof |
| src/cli.ts | CLI entry point |
| src/tui.ts | Interactive TUI |
| src/types.ts | TypeScript interfaces |

## Critical Constraints
- No TikTok authentication required (uses Google SERP to find videos)
- Browser runs headless:false for captcha handling
- Requires OPENROUTER_API_KEY env var for AI extraction

## Documentation
- Feature docs: docs/google-scraper/, docs/ai-extractor/, docs/processor/
- Build: docs/build-and-run.md
- Decisions: docs/adr/

## Deleted Features
- `login.ts` - deleted, auth no longer needed via Google proxy approach