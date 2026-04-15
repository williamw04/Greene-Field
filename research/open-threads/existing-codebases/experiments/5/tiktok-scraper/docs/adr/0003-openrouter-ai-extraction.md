# ADR 0003: Use OpenRouter for AI Location Extraction

## Context
Need to extract location names from video descriptions and captions that aren't explicitly tagged.

## Decision
Use OpenRouter API to access multiple free LLMs (google/gemma, meta/llama, mistral, qwen) with automatic fallback.

## Why
[NEEDS HUMAN INPUT - why OpenRouter vs direct API access, local models, or other extraction methods]

## Implementation Details
- Free tier models preferred (gemma-3-27b-it:free, etc.)
- Fallback chain: try preferred model first, then each fallback in sequence
- Temperature 0 for deterministic JSON output
- Extract JSON via regex from model response

## Consequences
- No API cost for free models
- Reliability depends on free tier availability
- Fallback chain adds latency but improves success rate
- Requires OPENROUTER_API_KEY environment variable