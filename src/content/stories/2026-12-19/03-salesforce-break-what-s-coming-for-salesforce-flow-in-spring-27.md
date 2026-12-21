---
title: Spring '27 brings monthly scheduled flows, fault email control and sharing changes
original_title: What’s Coming for Salesforce Flow in Spring ‘27
url: https://salesforcebreak.com/2026/12/18/winter-27-flows/
source: Salesforce Break
source_type: community
date: 2026-12-19
section: releases
personas:
  - admin
  - developer
tags:
  - spring-27
  - record-triggered-flow
  - scheduled-flow
  - screen-flow
  - flow-fault-email
  - release-updates
authors:
  - Andy Engin Utkan
why_read: You will learn which Flow features are expected in Spring '27, including monthly and yearly schedules and per-version fault email settings. You will also know which release updates could break existing flows and should be tested in a sandbox first.
interest_score: 8
depth_score: 7
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key Spring '27 dates for Flow Builders, from preview to production upgrades
  events:
    - when: 8 Jan 2027
      label: Sandbox preview
    - when: 16 Jan 2027
      label: Production upgrade
    - when: 6 Feb 2027
      label: Production upgrade
    - when: 20 Feb 2027
      label: Production upgrade
  icons:
    - code
    - rocket
    - rocket
    - rocket
image: https://salesforcebreak.com/wp-content/uploads/2026/12/Gemini_Generated_Image_f74bea8b75f5ee52-1024x576.jpeg
also:
  - title: What’s Coming for Salesforce Flow in Spring ‘27
    url: https://salesforcebreak.com/2026/12/18/spring-27-flows/
    source: Salesforce Break
---

Salesforce has not yet published the official Spring '27 release notes, but preview orgs, product manager posts and the RoadmapExchange give a fair picture of what Flow Builders can expect. The author expects monthly and yearly scheduled flows, with an interval option, a specific day of the month and a last-day-of-month option. Weekly schedules gain more recurrence options, and schedule-triggered flows get a manual batch size setting so large jobs can run in smaller pieces.

Several changes affect how builders work in the canvas. The Screen element editor moves from a pop-up to a side panel, and a Screen Flow window size control is coming to the Quick Action configuration. The Collection Filter Criteria resource gets a redesigned configuration window with separate sort and filter conditions, though the author criticises its single-record output when no sort is set and recommends always adding a sort.

Fault emails will gain a per-version setting with three options: only when the fault is not handled (the new default), always, or never. Fault emails will also state whether the fault was handled. Behind the scenes, error messages are clearer, new codes such as APEX_FAILED point to the failing Apex class, and save-time validations catch overlong values and missing required fields before runtime.

Two release updates deserve sandbox testing before production. Asynchronous sharing recalculation may leave share records missing right after an owner change, and personal information is hidden from guest users, which can blank fields in public or Experience Cloud Screen Flows. Flow Tags and the Time screen component arrived in Winter '27, and several longer-term ideas are in development, including Flow test coverage and mass deletion of inactive flow versions.

Sandbox preview is January 8, 2027, and production upgrades fall on January 16, February 6 and February 20, 2027, depending on the org's instance.
