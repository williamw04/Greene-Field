# AI Extractor

## Purpose
Extracts location names from TikTok video descriptions and subtitles using LLMs via OpenRouter API.

## Key Methods
- `extractLocations()`: Main entry point - extracts locations from description/subtitles
- `buildPrompt()`: Constructs prompt for the LLM with extraction rules
- `callModel()`: Makes API call to OpenRouter
- `parseResponse()`: Extracts JSON array from LLM response

## How It Works
1. Build prompt with video description and optional subtitles
2. Call OpenRouter API with prompt
3. Parse JSON response for location objects
4. Fallback to alternate models if primary fails

## Weird Details
- Uses model fallback chain: tries preferred model first, then cycles through `FALLBACK_MODELS` (gemma, llama, mistral, qwen).
- Returns `[]` if no locations found or all models fail.
- Filters out locations with names < 3 characters or that are just hashtags.

## Source
- Main: src/ai-extractor.ts
- Related: src/processor.ts, src/types.ts