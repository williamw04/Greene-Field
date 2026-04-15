# ADR 0001: Use Google SERP for Video Discovery

## Context
TikTok requires authentication to access search results. The original approach used login with cookies, but TikTok's login wall and cookie expiration made this unreliable.

## Decision
Use Google Search Engine Results Pages (SERP) to discover TikTok video URLs instead of authenticating with TikTok directly.

## Why
[NEEDS HUMAN INPUT - reason for choosing Google SERP over other alternatives like TikTok API, web scraping without auth, or other methods]

## Consequences
- No TikTok login required
- More resilient to TikTok anti-automation measures
- View counts come from SERP `<cite>` elements rather than TikTok API
- Some videos may not appear in Google results