---
title: Spring '27 adds Monthly and Yearly schedules and a new Screen element UI in Flow
original_title: New Flow Features of Spring '27 Release
url: https://salesforcetime.com/2026/12/10/new-flow-features-of-spring-27-release/
source: Salesforce Time
source_type: community
date: 2026-12-13
section: flow-and-admin
personas:
  - admin
  - developer
tags:
  - screen-flow
  - schedule-triggered-flow
  - flow-builder
  - spring-27
  - release-notes
authors:
  - Yumi Ibrahimzade
why_read: You will learn that Schedule-Triggered Flows gain Monthly and Yearly frequencies in Spring '27, replacing older workarounds, and how the Screen element configuration panel now opens. This tells you what to adjust in existing flows.
interest_score: 6
depth_score: 4
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
image: https://salesforcetime.com/wp-content/uploads/2026/12/New-Flow-Features-of-Spring-27-Release.png
held_from: 2026-12-10
figure:
  kind: compare
  caption: Schedule-Triggered Flows gained Monthly and Yearly options, replacing the workarounds needed before
  left:
    heading: Before Spring '27
    points:
      - Once, Daily and Weekly only
      - Workarounds needed for monthly runs
      - Workarounds needed for yearly runs
  right:
    heading: Spring '27
    points:
      - Monthly and Yearly frequencies added
      - Set interval, e.g. every 2 or 3 months
      - Run on a day or the last day of month
---

This article gives a brief overview of two Flow enhancements in the Salesforce Spring '27 release. The first is a new user interface for configuring Screen elements. Instead of opening in a pop-up window, the configuration now opens on the right side of the screen, so existing elements on the canvas stay visible while you work. The components and fields panel and the component configuration panel can also be shown or hidden.

The second change concerns Schedule-Triggered Flows. Before Spring '27, the frequency options were Once, Daily and Weekly, and builders needed workarounds to run a flow monthly or yearly. Spring '27 adds Monthly and Yearly frequencies directly.

With the Monthly frequency, you can set the interval, for example every two or three months, and choose a specific day of the month or the last day of the month. The article is a short feature summary and does not cover the Yearly options in detail or any limits or migration notes.
