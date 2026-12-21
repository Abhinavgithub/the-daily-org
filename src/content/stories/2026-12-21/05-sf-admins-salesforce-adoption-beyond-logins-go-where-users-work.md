---
title: Measure Salesforce adoption by where users work, not by logins
original_title: "Salesforce Adoption Beyond Logins: Go Where Users Work"
url: https://admin.salesforce.com/blog/2026/salesforce-adoption-beyond-logins-go-where-users-work
source: Salesforce Admins Blog
source_type: official
date: 2026-12-21
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - user-adoption
  - ai-assistants
  - mcp
  - auto-launched-flow
  - headless-experience-layer
  - agentforce
authors:
  - Kate Lessard
why_read: You will learn how to diagnose why users avoid Lightning, how to expose Salesforce through AI assistants such as Claude using standard skills and MCP-exposed flows, and which outcome metrics to track instead of login counts.
interest_score: 6
depth_score: 5
novelty_score: 4
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Login-based adoption measures access, while outcome-based adoption measures work done
  left:
    heading: Login-based view
    points:
      - Counts logins per user
      - Pushes adoption campaigns
      - Misses work done in AI tools
  right:
    heading: Outcome-based view
    points:
      - Tracks stage progression velocity
      - Tracks populated Next Steps
      - Tracks manual data-entry time saved
held_from: 2026-12-18
---

The author argues that falling login numbers often mean users have moved their work to AI assistants and messaging tools, not that they have stopped needing Salesforce. The fix is to remove friction and meet users inside Slack, Teams, email and AI assistants, while saving them time rather than adding administrative work.

The post recommends researching before changing anything. Admins should interview users or watch them work to learn which interfaces they prefer, which workflows succeed, and where context switching, mandatory fields, dense page layouts and multi-object actions cause problems. This research shows whether the real issue is tab fatigue or a poorly designed Lightning Experience.

Once the needs are clear, Salesforce can be brought to the chosen interface through MCPs, plugins and skills. The author uses Claude as the example: standard skills let users query, analyze and update records in plain language while respecting existing permissions, and connecting email and Slack reduces tab switching. Custom work such as auto-launched flows can then be exposed so users can escalate a Case, change record ownership or start a return from the chat. The Headless Experience Layer is mentioned as a way to place elements into widgets on any surface.

For measurement, the author says adoption should be judged by business KPIs rather than logins. Examples include opportunity stage progression velocity, the share of deals with populated Next Steps and decision-maker contacts, and time saved on manual data entry through integrations and automations. The advice closes by suggesting admins start with one friction point, connect Salesforce to the assistant the team already uses, and then migrate commonly used flows.
