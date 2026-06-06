---
layout: default
title: Chapter 2: Dashboard Experience
---

# Chapter 2: Dashboard Experience

The dashboard is the strongest expression of what PrivyLoop is trying to become. It is not just a list of settings. It is an operational workspace for privacy state.

## What The Dashboard Shows

The current `PrivacyDashboard` component presents:

- connected platforms
- current scan activity
- privacy scores
- risk levels
- data point counts
- action buttons such as "View Details"

The mock/default state is already rich enough to communicate product intent, even before every backend integration is fully wired.

## Dashboard Flow

```mermaid
flowchart TD
    Load["Load dashboard shell"] --> Cards["Render platform cards"]
    Cards --> Metrics["Overlay risk, score, last scan, data points"]
    Metrics --> Details["Open analysis/details dialog"]
    Cards --> Upgrade["Show upgrade gating for locked cards"]
```

## Why The UI Matters

PrivyLoop is not a generic admin console. The dashboard uses:

- dark surfaces
- strong contrast
- color-coded risk states
- card-based scanning status

This visual language helps the product feel closer to a security or monitoring surface than a marketing site.

## Key File

The main entry point is:

```text
packages/web/src/components/privacy-dashboard.tsx
```

This file is useful to study because it contains:

- fake/default platform data
- stats summary cards
- card rendering patterns
- navigation and drawer logic
- dialog integration for privacy analysis

## Current Reality

The dashboard is visually stronger than some of the deeper backend wiring. That is not a criticism; it just means the UI is already a good artifact for explaining the product, even where data and auth are still being stabilized.

