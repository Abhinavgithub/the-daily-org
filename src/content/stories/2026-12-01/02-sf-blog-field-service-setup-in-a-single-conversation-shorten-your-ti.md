---
title: Headless360 uses MCP to set up Field Service through conversation
original_title: "Field Service Setup In a Single Conversation: Shorten Your Time to Innovation with Headless360"
url: https://www.salesforce.com/blog/field-service-headless-setup/
source: Salesforce Blog
source_type: official
date: 2026-12-01
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - field-service
  - headless-360
  - model-context-protocol
  - agentforce
  - skills-toolkit
authors:
  - Curtis Chen
why_read: You will learn what the beta Field Service Headless Toolkit does, how its 13 skills are grouped, and how an agent turns a conversation into a foundation configuration that waits for your approval before creating anything.
interest_score: 6
depth_score: 5
novelty_score: 6
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How headless setup builds a Field Service foundation from a conversation
  steps:
    - Describe your business to the agent
    - Agent interviews you on the setup
    - Agent produces one configuration plan
    - You review the plan
    - Nothing is created until you approve
  icons:
    - person
    - robot
    - doc
    - search
    - lock
image: https://salesforce.vidyard.com/watch/NLqePjYZ6DscnWj8Gyy87K
---

Field service rollouts often stall on manual configuration, with technical teams spending months turning business needs into object hierarchies. Salesforce presents headless setup, powered by Model Context Protocol, as a way to configure Field Service through a conversation. An administrator describes the business, and an agent converts the answers into configuration, asking permission before its first change.

The article argues that Model Context Protocol suits agents better than legacy APIs, which it says lack contextual grounding, consume heavy token volume and need extensive boilerplate to manage data relationships. It lists four expected outcomes: faster deployments, faster retirement of implementation backlogs, faster adoption of feature updates and a shorter gap between design and field execution.

The Field Service Headless Toolkit, currently in beta, includes 13 pre-built skills across four areas: Foundations for core system logic, Work Management for execution rules, Dispatch for scheduling and assignment, and Mobile for the technician interface. The skills are exposed through an MCP server listed in Setup as Headless360 (H360) MCP Server: Foundations. For foundation setup, the agent builds one plan covering operating hours, territories, skills, work types and skill requirements, and nothing is created until the plan is approved. The same skills can be used from Slackbot, Agentforce Vibes or Claude Code.

The article also describes mobile features that setup can enable quickly, including pre-work briefs, voice-to-form entry and Data Capture forms generated from a paper inspection checklist and attached to work types. It closes with suggested first steps, such as auditing the backlog, testing the skills in a developer org and piloting mobile AI with technicians, and says more Field Service skills and AI tool integrations are planned.
