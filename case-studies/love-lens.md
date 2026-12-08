# Love Lens — Spec-driven software evolution

## Problem

Love Lens is a private media application with an existing production web client. I want to introduce a native iOS client while preserving the web experience and protecting the running service.

## Technical foundation

React, Vite, Node.js, Express, SQLite, WebAuthn, Nginx and Linux-based self-hosting. The existing web application runs on a Raspberry Pi with external SSD storage. A separate x86 Linux machine is intended for migration development.

## Engineering approach

I use separate specification, implementation plan and task documents to make requirements explicit before coding. During the migration, I reviewed and consolidated agent-generated specifications and established a dedicated migration branch instead of integrating unfinished work into the production branch.

```mermaid
flowchart TD
  A[Requirements] --> B[Specification]
  B --> C[Implementation plan and tasks]
  C --> D[Isolated migration branch]
  D --> E[Implementation and review]
  E --> F[Validation and human approval]
  F --> G[Production integration]
```

This diagram describes the intended delivery process, not a fully automated pipeline.

## Decisions and trade-offs

- Preserve the working production version until the migrated version is functional.
- Separate development from production rather than giving implementation agents unrestricted access to the live service.
- Use reviewable specifications and bounded tasks as handover artifacts.
- Establish specialized planning, implementation and review roles as the workflow matures.

## Status and evidence

The web application is running. The migration branch and specification work exist; the native migration is not complete. Automated end-to-end agent delivery and release gates are not claimed as completed.

A technical walkthrough can cover the private migration branch, specification artifacts and selected implementation decisions, without exposing personal media or production credentials.
