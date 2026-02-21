# AI and Analysis

## Overview
The backend uses Spring AI with Ollama to provide two AI-driven features:
- Periodic ergonomic analysis (scheduled).
- Contextual Q&A for the dashboard.

## Ollama Configuration
- Base URL: `spring.ai.ollama.base-url`
- Model: `spring.ai.ollama.chat.model`

The default model is configured for Polish and English responses.

## Break Recommendation Strategy
`AIBreakRecommendationStrategy` sends recent activity statistics to the LLM and expects a JSON response. If parsing fails or the AI is unavailable, it falls back to a heuristic analysis based on average intensity.

## Scheduled Analysis
`ErgonomicsAnalysisService` runs every 5 minutes and asks the LLM to provide a short risk assessment for recent activity.

## AI Language
Language selection is controlled by `AiLanguagePreferenceService` and exposed via the `/api/ai/settings` endpoint. Supported values: `PL`, `EN`.
