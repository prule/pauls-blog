---
title: "Incremental Architecture Uplift: 3-Layer to Hexagonal"
date: 2026-12-21
layout: page
draft: false
description: "How a team of more than 15 engineers incrementally moved a Kotlin, Ktor, and Exposed codebase from a 3-layer architecture toward hexagonal/clean architecture without a big-bang rewrite."
summary: "Guiding a >15-engineer team incrementally from a 3-layer architecture to hexagonal/clean architecture using single use-case classes and explicit request/response models."
tags: ["architecture", "kotlin", "ktor", "clean-architecture"]
---

**Stack:** Kotlin, Ktor, Exposed  
**Team:** > 15 engineers

## The Problem

A standard 3-layer architecture served us well early on, but as the codebase grew in functionality and complexity it started to hurt day-to-day development:

- Service classes grew large and accumulated unrelated logic, increasing cognitive load and making the code hard to follow.
- Testing became complicated because individual operations were tangled inside broad service classes.
- Frequent edits to the same large service files led to merge conflicts across a team of more than 15 developers.

## The Approach

Rather than pausing delivery for a risky big-bang rewrite, I guided an incremental move toward a hexagonal/clean architecture:

- **Leading with small, working examples:** I implemented small, representative slices using the new pattern, demonstrated the practical effect, and walked the team through the design. The team was open to the change and adopted it without resistance.
- **Migrating opportunistically:** We wrote new code in the new style and refactored existing service methods incrementally whenever we touched them.
- **Extracting single use-case classes:** Individual methods in the large service classes became focused, single-purpose use-case classes with clear boundaries.
- **Introducing explicit request/response models:** Each use case took a dedicated request object—providing a clear place to validate inputs and document expected behaviour—and returned a structured response object with the same clarity for outputs.

## Outcomes

- **Smaller, focused classes:** Breaking up monolithic services reduced cognitive load and made individual behaviours much easier to understand.
- **Simpler testing and clearer contracts:** Isolated use-case classes with explicit request and response models made validation, inputs, and outputs self-documenting and easier to test.
- **Less team friction:** Spreading logic across focused use-case classes instead of shared mega-services reduced merge conflicts across a large team.

For more background on the principles behind this structure, see my notes on [Clean Architecture]({{< relref "/page/software/clean-architecture.md" >}}).
