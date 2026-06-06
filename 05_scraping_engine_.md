---
layout: default
title: Chapter 5: Scraping Engine
---

# Chapter 5: Scraping Engine

The scraping engine is where PrivyLoop stops being a normal dashboard app and becomes a privacy monitoring system.

Its job is to:

- decide how a scan should run
- coordinate a platform-specific scraper
- enforce timeouts and fallback behavior
- convert extracted settings into template-aware storage

## Main Entry Point

```text
packages/core/src/scraping/scraping-engine.ts
```

## Flow

```mermaid
flowchart TD
    Context["Scraping context"] --> Platform["Resolve platform config"]
    Platform --> Scraper["Get platform scraper"]
    Scraper --> Execute["Run scrape with timeout"]
    Execute --> Template["Find or create privacy template"]
    Template --> Compress["Compress user settings"]
    Compress --> Store["Store snapshot and changes"]
    Store --> AI["Ensure AI analysis exists"]
```

## Why This Is Important

The engine is where several product promises meet:

- background monitoring
- data compression and reuse
- historical diffing
- AI-backed interpretation

That makes it one of the best places to understand PrivyLoop's real system shape.

