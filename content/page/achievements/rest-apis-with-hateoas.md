---
title: "REST APIs with HATEOAS-Driven UI Capabilities"
date: 2026-12-21
layout: page
draft: false
description: "Using Spring HATEOAS across multiple Java stacks to control UI navigation and available actions from backend permissions, resource state, and feature toggles."
summary: "Keeping frontends thin by using Spring HATEOAS links controlled by backend permissions, resource state, and feature toggles."
tags: ["java", "rest", "hateoas", "api-design"]
---

**Stack:** Primarily Java, relational databases, REST, Spring HATEOAS (applied across multiple stacks)

## The Problem

When a frontend hardcodes API URLs and independently checks user permissions, resource lifecycle states, or feature flags, rules inevitably drift between client and server. That duplicates logic, complicates the UI, and creates bugs whenever frontend visibility disagrees with backend enforcement.

## The Approach

- **Consistent REST semantics:** Implemented REST APIs using standard HTTP methods (`GET`, `PUT`, `POST`, `PATCH`, `DELETE`).
- **Hypermedia links with Spring HATEOAS:** Returned HATEOAS links alongside API resources so clients didn't need hardcoded endpoint URLs.
- **Backend-driven capabilities:** Controlled the presence and absence of links on the server using **user permissions**, **resource state**, and **feature toggles**, turning the link set into an authoritative description of what actions were currently valid.

## Outcomes

- **Thinner, simpler frontend:** The UI stayed simple by rendering navigation and actions directly from the returned links rather than re-implementing business rules.
- **Single source of truth:** Authorisation, workflow state, and feature-toggle logic lived in one place on the backend.
- **Fewer mismatch bugs:** Removing duplicated rules eliminated drift between what the UI showed and what the backend allowed.

For a deeper dive into the REST constraints and how HATEOAS fits in, see my page on [REST and HATEOAS]({{< relref "/page/software/rest-hateoas.md" >}}).
