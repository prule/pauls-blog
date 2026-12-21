---
title: "Stable Surrogate ID Caching for Data Imports"
date: 2026-12-21
layout: page
draft: false
description: "Keeping dimension IDs consistent across data imports by caching composite natural business keys to compact long surrogate IDs in PostgreSQL."
summary: "Mapping composite natural business keys to stable long IDs in PostgreSQL so saved debugging queries stayed valid without string-key dataset bloat."
tags: ["java", "clickhouse", "postgresql", "data-engineering", "performance"]
---

**Stack:** Java, ClickHouse, PostgreSQL

## The Problem

Every time we imported new data, the generated dimension IDs changed:

- **Invalidated queries:** Any previously saved queries broke after an import. Developers couldn't maintain a reusable catalogue of debugging and investigation queries and had to regenerate them with the new IDs after every load.
- **The string-key trade-off:** Each dimension had a natural business key that stayed consistent across data loads, formed by concatenating multiple identifying parts into a single string. Using those strings directly solved stability, but produced significantly larger datasets that hurt processing times.

## The Approach

To get consistency without sacrificing performance, I decoupled identity from representation:

- **Natural business keys:** Constructed deterministic, single-string business keys per dimension by concatenating multiple identifying parts so entities matched consistently across data loads.
- **PostgreSQL-backed ID cache:** Built a cache in PostgreSQL mapping each string business key to a stable surrogate `long` ID, translating keys into compact numeric IDs for downstream processing.

## Outcomes

- **Consistent IDs across loads:** Developers could keep and reuse a catalogue of debugging and investigation queries across imports instead of rewriting them after every run.
- **Preserved processing performance:** Continuing to process compact `long` IDs avoided the dataset bloat and slower processing caused by carrying concatenated string keys through the pipeline.
