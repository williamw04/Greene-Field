# AI Extractor Component

## Purpose
Extracts named locations (restaurants, cafes, shops, landmarks) from TikTok video descriptions and subtitles using AI models via OpenRouter API.

## Key Methods

| Method | Purpose | File:Line |
|--------|---------|-----------|
| `extractLocations()` | Extract locations from description + subtitles | ai-extractor.ts:21 |
| `buildPrompt()` | Construct prompt for location extraction | ai-extractor.ts:41 |
| `callModel()` | Call OpenRouter API with fallback models | ai-extractor.ts:61 |
| `parseResponse()` | Parse JSON from model response | ai-extractor.ts:95 |

## How It Works

1. **Prompt Construction**: Builds a prompt instructing the model to extract named places as JSON
2. **Model Iteration**: Tries a series of free models in priority order until one succeeds
3. **API Call**: Sends request to OpenRouter with custom HTTP headers
4. **Response Parsing**: Extracts JSON array from model output, filters invalid entries
5. **Fallback**: Uses multiple free models (gemma, llama, mistral, qwen) to handle API failures

## Weird Details

### 1. Hardcoded Free Models
```typescript
// ai-extractor.ts:3-8
const FALLBACK_MODELS = [
  'google/gemma-3-27b-it:free',
  'meta-llama/llama-4-maverick:free',
  'mistralai/mistral-small-3.1-24b-instruct:free',
  'qwen/qwen3-32b:free',
];
```
**What it does**: Cycles through free tier models on OpenRouter.
**Why**: Avoids API costs; free models have rate limits so fallback chain handles failures.

### 2. JSON Extraction via Regex
```typescript
// ai-extractor.ts:96
const jsonMatch = content.match(/\[[\s\S]*?\]/);
```
**What it does**: Extracts first JSON array from model response using regex.
**Why**: Models may wrap JSON in markdown code blocks or add commentary; regex extracts the array portion.

### 3. Custom HTTP Headers
```typescript
// ai-extractor.ts:72-73
'HTTP-Referer': 'https://tiktok-scraper.local',
'X-Title': 'TikTok Location Extractor',
```
**What it does**: Sets OpenRouter tracking headers.
**Why**: OpenRouter requires these for analytics/tracking free tier usage.

## Source
- Main file: src/ai-extractor.ts
- Related: src/types.ts, src/processor.ts