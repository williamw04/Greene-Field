# ADR: OpenRouter for AI Extraction

## Context
Location extraction uses OpenRouter API instead of direct LLM APIs.

## Decision
Use OpenRouter (`openrouter.ai/api/v1/chat/completions`) with fallback models.

## Why
[NEEDS HUMAN INPUT - reason not documented in code]

Benefits observed: Provides multiple free models as fallback if primary fails.