# 0001: Google SERP Instead of TikTok Native Search

## Status
Accepted

## Context
TikTok has aggressive anti-bot measures on its native search. The scraper needs to discover video URLs to scrape.

## Decision
Route all searches through Google SERP (Search Engine Results Page) instead of TikTok's native search. Append "tiktok" to queries and parse the resulting video links.

## Consequences
- Bypasses TikTok's anti-bot on search
- Adds Google as a dependency (may show captchas)
- Requires additional parsing step to extract video URLs
- View counts from Google SERP may differ from actual counts

---

# 0002: Playwright Over Puppeteer

## Status
Accepted

## Context
Need a browser automation tool that can bypass TikTok's detection.

## Decision
Use Playwright (with playwright-extra and puppeteer-extra-plugin-stealth) rather than Puppeteer alone. The stealth plugin handles automation detection evasion.

## Consequences
- Chromium only (tested)
- Larger dependency footprint than Puppeteer
- Stealth mode may break if TikTok updates detection

---

# 0003: AI Location Extraction via OpenRouter

## Status
Accepted

## Context
Extracting structured location data from video descriptions requires understanding natural language.

## Decision
Call OpenRouter API with free models (gemma-3-27b-it, llama-4-maverick, etc.) to extract locations from descriptions and subtitles. Fallback through models on failure.

## Consequences
- Requires API key (free tier available)
- Adds network latency to pipeline
- Graceful degradation: returns empty on failure
- Cost is minimal with free models