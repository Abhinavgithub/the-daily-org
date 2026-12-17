---
title: Spring '27 preview orgs open, with early Flow changes and Salesforce to Salesforce retirement
original_title: "Salesforce Spring ’27 Treasure Hunt: Preview Orgs Are Live!"
url: https://www.salesforceben.com/salesforce-spring-27-treasure-hunt-preview-orgs-are-live/
source: Salesforce Ben
source_type: community
date: 2026-12-17
section: releases
personas:
  - admin
  - developer
  - architect
tags:
  - spring-27
  - preview-org
  - schedule-triggered-flow
  - screen-flow
  - salesforce-to-salesforce
  - release-notes
authors:
  - Tom M
why_read: You will learn that Spring '27 preview orgs are going live and which early changes to Flow, sandbox setup and Salesforce to Salesforce the author has found so far. You will also see that Salesforce to Salesforce is scheduled for full retirement in Spring '27.
interest_score: 6
depth_score: 4
novelty_score: 6
utility_score: 5
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key Spring '27 dates and the retirement the author flags
  events:
    - when: 17 Dec
      label: Preview org registrations go live
    - when: Spring '27
      label: Salesforce to Salesforce fully retired
  icons:
    - clock
    - warning
image: https://www.salesforceben.com/wp-content/uploads/2026/12/image-de268fb4.png
---

Salesforce Spring '27 preview orgs are now live, and sign-up for new preview org registrations opens on December 17th. The author notes that anyone who already has a preview org can access the new features sooner, so saving those credentials is worth doing. Preview features may still change before they reach production.

The early Flow changes include two new frequency options, Monthly and Yearly, for Schedule-Triggered Flow, which removes the need for formula resources that decide whether logic should run. Screen Flow opened from a Quick Action can now be sized, with the chosen size setting how much of the screen width the popup takes. Screen configuration also moves from a popup modal to the right-side panel in Flow Builder, so the screen and the canvas can be seen together.

Sandbox users with .invalid email suffixes can now be handled through a new checkbox on the Deliverability page in Setup, which skips email verification for those addresses. Salesforce to Salesforce, the feature that lets two orgs share data, is scheduled for full retirement in Spring '27, and the author advises migrating to another solution quickly.

The author describes the release as small in new features but heavy on security and release updates, with a focus on platform stability and performance. Two articles on the release updates are recommended. The post closes with a list of wished-for improvements, including a hierarchical view for the Enhanced Role List View, an editable Kanban component and a modernized Schema Builder.
