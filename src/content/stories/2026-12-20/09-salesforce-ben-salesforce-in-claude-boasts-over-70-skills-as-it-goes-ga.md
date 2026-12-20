---
title: Salesforce in Claude reaches general availability with 76 skills and agent identity
original_title: Salesforce in Claude Boasts Over 70 Skills as It Goes GA
url: https://www.salesforceben.com/salesforce-in-claude-boasts-over-70-skills-as-it-goes-ga/
source: Salesforce Ben
source_type: community
date: 2026-12-20
section: agentforce-and-ai
personas:
  - admin
  - architect
tags:
  - salesforce-in-claude
  - agent-identity
  - anthropic-claude
  - flex-credits
  - data-360
  - aiforce
authors:
  - Ross Collie
why_read: You will learn what Salesforce in Claude now covers after going generally available, what admins must set up before use, and how agent identity and licensing affect governance and cost.
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Setup sequence for Salesforce in Claude, as the article describes it
  steps:
    - Enable the Salesforce in Claude connector
    - Install the plugin from the Anthropic directory
    - Follow the Set up help article
held_from: 2026-12-18
---

Salesforce has announced general availability of Salesforce in Claude, expanding the tool beyond the 37 sales skills it launched with in open beta to include skills for marketing, commerce and revenue teams. Users can now plan and run marketing campaigns, work through deals from quote to renewal, and work with B2B buyers. The Anthropic plugin directory listing for version 1.0.4 shows 76 skills available in the Salesforce plugin.

The article covers governance first. Any agent that connects to Salesforce now needs its own agentic identity, giving admins an owner, scoped access and tracing to see which agent did what. Skills run within existing Salesforce permissions, and Salesforce recommends the principle of least privilege, granting agents only the few permissions they need.

On licensing, the article says personal agents work within the included capacity of a Salesforce edition, with upgrade options where needed. Users need a Team or Enterprise Claude plan, unlike the beta, which allowed any paid Claude plan. Claude licenses must be bought directly from Anthropic, with no AWS Bedrock or Google Cloud Vertex AI support yet. The article notes this raises the barrier for smaller businesses.

Setup needs Flex Credits, Data 360 enabled in the org, and the Headless Toolkit Manage Permission Set assigned to the admin who registers Claude. The three steps are enabling the Salesforce in Claude connector (recommended in Salesforce Go), installing the plugin from the Anthropic Plugin Directory, and following the set-up help article. The author also covers Claude Tag in Slack and how Salesforce positions Agentforce and Claude as layers that work together under the AIforce umbrella.
