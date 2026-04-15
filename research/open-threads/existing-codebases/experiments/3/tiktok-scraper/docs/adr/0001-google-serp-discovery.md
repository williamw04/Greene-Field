# ADR: Google SERP Discovery

## Context
The scraper discovers TikTok videos by searching Google instead of TikTok's own search.

## Decision
Use Google SERP (`google.com/search?q=query tiktok`) to find TikTok video URLs.

## Why
[NEEDS HUMAN INPUT - reason not documented in code]

Alternative considered: Direct TikTok search API - but TikTok requires authentication and has stricter rate limiting.