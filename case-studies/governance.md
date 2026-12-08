# Agent governance — From instructions to quality gates

## Problem

An agent can produce plausible code while misunderstanding scope, drifting from requirements or making changes that are difficult to review. A successful response is not equivalent to a successful engineering outcome.

## Current approach

My ongoing projects use explicit scope, specification artifacts, review steps and human approval. I have also explored role separation for planning, implementation, review and drift control, including a janitor-agent concept.

| Role | Intended responsibility | Evidence to review |
|---|---|---|
| Planner | Clarify requirements and decompose work | Specification and task plan |
| Implementer | Make scoped changes | Diff and implementation notes |
| Reviewer | Challenge correctness and scope | Findings and test evidence |
| Janitor | Identify drift and obsolete artifacts | Audit findings |
| Human owner | Approve consequential changes | Explicit decision |

These roles describe the target operating model; not all are integrated into an automated pipeline.

## Example quality contract — proposed

For an isolated migration task, require an approved task identifier, a reviewable diff, relevant passing tests and documented unresolved findings. Reject changes to protected production branches. Treat unavailable tests as missing evidence, not success.

The next step is to encode such contracts into deterministic checks where possible, and use model-based evaluations for criteria that cannot be captured by deterministic tests alone.
