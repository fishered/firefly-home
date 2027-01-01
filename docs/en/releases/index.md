---
title: Release Note
description: Release dates, change scope, and upgrade entry points for every Firefly version.
---

# Release Note

This page summarizes published Firefly versions. Each version records only the scope handled by that release; installation and environment setup remain in the deployment guide.

| Version | Release date | Features in this version |
|---|---|---|
| [v1.2.6](./v1.2.6.md) | January 1, 2027 | Fix remote dispatch on fresh MySQL; v23 time migration, microsecond event timestamps, executor registration wait |
| [v1.2.5](./v1.2.5.md) | December 24, 2026 | Durable admission and Outbox diagnostics, redacted bundles, two-database container checks; field timing pending |
| [v1.2.4](./v1.2.4.md) | December 18, 2026 | Action-center pagination by source and stable failed-event cursors |
| [v1.2.3](./v1.2.3.md) | December 16, 2026 | Independent action-center data and coverage warnings, role-aware controls |
| [v1.2.2](./v1.2.2.md) | November 23, 2026 | Setup guidance, progressive job creation, an action center, execution diagnosis, and version-checked job edits |
| [v1.2.1](./v1.2.1.md) | November 7, 2026 | Side-effect-free quota dry runs, capacity baselines, deterministic recommendations, quality labels, an Admin preview/apply workflow, and bounded risk exports |
| [v1.1.7](./v1.1.7.md) | October 18, 2026 | Production operations loop: hundred-thousand-row cursor pagination, secure durable event ingress, failed-event recovery, resource admission, and real failure gates |
| [v1.1.5](./v1.1.5.md) | September 30, 2026 | Production backfill and replay: durable cursors, lease fencing, rate and canary controls, failed-target replay, and complete Admin operator workflows |
| [v1.1.4](./v1.1.4.md) | September 24, 2026 | Recoverable-execution hardening: bounded asynchronous readiness, isolated backfill and replay, durable event aggregation, corrected resource/SLA semantics, and complete release gates |
| [v1.1.3](./v1.1.3.md) | September 3, 2026 | Business-time windows, data-readiness conditions, event coalescing, resumable backfill, execution replay, resource-aware scheduling, and SLA budgets |
| [v1.1.2](./v1.1.2.md) | September 1, 2026 | Modular project structure, batch partitioning foundations, dependency condition gates, and production deployment version consistency |
| [v1.1.1](./v1.1.1.md) | August 30, 2026 | Scheduling semantics and business-calendar foundations, idempotent triggers and batch-result wiring, multi-select calendar UI, and JDBC calendar/import-batch migrations |
| [v1.0.8](./v1.0.8.md) | August 25, 2026 | Release consistency and verification: aligned Docker/Compose versions, CI compatibility checks, trace version identity, and bounded carriers |
| [v1.0.6](./v1.0.6.md) | August 9, 2026 | Runtime stability and resource boundaries: timing-index recovery, local worker backpressure, atomic `FORBID`, batched lease renewal, revision throttling, and bounded HTTP executors |
| [v1.0.5](./v1.0.5.md) | Not released separately | Non-Spring Java integration candidate; the work was formally delivered in v1.0.6 |
| [v1.0.4](./v1.0.4.md) | August 4, 2026 | Scheduler reliability verification: same-due-time PostgreSQL stress tests, concurrent Scheduler/Outbox contention checks, resource observations, and a repeatable stress-test entry point |
| [v1.0.3](./v1.0.3.md) | August 2, 2026 | Runtime ownership and input boundaries: transactional Execution/Outbox entry points, typed critical Admin writes, bounded worker shutdown, typed Netty frames, and a versioned snapshot envelope |
| [v1.0.2](./v1.0.2.md) | July 31, 2026 | Architecture and recovery boundaries: declarative Admin RBAC, Netty wire models and backpressure, plugin API levels, JDBC fencing, real-database failure verification, and controlled shard expansion |
| [v1.0.1](./v1.0.1.md) | July 29, 2026 | Production hardening: secure defaults, database migrations, bounded executor resources, dispatch timeouts, Starter health reporting, and reproducible builds |

For new deployments or the database initialization script, see [Deployment](../guide/deployment.md).
