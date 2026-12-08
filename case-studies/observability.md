# Observability and evaluation — Measuring agent workflows

## Problem

It is difficult to improve an agent workflow if cost, quality, retries and human interventions are invisible. I want to understand which models and workflow designs are appropriate for particular tasks, rather than relying on subjective impressions alone.

## Current work

I have explored task-dependent model selection and initiated planning for token-usage diagnostics across my Hermes environments. This is a measurement initiative, not a claim that a complete telemetry or evaluation system is deployed.

## Proposed measurement contract

| Signal | Purpose |
|---|---|
| Task and run identifier | Correlate artifacts and attempts |
| Model and task category | Compare like-for-like runs |
| Input/output tokens when available | Understand resource consumption |
| Duration and retry count | Identify inefficient workflows |
| Test and review outcomes | Measure verifiable correctness |
| Human intervention and reason | Identify automation bottlenecks |
| Missing telemetry fields | Avoid false precision |

## Proposed experiment

1. Select a bounded task and freeze its starting repository state and acceptance criteria.
2. Run comparable attempts with different model or workflow configurations.
3. Collect available usage metrics and test results, and record human interventions.
4. Review the resulting changes against the same criteria.
5. Change one workflow variable and repeat.

No benchmark results are claimed yet. This is an explicit next step towards evidence-driven improvements in agent-assisted engineering.
