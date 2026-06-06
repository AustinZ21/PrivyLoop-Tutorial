---
layout: default
title: PrivyLoop Codebase Guide
description: Learn how PrivyLoop turns privacy snapshots, platform scraping, and AI explanations into one privacy control workflow.
---

PrivyLoop is a privacy intelligence platform for monitoring, interpreting, and managing privacy changes across major online platforms. The product blends three surfaces:

- a marketing and onboarding experience
- a privacy dashboard for connected platform monitoring
- a browser extension workflow that reaches into platform settings pages

This tutorial is designed to explain the current repository with the same depth as `EggHatch-AI-Tutorial`, but through a visual language that matches PrivyLoop's dark dashboard UI.

**Source Repository:** [AustinZ21/Privyloop](https://github.com/AustinZ21/Privyloop)

<div class="image-stack">
  <img src="{{ site.baseurl }}/assets/images/privyloop-landing.png" alt="PrivyLoop landing page" />
  <img src="{{ site.baseurl }}/assets/images/privyloop-dashboard.png" alt="PrivyLoop dashboard" />
  <img src="{{ site.baseurl }}/assets/images/privyloop-extension.png" alt="PrivyLoop browser extension popup" />
</div>

## System Shape

```mermaid
flowchart LR
    EXT["Browser Extension"] --> SCRAPE["Scraping Engine"]
    SCRAPE --> TEMPLATE["Template System"]
    TEMPLATE --> SNAP["Privacy Snapshots"]
    SNAP --> AI["AI Analysis Service"]
    AI --> WEB["Next.js Dashboard"]
    WEB --> AUTH["Better Auth"]
    WEB --> DB["PostgreSQL"]
```

## What This Tutorial Covers

- the product surfaces users actually see
- the Next.js dashboard composition
- auth and route protection
- the storage and schema model
- scraping orchestration and platform-specific adapters
- AI-powered explanation generation
- the browser extension message flow
- the repo's new spec-driven workflow
- graphify outputs for large-repo navigation

## Recommended Reading Order

1. Product Surfaces
2. Dashboard Experience
3. Auth & Protected Routes
4. Scraping Engine
5. Platform Registry & Scrapers
6. AI Analysis Pipeline
7. Browser Extension
8. Data Model & Storage
9. Spec-Driven Workflow
10. Graphify Navigation

## Chapters

<div class="chapter-grid">
  <a class="chapter-card" href="{{ site.baseurl }}/01_product_surfaces_.html">
    <span class="chapter-card__number">01</span>
    <span class="chapter-card__title">Product Surfaces</span>
    <span class="chapter-card__copy">Landing page, dashboard, and extension as one privacy control experience.</span>
  </a>
  <a class="chapter-card" href="{{ site.baseurl }}/02_dashboard_experience_.html">
    <span class="chapter-card__number">02</span>
    <span class="chapter-card__title">Dashboard Experience</span>
    <span class="chapter-card__copy">How the main dashboard composes cards, analytics affordances, and action flows.</span>
  </a>
  <a class="chapter-card" href="{{ site.baseurl }}/03_auth_and_protected_routes_.html">
    <span class="chapter-card__number">03</span>
    <span class="chapter-card__title">Auth & Protected Routes</span>
    <span class="chapter-card__copy">Better Auth, modal flows, protected pages, and where the current local pain points live.</span>
  </a>
  <a class="chapter-card" href="{{ site.baseurl }}/04_data_model_and_storage_.html">
    <span class="chapter-card__number">04</span>
    <span class="chapter-card__title">Data Model & Storage</span>
    <span class="chapter-card__copy">Users, platforms, privacy templates, snapshots, and the dual self-hosted/cloud story.</span>
  </a>
  <a class="chapter-card" href="{{ site.baseurl }}/05_scraping_engine_.html">
    <span class="chapter-card__number">05</span>
    <span class="chapter-card__title">Scraping Engine</span>
    <span class="chapter-card__copy">The orchestration layer that turns platform scanning into stored privacy state.</span>
  </a>
  <a class="chapter-card" href="{{ site.baseurl }}/06_platform_registry_and_scrapers_.html">
    <span class="chapter-card__number">06</span>
    <span class="chapter-card__title">Platform Registry & Scrapers</span>
    <span class="chapter-card__copy">Google, Facebook, LinkedIn, and the connector pattern used for platform-specific extraction.</span>
  </a>
  <a class="chapter-card" href="{{ site.baseurl }}/07_ai_analysis_pipeline_.html">
    <span class="chapter-card__number">07</span>
    <span class="chapter-card__title">AI Analysis Pipeline</span>
    <span class="chapter-card__copy">How Gemini, OpenAI fallback, and heuristic analysis turn settings into plain-English guidance.</span>
  </a>
  <a class="chapter-card" href="{{ site.baseurl }}/08_browser_extension_.html">
    <span class="chapter-card__number">08</span>
    <span class="chapter-card__title">Browser Extension</span>
    <span class="chapter-card__copy">Popup actions, service worker messaging, and the extension's role in privacy monitoring.</span>
  </a>
  <a class="chapter-card" href="{{ site.baseurl }}/09_spec_driven_workflow_.html">
    <span class="chapter-card__number">09</span>
    <span class="chapter-card__title">Spec-Driven Workflow</span>
    <span class="chapter-card__copy">How `.specify/` and Codex skills now shape feature planning and implementation in this repo.</span>
  </a>
  <a class="chapter-card" href="{{ site.baseurl }}/10_graphify_navigation_.html">
    <span class="chapter-card__number">10</span>
    <span class="chapter-card__title">Graphify Navigation</span>
    <span class="chapter-card__copy">How `graphify-out/` helps make sense of a larger monorepo with many packages and services.</span>
  </a>
</div>
