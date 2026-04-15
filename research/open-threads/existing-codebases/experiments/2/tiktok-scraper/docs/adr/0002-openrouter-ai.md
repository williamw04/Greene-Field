# ADR-002: OpenRouter for AI Location Extraction

## Context
The system uses AI to extract location names from video descriptions and subtitles.

## Decision
Use OpenRouter API with free tier models (gemma, llama, mistral, qwen) as fallback chain.

## Why
[NEEDS HUMAN INPUT]

OpenRouter provides:
- Unified API for multiple LLM providers
- Free tier with reasonable limits
- Built-in fallback mechanism for rate limits