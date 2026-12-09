---
title: Connected Apps reach end of Support in Summer '27 and need migrating to External Client Apps
original_title: "Salesforce Connected Apps Are Being Replaced: What You Need to Do Now"
url: https://www.salesforceben.com/salesforce-connected-apps-are-being-replaced-what-you-need-to-do-now/
source: Salesforce Ben
source_type: community
date: 2026-12-09
section: releases
personas:
  - admin
  - architect
  - developer
tags:
  - connected-apps
  - external-client-apps
  - oauth
  - release-update
  - security-hardening
authors:
  - Tom M
why_read: You will learn that Connected Apps lose support in Summer '27, how to triage local, managed, OAuth-linked and default Salesforce apps, and what to audit and migrate before the enforcement date.
interest_score: 8
depth_score: 6
novelty_score: 7
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Connected Apps lose support in Summer '27, so the migration has to be planned before then
  events:
    - when: Spring '26
      label: New Connected Apps can no longer be created
    - when: Summer '27
      label: Connected Apps reach end of support
image: https://www.salesforceben.com/wp-content/uploads/2026/12/Blog-Graphic-How-to-Prepare_-Connected-Apps-End-of-Support-1-1.webp
---

Salesforce has announced that Connected Apps will reach end of support in Summer '27 through the upcoming Migrate All Connected Apps to External Client Apps release update. Connected Apps are the way an external system connects to Salesforce, and they have been exploited by attackers, are available to everyone by default, and cannot be created since Spring '26. Once support ends they keep working, but Salesforce Support will not take cases about them, so the practical advice is to plan the move now.

The article recommends starting with an audit. Remove access to apps nobody needs and block those no longer in use, so that the migration covers only what is actually required. Local custom Connected Apps, such as those used for a data warehouse connection, can often be switched using the migration tool, though some features may need disabling; where migration is not supported, a new External Client App must be built and the integration moved over by hand.

Managed Package Connected Apps should be raised with the package provider, who controls their migration. OAuth-linked apps such as Trailhead, Salesforce CLI and Gearset appear under Connected Apps OAuth Usage, and each vendor is responsible for moving its own connections. Salesforce's default apps have no announced migration path yet, so the article suggests restricting access to active ones like Salesforce Mobile and manually moving Dataloader and Salesforce CLI to External Client Apps for a tighter posture.

The closing advice is not to rely on Salesforce delaying, changing or cancelling the release update, and to plan against the current enforcement date.
