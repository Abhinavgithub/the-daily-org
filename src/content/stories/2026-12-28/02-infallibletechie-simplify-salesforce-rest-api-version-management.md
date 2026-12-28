---
title: Use the latest alias to keep Salesforce REST API calls on the newest version
original_title: Simplify Salesforce REST API Version Management
url: https://www.infallibletechie.com/2026/12/simplify-salesforce-rest-api-version-management.html
source: InfallibleTechie
source_type: community
date: 2026-12-28
section: releases
personas:
  - developer
  - admin
  - architect
tags:
  - rest-api
  - api-versioning
  - latest-alias
  - winter-27
  - api-retirement
authors:
  - Magulan Duraipandian
why_read: You will learn how the /services/data/latest alias routes requests, which editions support it, how to confirm the version it resolves to, and which older API versions are being retired.
interest_score: 7
depth_score: 5
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Retirement path for Platform API versions 31.0 through 40.0
  events:
    - when: Summer '27
      label: Versions 31.0 to 40.0 deprecated
    - when: Summer '28
      label: Calls to those versions fail
figure_image: /figures/2026-12-28/02-infallibletechie-simplify-salesforce-rest-api-version-management.png
---

Salesforce introduced a latest alias in the Winter '27 release that lets a REST API URI use /services/data/latest in place of a hardcoded version such as vXX.0. Requests sent to it are routed to the most recent REST API version that the org supports, so teams no longer need to bump version numbers in integrations, saved requests and scripts at every release.

The alias resolves per org, so the version it points to is whatever the List Available REST API Versions resource reports as newest for that org. Only the version segment of the URI changes; the resource path stays the same. The feature applies in Lightning Experience and Salesforce Classic across API Enabled Group, Professional, Enterprise, Performance, Unlimited, Developer and Database.com editions.

The article also notes that Platform API versions 31.0 through 40.0, including REST API, are being deprecated and retired. After deprecation in Summer '27 they stop receiving security updates and bug fixes, and after retirement in Summer '28 calls to them fail, so integrations must use version 41.0 or later. Hardcoded paths in that range should be audited.

The author recommends testing in a sandbox on the new release first, because an integration's responses may change when the org upgrades. Integrations that need a fixed contract, such as tightly coupled middleware or managed packages, may be better served by a pinned version, so the choice should be made per integration.
