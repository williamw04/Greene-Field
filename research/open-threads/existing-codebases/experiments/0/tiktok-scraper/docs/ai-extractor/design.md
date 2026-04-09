# AiExtractor Design

## Purpose
Extracts structured location data from video descriptions and subtitles using AI.

## Class Structure

```typescript
class AiExtractor {
  private apiKey: string
  private models: string[]

  constructor(apiKey: string, preferredModel?: string)
  async extractLocations(desc, subtitles?): AiExtractedLocation[]
}
```

## Behavior

1. **Build prompt**: Constructs instructions asking for JSON array of locations
2. **Call model**: POST to OpenRouter API with prompt
3. **Fallback**: If one model fails, try next in the fallback list
4. **Parse response**: Extract JSON from model output using regex
5. **Return**: Filtered array of { name, type } objects

## Model Fallback Chain

1. User-specified or default: `google/gemma-3-27b-it:free`
2. `meta-llama/llama-4-maverick:free`
3. `mistralai/mistral-small-3.1-24b-instruct:free`
4. `qwen/qwen3-32b:free`

## Error Handling

- Any API failure logs to console and continues to next model
- Returns empty array if all models fail
- Graceful degradation allows scraping to continue even if AI fails

## Limitations (Agent-Generated Draft)

- No caching of results
- No rate limiting between calls
- Regex JSON extraction is fragile (assumes single array in response)
- No validation that extracted locations are real places