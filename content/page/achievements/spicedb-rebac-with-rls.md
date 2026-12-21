---
title: "SpiceDB ReBAC Backed by Incremental Row Level Security"
date: 2026-12-21
layout: page
draft: false
description: "Combining SpiceDB relationship-based access control with an incrementally updated, ZedToken-consistent Row Level Security cache for scalable search and pagination."
summary: "Keeping SpiceDB as the source of truth for ReBAC while deriving a ZedToken-consistent, incrementally updated RLS cache for fast pagination over large datasets."
tags: ["kotlin", "ktor", "spicedb", "rls", "security", "architecture"]
---

**Stack:** Kotlin, Ktor, Exposed, SpiceDB, Row Level Security (RLS)

## The Problem

We used **SpiceDB** as our source of truth for relationship-based access control (ReBAC) to calculate what data each user was allowed to see. While SpiceDB handled visibility rules accurately, querying it directly to search and paginate over large numbers of rows did not scale well.

To filter and page through large datasets efficiently, we needed **Row Level Security (RLS)** at the database layer—derived from SpiceDB without letting permissions drift out of sync.

## The Approach

- **SpiceDB as source of truth, RLS as read projection:** Kept authoritative relationship-based permissions in SpiceDB and maintained a database-layer RLS cache derived from it so large queries and pagination stayed fast.
- **Strict write ordering with ZedTokens:** Always updated SpiceDB first, then used **ZedTokens** when reading back from SpiceDB to ensure the cache refreshed from the exact, consistent permission state rather than stale data.
- **Incremental cache updates:** Instead of replacing the entire cache whenever permissions changed, we calculated which parts of the cache were affected and updated only the smallest necessary subset of data.

## Outcomes

- **Simpler, safer data-level permissions:** One authoritative ReBAC model in SpiceDB backed enforcement directly at the database layer.
- **Cleaner application code:** Visibility filtering lived in RLS rather than being tangled through search and pagination logic.
- **Better performance:** Large-dataset search and pagination ran efficiently at the database layer while keeping permission refreshes minimal and consistent.
