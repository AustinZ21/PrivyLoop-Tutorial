---
layout: default
title: Chapter 9: Spec-Driven Workflow
---

# Chapter 9: Spec-Driven Workflow

PrivyLoop now has a repo-local spec-driven scaffold, similar in spirit to what was added to EggHatch-AI.

That shows up as:

- `.agents/skills/`
- `.specify/`
- `AGENTS.md`
- a project-specific constitution

## Why This Helps Here

PrivyLoop is already a larger, more layered repo. That makes drift a real risk:

- product docs and implementation can diverge
- cloud and self-hosted assumptions can blur together
- extension, dashboard, and AI work can move at different speeds

The spec-driven scaffold helps create a repeatable path for feature work.

```mermaid
flowchart LR
    Specify["$speckit-specify"] --> Clarify["$speckit-clarify"]
    Clarify --> Plan["$speckit-plan"]
    Plan --> Tasks["$speckit-tasks"]
    Tasks --> Analyze["$speckit-analyze"]
    Analyze --> Implement["$speckit-implement"]
```

## What The Constitution Should Do

For a repo like PrivyLoop, the constitution is most useful when it keeps the project honest about:

- privacy trust boundaries
- explainability versus black-box behavior
- self-hosted versus managed-cloud promises
- platform-connector scope

