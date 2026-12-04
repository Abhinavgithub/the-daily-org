---
title: Salesforce confirms how agent actions and MCP calls will be metered and priced
original_title: Salesforce Finally Confirms New Agent and MCP Pricing
url: https://www.salesforceben.com/salesforce-finally-confirms-new-agent-and-mcp-pricing/
source: Salesforce Ben
source_type: community
date: 2026-12-04
section: agentforce-and-ai
personas:
  - admin
  - architect
  - developer
tags:
  - agent-actions
  - flex-credits
  - mcp-server
  - agent-pricing
  - personal-agents
authors:
  - Ross Collie
why_read: You will learn what counts as an agent action, the monthly allowance per edition, the Flex Credit rates for Standard and Advanced actions, and the rollout dates that affect your org. The distinction between free Discover and Describe calls and metered Dispatch calls matters for architecture.
interest_score: 8
depth_score: 8
novelty_score: 8
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key dates in the rollout of personal agents, Claude support and enterprise agents
  events:
    - when: 8 Dec 2026
      label: Personal agents and registration go GA
    - when: 14 Dec 2026
      label: Salesforce in Claude targeted for GA
    - when: 31 Jan 2027
      label: Premium Agentic Security targeted for GA
    - when: Feb 2027
      label: Enterprise and partner agents targeted for GA
  icons:
    - robot
    - shield
    - lock
    - people
figure_image: /figures/2026-12-04/15-salesforce-ben-salesforce-finally-confirms-new-agent-and-mcp-pricing.png
---

Salesforce has confirmed how AI agents will work with the platform and what they will cost, following its September announcement that agentic MCP and API calls would consume Flex Credits. Every eligible edition now lets each licensed user connect their Salesforce account to a personal agent at no extra charge, whether that agent is Claude, Copilot, ChatGPT, Salesforce in Quick or a partner agent. Agents that act for the whole organization are treated as enterprise agents and metered separately.

The article explains that the Salesforce MCP Server is presented as the preferred single entry point for agents, offering four tools: Discover and Describe, which locate and load skills, and Dispatch and Dispatch Read Only, which do the work. Discover and Describe are always free within fair-use limits, so an agent exploring an org does not draw on the allowance. Only actions that read data, write records, or run a Flow or Apex count, and failed requests are not charged. Agent actions are tracked apart from existing API limits, and the allowance is pooled across all licensed users and resets monthly.

Allowances per user per month are 12,500 for Max and Agentforce 1 editions, 5,000 for Core and Advanced, 500 for Enterprise and Unlimited, and 200 for Starter and Pro Suite. Beyond the allowance, a Standard action (a single create, read, update or delete on one object) costs 2 Flex Credits, or $0.01, and an Advanced action (multi-object work or anything triggering a Flow or Apex) costs 20 Flex Credits, or $0.10. A simple update that fires record-triggered automation counts as Advanced. Agentforce, Slackbot and acquired products sit outside this meter under their own pricing.

No charges apply yet, since metering begins only after 30 days' written notice. Key dates include December 8, 2026 for general availability of personal agents and registration, December 14, 2026 for Salesforce in Claude, January 31, 2027 for Premium Agentic Security, and February 2027 for enterprise and partner agents. Traditional integrations keep their current API limits, and building and testing remain free in Sandboxes, Scratch Orgs and Developer Edition orgs. Salesforce says this is not the final word on agent pricing.
