# Feature: Google TikTok Scraper

## Purpose
Discover TikTok videos via Google Search and scrape metadata for location extraction pipeline.

## User Scenarios
- User runs search for "best coffee shops NYC" → finds TikTok videos → scrapes metadata
- User needs view counts, descriptions, location tags, and captions for each video

## What Should Happen
- [x] Search Google SERP for query + "tiktok"
- [x] Extract TikTok URLs, classify as video or discover pages
- [x] Scrape additional videos from discover pages if SERP insufficient
- [x] For each video: extract description, stats, location tag, VTT captions
- [x] Handle captchas with 15s manual intervention pause

## Status
- [x] Inferred from code - needs human verification