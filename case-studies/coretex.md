# Coretex — Context and knowledge architecture

## Problem

Agent sessions lose continuity when useful decisions, constraints and knowledge remain scattered across conversations. Simply accumulating more text does not guarantee that the next agent receives relevant, trustworthy context.

## Approach

Coretex is my ongoing personal knowledge-system project, built around an Obsidian vault and Hermes agents. I explore a separation between capturing information, curating it and retrieving it for later tasks.

```mermaid
flowchart LR
  A[Capture] --> B[Inbox]
  B --> C[Curation]
  C --> D[Structured knowledge]
  D --> E[Retrieval]
  E --> F[Agent task context]
```

The diagram represents the intended information lifecycle.

## Design principles

- Separate raw capture from curated knowledge.
- Give agents role-specific instructions rather than indiscriminate access to all context.
- Preserve decisions and handovers across sessions.
- Treat information quality and context relevance as engineering concerns.
- Introduce curator and auditor responsibilities to limit knowledge drift.

## Status

The vault and Hermes-based agent environment are ongoing work. Role design and structured knowledge processes are being developed. I do not claim a production-grade RAG service, measured retrieval quality or a completed autonomous knowledge pipeline.

## Next validation steps

Test retrieval against a small set of representative questions, measure whether retrieved context supports correct answers, and document failure modes such as stale information, missing provenance and conflicting records.
