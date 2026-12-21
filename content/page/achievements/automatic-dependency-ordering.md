---
title: "Automatic Dependency Ordering for Data Processing Jobs"
date: 2026-12-21
layout: page
draft: false
description: "Replacing manually ordered sequential processing buckets with an automatically derived dependency graph executed in parallel using dexecutor-core."
summary: "Replacing ~10 manually ordered processing buckets with an automatically derived DAG executed in parallel with dexecutor-core across gigabyte-scale data."
tags: ["java", "clickhouse", "postgresql", "data-engineering"]
---

**Stack:** Java, ClickHouse, PostgreSQL, [dexecutor-core](https://github.com/dexecutor/dexecutor-core)  
**Scale:** ~10 sequential buckets, gigabytes of data

## The Problem

Our data processing jobs originally ran in roughly 10 sequential "buckets," where every job in a bucket had to finish before the next bucket could start. That created two problems:

- **Poor parallelisation:** Independent jobs sat idle waiting for unrelated slow jobs simply because they shared a bucket barrier.
- **Tricky manual maintenance:** Keeping bucket ordering correct and deciding which bucket a job belonged in was error-prone as the pipeline evolved.

## The Approach

Instead of manually grouping jobs into execution stages, we let the jobs describe their real data dependencies:

- **Explicit inputs and outputs:** Each processing job declared its own inputs and outputs.
- **Automatic dependency graph:** Those declarations were used to derive the actual execution graph (DAG), removing the need for manually curated buckets.
- **Parallel execution with `dexecutor-core`:** Rather than hand-rolling a scheduler, I integrated [dexecutor-core](https://github.com/dexecutor/dexecutor-core) to execute jobs in dependency order while running independent jobs in parallel.

## Outcomes

- **Better concurrency and faster processing:** Removing artificial bucket barriers let jobs start as soon as their real dependencies completed across gigabyte-scale workloads.
- **Simpler maintenance:** Developers no longer had to reason about manual bucket placement when adding or changing jobs—declaring inputs and outputs kept execution order accurate automatically.

This dependency graph later became the execution backbone for the [Configurable Star-Schema Data Processing Engine]({{< relref "configurable-data-processing.md" >}}).
