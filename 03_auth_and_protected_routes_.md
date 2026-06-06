---
layout: default
title: Chapter 3: Auth & Protected Routes
---

# Chapter 3: Auth & Protected Routes

PrivyLoop uses a Better Auth-based flow, but auth is also one of the areas where local development complexity is most visible.

## What The Auth Layer Does

- supports email/password login
- supports social providers
- gates dashboard access behind protected routes
- handles verification and redirect logic

The code shows that PrivyLoop is trying to offer a polished auth experience, not just a raw auth API.

## Main Pieces

- `packages/core/src/auth/index.ts`
- `packages/web/src/lib/auth-client.ts`
- `packages/web/src/components/auth/*.tsx`
- `packages/web/src/components/auth/protected-route.tsx`
- `packages/web/src/middleware.ts`

## Flow

```mermaid
sequenceDiagram
    participant User
    participant Landing
    participant Modal as Auth Modal
    participant API as Better Auth Route
    participant Middleware
    participant Dashboard

    User->>Landing: Click Sign In / Get Started
    Landing->>Modal: Open login or signup modal
    Modal->>API: Send auth request
    API-->>Modal: Return session / error
    User->>Dashboard: Visit protected route
    Middleware->>Dashboard: Allow or redirect
```

## Why This Layer Matters

For PrivyLoop, auth is not just account creation. It also shapes:

- whether a user can reach the dashboard
- whether email verification is required
- what subscription or deployment state the UI should assume

## Current Local Friction

The repository currently shows some auth-schema mismatch pain in local development. That itself is informative: it tells you which areas are stable product code and which areas still need environment or schema hardening.

