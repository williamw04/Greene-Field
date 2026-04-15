# Feature: Results Processor

## Purpose
Process scraped videos into deduplicated location extractions with social proof scores.

## User Scenarios
- Multiple videos mention same restaurant → aggregate into single entry with combined engagement

## What Should Happen
- [x] Extract location tags from videos with POI (point of interest) tags
- [x] Run AI extraction on descriptions/subtitles if configured
- [x] Deduplicate locations by normalized name
- [x] Aggregate social proof (likes, comments, shares, plays) across duplicates
- [x] Sort by total engagement
- [x] Filter by minimum engagement threshold

## Status
- [x] Inferred from code - needs human verification