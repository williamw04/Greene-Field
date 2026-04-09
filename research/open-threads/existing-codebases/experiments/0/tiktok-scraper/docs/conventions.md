# Conventions

## File Naming

- **TypeScript files**: kebab-case (`google-scraper.ts`, `ai-extractor.ts`)
- **Debug scripts**: `debug-*.ts` prefix
- **Test files**: `test-*.ts` prefix

## Code Style

### Naming Conventions
- **Classes**: PascalCase (`GoogleTikTokScraper`, `AiExtractor`)
- **Interfaces**: PascalCase with descriptive suffix (`TikTokScraperInput`, `TikTokVideo`)
- **Functions**: camelCase
- **Constants**: PascalCase for exported (`DEFAULT_INPUT`, `FALLBACK_MODELS`)

### Imports
- ES modules with `.js` extension in imports: `import { X } from './file.js'`
- Relative paths only (no absolute imports)
- Named exports preferred

### Error Handling
- Try-catch with error message extraction
- Errors collected in stats.errors array rather than thrown
- Console.log for operational messages

### Async Patterns
- Async/await throughout
- Random delays between operations (1000-3000ms) to avoid rate limiting

## Project Structure

```
src/
├── *.ts              # Source files (17 files total)
dist/                 # Compiled output (gitignored)
output/               # Scraper results (gitignored)
docs/                 # Documentation
auth/                 # Cookies (gitignored)
```

## Testing

- No unit test framework
- Integration tests in `src/test-scrape.ts`
- Debug scripts for component inspection

## Build & Run

- **Build**: `npm run build` → TypeScript → dist/
- **Dev**: `tsx` for direct execution (no build required)
- **Scripts**: Defined in package.json scripts section

## Missing Conventions

- No ESLint/Prettier config
- No commit message convention enforced
- No branch naming policy
- No PR template
- Single commit so far (no git history to analyze)