# Feature: AI Location Extractor

## Purpose
Extract named locations from video descriptions and subtitles using OpenRouter API.

## User Scenarios
- Video description mentions "We went to Central Perk Cafe" → extract "Central Perk Cafe" as location

## What Should Happen
- [x] Extract location names from description text
- [x] Also check subtitles/captions for location mentions
- [x] Return structured {name, type} objects
- [x] Fallback to backup models if primary fails

## Status
- [x] Inferred from code - needs human verification