---
layout: default
title: Chapter 6: Platform Registry & Scrapers
---

# Chapter 6: Platform Registry & Scrapers

PrivyLoop does not hardcode one giant scraping script. It uses a registry plus platform-specific scrapers.

## What This Buys You

- bounded responsibility per platform
- easier maintenance when one platform changes
- clearer testability
- a path to gradual platform expansion

## Current Platform Focus

The repository prominently includes:

- Google
- Facebook
- LinkedIn

These scrapers are enough to show the intended connector pattern.

## Flow

```mermaid
flowchart LR
    Registry["Platform registry"] --> Google["Google scraper"]
    Registry --> Facebook["Facebook scraper"]
    Registry --> LinkedIn["LinkedIn scraper"]
    Scraper["Chosen scraper"] --> Extract["Extract privacy settings"]
    Extract --> Normalize["Normalize into shared shape"]
```

## Key Files

- `packages/core/src/scraping/platform-registry.ts`
- `packages/core/src/scraping/platforms/google.ts`
- `packages/core/src/scraping/platforms/facebook.ts`
- `packages/core/src/scraping/platforms/linkedin.ts`

The registry pattern makes this repo feel more like a real extensible product system than a one-off crawler.

