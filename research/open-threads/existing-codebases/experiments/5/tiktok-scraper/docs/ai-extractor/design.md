# AI Extractor

## Purpose
Uses LLM (via OpenRouter) to extract location names from TikTok video descriptions and subtitles that aren't explicitly tagged with TikTok's POI (Point of Interest) system.

## Key Methods
- `extractLocations()`: Main entry point, tries models in sequence until one succeeds
- `buildPrompt()`: Constructs prompt for location extraction
- `callModel()`: Makes API call to OpenRouter
- `parseResponse()`: Extracts JSON array from model response

## How It Works
1. Build prompt asking for named locations (restaurants, cafes, parks, etc.)
2. Try preferred model first, then fallback models if it fails
3. Parse response to extract JSON array of {name, type} objects
4. Filter out generic references, hashtags, city names
5. Return empty array if no specific locations found

## Weird Details
- **Fallback model chain**: Tries multiple free models (gemma, llama, mistral, qwen) in sequence - if one fails, moves to next
- **JSON extraction via regex**: Model output may contain markdown fences, so `parseResponse()` uses regex to extract the JSON array
- **Temperature 0**: Uses deterministic output for consistent parsing

## Source
- Main: src/ai-extractor.ts
- Related: src/processor.ts (uses AiExtractor), src/types.ts (AiExtractedLocation)