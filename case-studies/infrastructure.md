# Agent infrastructure — Distributed development environments

## Problem

I want to work with coding agents across devices and execution environments without making the production host the default development machine.

## Environment

- Linux x86 development host (HP EliteDesk).
- ARM Linux host (Raspberry Pi) running existing services.
- Windows development laptop and mobile client.
- Codex CLI, Hermes, SSH, Tailscale, Git and self-hosted services.

```mermaid
flowchart TD
  A[Desktop or mobile client] --> B[Remote agent access]
  B --> C[x86 development host]
  B --> D[ARM service host]
  C --> E[Isolated development work]
  D --> F[Existing production services]
```

## Engineering considerations

Connectivity is only an enabling layer. The important concerns are execution location, repository state, permissions, environment dependencies and protection of production workloads. I use explicit host verification and separate development branches to reduce the risk of changes being made in the wrong environment.

## Status

Codex CLI has been installed on both Linux hosts, and remote connectivity has been established. Cross-client session continuity and the complete migration development environment remain areas of ongoing work. The diagram does not imply a centralized autonomous scheduler or enforcement of all access boundaries.

Private network addresses, authentication details and host configurations are intentionally excluded.
