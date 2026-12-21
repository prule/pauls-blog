---
title: "Engineering Case Studies"
date: 2026-12-21
layout: "page"
description: "Real-world engineering problems and solutions across JVM backends, data pipelines, fine-grained authorisation, API design, and React tooling."
---

A collection of short write-ups covering problems I have solved across JVM backend systems (Java and Kotlin), relational and analytical databases (PostgreSQL and ClickHouse), fine-grained authorisation (SpiceDB and Row Level Security), and React/TypeScript tooling.

A common thread runs through all of them: **making complex systems easier to understand, safer to operate, and better able to scale**—whether through clearer domain modelling, incremental architecture improvements, parallel execution, zero-downtime data workflows, or keeping business rules in a single source of truth.

## At a Glance

| Case Study | Stack | Focus |
| --- | --- | --- |
| [Configurable Star-Schema Data Processing]({{< relref "configurable-data-processing.md" >}}) | Java, ClickHouse, PostgreSQL, `dexecutor-core` | Domain modelling & configuration over bespoke code |
| [Automatic Dependency Ordering]({{< relref "automatic-dependency-ordering.md" >}}) | Java, ClickHouse, PostgreSQL, `dexecutor-core` | Parallel DAG execution replacing manual buckets |
| [Zero-Downtime Data Loading (A/B Schemas)]({{< relref "offline-data-loading.md" >}}) | Java, ClickHouse, PostgreSQL | Blue/green database schemas for safe imports |
| [Stable Surrogate ID Caching]({{< relref "data-import-optimization.md" >}}) | Java, ClickHouse, PostgreSQL | Stable IDs across imports without string-key bloat |
| [Real-Time Pipeline Status Dashboard]({{< relref "data-pipeline-dashboard.md" >}}) | React, TypeScript, Material UI, REST | Live pipeline observability via long polling |
| [Incremental Architecture Uplift]({{< relref "architecture-uplift.md" >}}) | Kotlin, Ktor, Exposed | Moving a large team toward hexagonal/clean architecture |
| [SpiceDB ReBAC with Incremental RLS]({{< relref "spicedb-rebac-with-rls.md" >}}) | Kotlin, Ktor, Exposed, SpiceDB, RLS | Scalable row-level authorisation with ZedTokens |
| [REST APIs with HATEOAS]({{< relref "rest-apis-with-hateoas.md" >}}) | Primarily Java, REST, Spring HATEOAS | Backend-driven UI capabilities via hypermedia links |
