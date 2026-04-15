# AI Location Extractor

## Purpose
Extracts named locations (restaurants, cafes, shops, landmarks) from TikTok video descriptions and subtitles using OpenRouter API.

## Key Methods
- `extractLocations(description, subtitles)`: Main entry - tries each model until one succeeds
- `buildPrompt(description, subtitles)`: Constructs prompt for location extraction
- `callModel(model, prompt)`: Calls OpenRouter chat completions API
- `parseResponse(content)`: Extracts JSON array from model response

## How It Works
1. Build prompt asking for named locations as JSON array
2. Try preferred model first, then fallback models in order
3. Extract JSON array from response using regex
4. Filter for valid location objects (name length > 2)
5. Return array of `{name, type}` objects

## Weird Details
- **Fallback models**: Tries 4 free models in sequence if primary fails (ai-extractor.ts:3-8)
- **JSON extraction via regex**: Models may return markdown code blocks, so extract first `[...]` match (ai-extractor.ts:96-97)
- **HTTP-Referer required**: OpenRouter requires valid referer header or returns 403 (ai-extractor.ts:72)

## Source
- Main: src/ai-extractor.ts
- Used by: src/processor.ts