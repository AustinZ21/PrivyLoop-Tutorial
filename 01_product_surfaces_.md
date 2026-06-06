---
layout: default
title: Chapter 1: Product Surfaces
---

# Chapter 1: Product Surfaces

PrivyLoop is easiest to understand as a product with **three linked surfaces**:

1. a landing page that frames the privacy problem
2. a dashboard that organizes privacy state into cards and actions
3. a browser extension workflow that helps gather privacy settings from real platforms

This matters because the repository is a monorepo, and monorepos can feel abstract until you understand the user-facing flow first.

## The Core Product Promise

PrivyLoop wants to help users do three things:

- monitor privacy settings across platforms
- understand what those settings mean in plain English
- take action when privacy posture changes

That promise is stronger than "we built a dashboard." It is closer to a **privacy control workflow**.

## Surface Map

```mermaid
flowchart LR
    Landing["Landing & onboarding"] --> Auth["Auth + account setup"]
    Auth --> Dashboard["Privacy dashboard"]
    Extension["Browser extension"] --> Dashboard
    Dashboard --> Actions["Recommendations and direct action links"]
```

## Why This Split Is Helpful

- The landing page sells the product story.
- The dashboard turns privacy state into an operational interface.
- The extension gives the product a path into real platform settings without asking users to manually reconstruct everything.

## What To Look At In The Repo

- `packages/web/src/app/page.tsx`
- `packages/web/src/app/dashboard/page.tsx`
- `packages/web/src/components/privacy-dashboard.tsx`
- `packages/extension/popup/`
- `packages/extension/background/service-worker.js`

This tutorial follows that same progression: product surface first, then implementation detail.

