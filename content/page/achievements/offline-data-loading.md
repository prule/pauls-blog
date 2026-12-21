---
title: "Zero-Downtime Data Loading with A/B Schemas"
date: 2026-12-21
layout: page
draft: false
description: "Implementing dual A/B schemas in both ClickHouse and PostgreSQL to eliminate multi-hour import downtime and protect live systems from failed loads."
summary: "Using dual A/B schemas across ClickHouse and PostgreSQL so data loads into the inactive schema while live queries keep running uninterrupted."
tags: ["java", "clickhouse", "postgresql", "data-engineering", "reliability"]
---

**Stack:** Java, ClickHouse, PostgreSQL

## The Problem

Data imports previously overwrote existing data in place and took several hours to complete:

- **Extended downtime:** The system couldn't be used until an import finished successfully.
- **Fragile failure mode:** If an import failed mid-way, the system stayed unusable until the problem was fixed.
- **Out-of-hours operations:** Because of the downtime and risk, imports had to be run outside business hours.

## The Approach

I implemented an **A/B schema** (blue/green database schema) pattern across **both ClickHouse and PostgreSQL**:

- **Isolated loading:** Incoming data loaded into the inactive schema while live queries continued hitting the active schema uninterrupted.
- **Database-backed active pointer:** A database configuration table recorded which schema was currently active.
- **Safe cutover:** The active schema only switched after an import succeeded completely. If anything failed during loading, the active schema stayed untouched.
- **Cache invalidation on switch:** Application caches were cleared when promoting the new schema so subsequent reads consistently reflected the new dataset.

## Outcomes

- **No more import downtime:** Users could keep querying the system throughout multi-hour data loads.
- **Business-hour and more frequent imports:** Imports no longer had to wait for out-of-hours maintenance windows.
- **Failure resilience and simple rollback:** Failed imports left the live system intact, and keeping the previous schema around gave us a straightforward rollback path.
