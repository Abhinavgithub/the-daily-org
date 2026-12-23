---
title: "Spring '27 changes for Service cloud: SLA alerts, Voice Calls and Knowledge"
original_title: Top Salesforce Spring ’27 Features for Service Cloud
url: https://www.salesforceben.com/top-salesforce-spring-27-features-for-service-cloud/
source: Salesforce Ben
source_type: community
date: 2026-12-23
section: releases
personas:
  - admin
  - architect
  - developer
tags:
  - spring-27
  - service-cloud
  - voice-calls
  - knowledge
  - sla-milestones
  - service-catalog
authors:
  - Ross Collie
why_read: You will learn which Spring '27 Service Cloud features are available now, how to switch them on, and which Voice Call permission and Service Catalog changes need planning before they land.
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
image: https://www.salesforceben.com/wp-content/uploads/2026/12/sc_spr27_1.webp
figure:
  kind: timeline
  caption: Key Service Cloud changes and when they take effect, from Spring '27 through Spring '28
  events:
    - when: Spring '27
      label: SLA alerts, Voice Surveys and Knowledge updates
    - when: Summer '27
      label: VoiceCall permissions required
    - when: Spring '28
      label: Service Catalog retires for Unified Catalog
---

The article walks through the Spring '27 features that matter most to service teams. A beta Service Assistant notification can now appear in the chat when a Case Milestone enters its warning or violation window, showing the deadline source and Quick Actions such as marking the Milestone complete. It is set up through SLA Policies and Milestones by choosing Service Assistant Notification (Beta) as the action type for Warning or Violation triggers.

Voice Surveys let customers answer on their keypad at the end of a call, with responses stored in Feedback Management. The author describes building them in Survey Builder and wiring a survey flow with Start Survey and Submit Survey actions, and notes a new SurveySettings skill for AI coding assistants that checks and enables the required configuration with the user's approval.

Knowledge Similarity now matches articles by meaning, which the author illustrates with a car battery article and a key fob battery article. The Lightning Article Editor gains a sticky toolbar, a Remove Formatting option and preserved table header scope. Article recommendations can move from Einstein Article Recommendations to the Agentforce version, a one-way change that should be tested in a sandbox first, and they can appear in the Enterprise Knowledge panel. Both need the Agentforce for Service add-on or Agentforce 1 Edition.

For Voice Calls, field history tracking is generally available for up to 20 fields on VoiceCall, and owner-based Sharing Rules can now be deployed with Metadata API. Summer '27 will add VoiceCall create, read, edit and delete permissions, so custom Profiles and Permission Sets without them will lose access until updated. Service Catalog retires in Spring '28 and is replaced by Unified Catalog.
