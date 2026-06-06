---
layout: default
title: Chapter 7: AI Analysis Pipeline
---

# Chapter 7: AI Analysis Pipeline

PrivyLoop uses AI for explanation, not just for novelty.

The AI layer turns structured privacy templates into:

- plain-English summaries
- category-level insights
- risk framing
- user-facing recommendations

## Main Pieces

- `packages/core/src/services/ai/analysis-service.ts`
- `packages/core/src/services/ai/analysis-prompt.ts`
- `packages/core/src/services/ai/gemini-client.ts`
- `packages/core/src/services/ai/openai-client.ts`

## Flow

```mermaid
flowchart LR
    Template["Privacy template"] --> Prompt["Build analysis prompt"]
    Prompt --> Gemini["Gemini client"]
    Gemini --> OpenAI["OpenAI fallback"]
    OpenAI --> Heuristic["Heuristic fallback"]
    Heuristic --> Persist["Persist ai_analysis to template"]
    Persist --> UI["Render plain-English explanation in product UI"]
```

## Why This Is Good Product Design

PrivyLoop is not using AI to invent privacy state. It is using AI to **interpret** privacy state.

That is a stronger and safer use of AI because:

- the structured source data still matters
- model output is bounded by the template content
- there is a fallback path if providers are unavailable

This is one of the repo's clearest examples of AI being used as a product layer rather than a vague feature.

