# ADR 0001: Google SERP Discovery Instead of TikTok Login

## Context
TikTok requires authentication to access search results and rate-limits unauthenticated sessions.

## Decision
Use Google SERP to discover TikTok video URLs instead of authenticating directly with TikTok.

## Why
[NEEDS HUMAN INPUT]

## Consequences
- No TikTok login required
- Discovers videos through Google's search index
- Can extract view counts from SERP cite elements
- May miss very new videos not yet indexed by Google