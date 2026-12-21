---
title: "Configurable Star-Schema Data Processing"
date: 2026-12-21
layout: page
draft: false
description: "Turning opaque, bespoke data processing code into a reusable, JSON-configured star-schema engine so a data product could scale to new customers."
summary: "Re-architecting bespoke data processing code into a generic, DB-configured star-schema engine built on facts, dimensions, and hierarchies."
tags: ["java", "clickhouse", "postgresql", "data-engineering", "architecture"]
---

**Stack:** Java, ClickHouse, PostgreSQL, [dexecutor-core](https://github.com/dexecutor/dexecutor-core)

## The Problem

To scale the product and bring more customers on board, the data processing code needed to stop being a one-off implementation:

- The existing codebase was entirely bespoke and could not be reused across clients.
- Worse, the code did not express any clear domain—reading it gave very few clues about what it was actually doing—which made it extremely difficult to understand and maintain.

## The Approach

- **Recognising the domain:** Once I analysed the bespoke processing code, it became clear it was fundamentally implementing a **star schema**—facts, dimensions, and hierarchies.
- **Building generic domain-aligned code:** I created reusable processing code explicitly modelled around facts, dimensions, and hierarchies. Using a well-known analytical concept gave anyone working in the codebase a familiar, shared vocabulary.
- **Driving setup with JSON configuration:** New clients could be configured using JSON stored in PostgreSQL—defining hierarchies (the number and names of levels), dimensions, and facts—running over statically created tables.
- **Reusing automatic dependency ordering:** The configurable steps plugged directly into the [automatic dependency graph]({{< relref "automatic-dependency-ordering.md" >}}) (`dexecutor-core`) so jobs ran in the right order and in parallel.

## Outcomes

- **High reuse through configuration:** New customer setups became data instead of bespoke code, supporting product scaling as more customers onboarded.
- **Much easier maintenance:** Because the codebase resembled the underlying star-schema domain, engineers familiar with dimensional modelling could understand and work with it far more easily.

For broader thoughts on knowing when and how to generalise like this, see my page on [Configurable Systems]({{< relref "/page/software/configurable-systems.md" >}}).
