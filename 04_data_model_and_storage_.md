---
layout: default
title: Chapter 4: Data Model & Storage
---

# Chapter 4: Data Model & Storage

PrivyLoop's data model is one of its strongest architectural ideas. The repo is not simply storing full privacy states over and over. It is trying to separate:

- shared platform-level structure
- user-specific privacy settings
- historical snapshots
- audit and auth data

## Key Tables

- `users`
- `platforms`
- `privacy_templates`
- `privacy_snapshots`
- `user_platform_connections`
- `audit_logs`

## The Core Pattern

```mermaid
flowchart LR
    Platform["Platform"] --> Template["Privacy Template"]
    User["User"] --> Connection["User Platform Connection"]
    Connection --> Snapshot["Privacy Snapshot"]
    Template --> Snapshot
    Snapshot --> Audit["Audit / change history"]
```

## Why This Matters

This model makes PrivyLoop more than a static UI. It makes it possible to:

- reuse shared privacy templates
- store user-specific differences efficiently
- compare scans over time
- attach AI explanations to template structures

That is a strong product architecture decision because it aligns storage with the actual problem space.

## Important Code Areas

- `packages/core/src/database/schema/`
- `packages/core/src/database/operations/`
- `packages/core/src/scraping/template-system.ts`

