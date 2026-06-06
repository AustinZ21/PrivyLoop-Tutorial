---
layout: default
title: Chapter 8: Browser Extension
---

# Chapter 8: Browser Extension

The browser extension is one of the most important credibility signals in PrivyLoop. It gives the product a believable path to collecting privacy settings directly from platforms.

## What The Extension Does

- surfaces a popup UI
- detects platform context from the active tab
- triggers scans
- syncs platform configs
- communicates with the dashboard/backend

## Main Files

- `packages/extension/manifest.json`
- `packages/extension/background/service-worker.js`
- `packages/extension/content/privacy-scanner.js`
- `packages/extension/popup/popup.html`
- `packages/extension/popup/popup.js`

<div class="image-stack">
  <img src="{{ site.baseurl }}/assets/images/privyloop-extension.png" alt="PrivyLoop extension popup" />
</div>

## Flow

```mermaid
sequenceDiagram
    participant User
    participant Popup
    participant SW as Service Worker
    participant Tab
    participant API as Local/Remote API

    User->>Popup: Open extension
    Popup->>SW: Request platform configs
    SW->>API: Fetch config metadata
    User->>Popup: Start scan
    Popup->>SW: Open and start scan
    SW->>Tab: Inject privacy scanning flow
    SW->>API: Report results / sync state
```

## Why This Layer Matters

Without the extension, PrivyLoop would mostly be a dashboard plus architecture docs. With it, the repo becomes a more believable privacy monitoring system.

