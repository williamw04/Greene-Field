# ADR 0002: AI Location Extraction via OpenRouter

## Context
Need to extract specific location names from free-form video descriptions and subtitles.

## Decision
Use OpenRouter API with free tier models (gemma, llama, mistral, qwen) to extract structured location data.

## Why
[NEEDS HUMAN INPUT]

## Consequences
- Requires OPENROUTER_API_KEY environment variable
- Uses model fallback chain for reliability
- Adds latency to processing pipeline
- May miss locations if LLM fails to extract them
- Free tier models have rate limits