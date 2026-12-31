---
title: "Agentforce is on by default: What admins can still control"
original_title: "Agentforce is on by default: what admins can still control and how to get your org ready"
url: https://dev.to/vinu38/agentforce-is-on-by-default-what-admins-can-still-control-and-how-to-get-your-org-ready-317d
source: dev.to
source_type: community
date: 2026-12-31
section: agentforce-and-ai
personas:
  - admin
  - architect
tags:
  - agentforce
  - einstein-generative-ai
  - manage-ai-agents
  - agent-activation
  - named-credentials
  - read-only-access
authors:
  - Vinay Vernekar
why_read: You will learn which controls remain after Agentforce was enabled in eligible orgs, namely the Einstein setting, the Manage AI Agents permission and agent activation. You will also get a six-point readiness check and guidance on giving an ERP-connected agent read-only access.
interest_score: 8
depth_score: 8
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The six points to work through before anyone builds an agent
  steps:
    - Edition, licences and consumption model
    - Clean, deduplicated data
    - Grounding sources
    - Permissions, sharing and the agent user
    - Trust Layer and testing
    - One narrow first use case
figure_image: /figures/2026-12-31/01-dev-to-agentforce-is-on-by-default-what-admins-can-still-control-an.png
---

Salesforce has enabled the Agentforce platform in every existing eligible org and removed the Agentforce setting from Setup, as of the week of 16 November 2026. The article explains that the Einstein setting on the Einstein Setup page is now the master switch: turning it off also turns off Agentforce and other Einstein generative AI features. Enablement carries no cost or billing change, but active agents consume Flex Credits or Conversations once they run.

Admins keep three levers. The Manage AI Agents permission controls which non-admin users can build agents, and every admin already has Agentforce Studio and Agentforce Builder, so the author recommends auditing Permission Set assignments and shortening long lists of System Administrators. Agent activation in Agentforce Builder decides which agents reach users, and the article suggests treating activation like a production deployment with a named approver.

The piece lists which orgs were enabled: Lightning Experience orgs on Enterprise, Performance, Unlimited and Developer Editions with Salesforce Foundations, and Agentforce 1 Editions. Government Cloud is excluded and admins there still turn the setting on manually. Customers on newer Core, Advanced or Max editions should confirm their status with their account team.

The readiness check covers six points: edition and consumption model, clean deduplicated data, grounding sources in Knowledge or Data 360, least-privilege agent users with sharing checks, Einstein Trust Layer review and sandbox testing, and one narrow first use case. For agents connected to an ERP, the article advises a dedicated read-only integration account, credentials held in Named Credentials and External Credentials, narrow read actions, and a test confirming that write attempts fail.
