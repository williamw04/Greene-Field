# TikTok Scraper

TypeScript/Node.js project that scrapes TikTok videos via Google SERP to discover NYC hidden gems. Uses Playwright with stealth anti-detection, supports AI-powered location extraction via OpenRouter.

## File Map

| Path | Purpose | When to read |
|------|---------|--------------|
| `README.md` | Project overview and usage | First time, quick start |
| `docs/build-and-run.md` | Build instructions, testing, configuration | Development setup |
| `src/index.ts` | Library entry point, runScraper export | Programmatic usage |
| `src/google-scraper.ts` | Core scraper: Google SERP → TikTok scraping | Understanding the pipeline |
| `src/ai-extractor.ts` | OpenRouter AI location extraction | AI feature |
| `src/types.ts` | TypeScript interfaces and defaults | Data structures |
| `src/tui.ts` | Interactive terminal UI | Using the TUI mode |
| `src/cli.ts` | Command-line interface | CLI mode |

## Critical Constraints

- **Auth required**: Must run `npm run login` (not defined in package.json - TODO) before scraping
- **Cookies expire**: Re-authenticate periodically
- **No commercial use**: TikTok may detect automation - use responsibly
- **API key needed**: Set `OPENROUTER_API_KEY` for AI extraction

## Development

```bash
npm install
npx playwright install chromium
npm run start       # Interactive TUI
npm run scrape      # CLI mode
npm run build       # Compile to dist/
```

## Documentation

- [Architecture](docs/architecture.md)
- [Conventions](docs/conventions.md)
- Component docs: `docs/google-scraper/design.md`, `docs/ai-extractor/design.md`
- ADRs: `docs/adr/0001-google-serp.md`