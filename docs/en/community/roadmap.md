---
title: Roadmap
description: Firefly evolution direction.
---

# Roadmap

Firefly evolves around one principle: stabilize core scheduling semantics first, then add platform capabilities through independent modules.

## Current release: v1.2.5

v1.2.5 persists key quota admission and Outbox events, adds them to Execution timelines, and provides redacted diagnostic exports. Human timing for onboarding, job creation, and incident diagnosis in a fresh environment remains open; the measured results will guide workflow changes. v1.2.4 added source-by-source action-center pagination and stable failed-event cursors.

## Near Term

- Improve Admin API request and response examples
- Add more Spring Boot Starter examples
- Decide whether cross-source alert queries are needed from field incident-diagnosis records
- Expand Prometheus alert templates
- Add compatibility tests for external plugins
- Expand capacity-report operating examples and real PostgreSQL/MySQL performance baselines

## Mid Term

- tracing plugin
- more Executor transports
- import and export for jobs
- cluster maintenance tools
- schema migration tooling improvements
- elastic quota and burst credits after admission and accounting semantics are explicitly defined

## Long-Term Principles

- Do not put web, storage, monitoring, or transport protocols into scheduler-core
- Do not let default time zones define job semantics
- Do not generate unfenced executions when the database is unavailable
- Do not re-couple Admin UI and Java API
- Do not auto-apply quota recommendations or present historical peaks as machine-learned capacity guarantees
