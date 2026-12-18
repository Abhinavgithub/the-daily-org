---
title: Ten Flow features from Spring '26 to Winter '27 worth adopting
original_title: The Most Impactful Salesforce Flow Features of the Past 12 Months
url: https://www.salesforceben.com/the-most-impactful-salesforce-flow-features-of-the-past-12-months/
source: Salesforce Ben
source_type: community
date: 2026-12-18
section: flow-and-admin
personas:
  - admin
  - developer
tags:
  - flow-builder
  - screen-flow
  - flow-orchestration
  - flow-test-mode
  - release-features
authors:
  - Ross Collie
why_read: You will learn which recent Flow Builder features cover common needs, such as editable data tables, multi-record launches, batch sizes and date operators, along with the caveats the author flags before deploying them.
interest_score: 6
depth_score: 6
novelty_score: 4
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: none
image: https://www.salesforceben.com/wp-content/uploads/2026/12/topflow26_1.webp
held_from: 2026-12-15
---

Ross Collie reviews ten Flow features released across Spring '26, Summer '26 and Winter '27, which he says retired many long-standing workarounds. The list opens with Flow Test Mode, a beta in Winter '27 that gives admins a dedicated testing experience enabled through Process Automation Settings, useful for complex automations where a small change can have unintended effects elsewhere.

Next come the user-facing and process features. Editable data tables in Spring '26 let users change records inline within a Screen Flow, and multi-record Screen Flows in Winter '27 let users select several records from a List View or Related List and pass them all into one Screen Flow. Uncapped Flow Orchestration in Spring '26 removes usage caps for applicable editions, and the Message screen component in Spring '26 provides consistent, semantically typed banners, though it only appears on the screen where it is placed.

The remaining features concern automation design and maintenance. Summer '26 allows a custom batch size from 1 to 200 on scheduled flow Start elements, reducing the risk of governor limits, and adds visual version comparison on the canvas. Winter '27 adds Split by Field Value and Split by Date elements as simpler alternatives to some Decisions, while Summer '26 adds twenty date operators to Decision elements, such as Is Today and Last N Days. Spring '26 also introduced Screen Flow styling overrides for branding without code.
