# ADR-001: Google SERP as Primary Discovery Mechanism

## Context
The scraper discovers TikTok videos by searching Google instead of TikTok directly.

## Decision
Search Google for `query tiktok` and extract video URLs from SERP results.

## Why
[NEEDS HUMAN INPUT]

TikTok's own search requires authentication and has aggressive bot detection. Google SERP provides:
- Public access without auth
- Video thumbnails with metadata (views, creator)
- Discover page links for additional results