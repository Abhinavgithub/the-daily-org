---
title: Migrating from CPQ to Revenue Cloud without freezing quoting
original_title: "CPQ migration plan: how to switch without freezing a quarter of selling"
url: https://dev.to/vinu38/cpq-migration-plan-how-to-switch-without-freezing-a-quarter-of-selling-46hf
source: dev.to
source_type: community
date: 2026-12-24
section: releases
personas:
  - architect
  - admin
tags:
  - cpq
  - revenue-cloud
  - revenue-cloud-advanced
  - migration
  - parallel-run
  - salesforce-cpq
authors:
  - Vinay Vernekar
why_read: You will know how to plan a CPQ migration as a staged project, using replayed historical quotes, a parallel quoting cycle and cutover by product family. You will also know where Salesforce CPQ stands after the end-of-sale announcement and how Revenue Cloud editions compare.
interest_score: 7
depth_score: 7
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Phases of a CPQ migration, with indicative durations, from the article
  events:
    - when: 2-3 weeks
      label: Discovery and quote archaeology
    - when: 2-4 weeks
      label: Catalogue and pricing design
    - when: 4-8 weeks
      label: Build and integrations
    - when: 1-2 weeks
      label: Quote replay and fixes
    - when: 1 month
      label: Parallel run of one quoting cycle
    - when: 2-6 weeks
      label: Cutover by product family
---

The article argues that a CPQ migration should not be a single weekend cutover, because untested pricing and undocumented discount rules tend to freeze selling in the first week. Its recommended method is to replay a sample of historical quotes through the new pricing and compare every line, run one full quoting cycle with new quotes in the new system and open quotes finishing in the old one, then cut over one product family at a time, moving bundles last.

It sets out the current position as of December 2026. Salesforce describes CPQ as end of sale rather than end of life: existing customers can keep, add to and renew it, support continues, no end-of-life date has been announced, and Revenue Cloud Advanced is the successor. Salesforce puts a typical move at 3 to 6 months and calls the change a redesign, since the data model and pricing approach differ and price rules will not carry over unchanged.

The piece covers the preparation needed for a migration, including the catalogue, price books, hidden rules, approvals, open work, integrations and acceptance criteria, and gives separate guidance for teams moving from Excel or from Apttus (now Conga CPQ). It also lists the common failure causes, such as modelling every exception and leaving the ERP integration to the end, and gives an indicative phase timeline. The price list for the two Revenue Cloud editions is included.
