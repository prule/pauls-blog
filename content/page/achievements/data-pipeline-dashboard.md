---
title: "Real-Time Data Pipeline Status Dashboard"
date: 2026-12-21
layout: page
draft: false
description: "Building a React, TypeScript, and Material UI dashboard with REST long polling to replace a manually refreshed static pipeline status page."
summary: "A React, TypeScript, and Material UI dashboard using REST long polling to give developers live visibility into pipeline jobs, errors, and dependencies."
tags: ["react", "typescript", "data-engineering", "observability"]
---

**Stack:** React, TypeScript, Material UI, REST (long polling), Java, ClickHouse, PostgreSQL

## The Problem

Developers previously checked on data processing runs using a simple static status page that had to be reloaded manually to see progress. With long-running, parallelised jobs, that made monitoring runs and spotting failures clunky and slow.

## The Approach

- **Dedicated monitoring UI:** I built a frontend dashboard in React, TypeScript, and Material UI backed by the pipeline's REST API.
- **Real-time refresh with long polling:** Used REST long polling so status updates appeared automatically without manual reloads.
- **Rich pipeline context in one view:** Surfaced job states, progress, durations, errors, run history, and the job dependency graph together.

## Outcomes

- **Live visibility for developers:** Replaced manual page refreshes with continuously updating pipeline status.
- **Easier debugging and tracking:** Showing job states, errors, durations, run history, and the [dependency graph]({{< relref "automatic-dependency-ordering.md" >}}) side by side made it much clearer what was running, what failed, and how jobs related to each other.
