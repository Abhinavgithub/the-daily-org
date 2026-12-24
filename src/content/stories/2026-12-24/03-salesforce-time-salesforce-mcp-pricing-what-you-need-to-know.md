---
title: "Salesforce MCP Server pricing: allowances, Flex Credits and what counts as an action"
original_title: "Salesforce MCP Pricing: What You Need to Know"
url: https://salesforcetime.com/2026/12/23/salesforce-mcp-pricing-what-you-need-to-know/
source: Salesforce Time
source_type: community
date: 2026-12-24
section: agentforce-and-ai
personas:
  - admin
  - architect
  - developer
tags:
  - mcp-server
  - flex-credits
  - agent-actions
  - enterprise-agents
  - record-triggered-flow
authors:
  - Yumi Ibrahimzade
why_read: You will learn how the Salesforce MCP Server is metered for personal and enterprise agents, which calls count as Standard or Advanced Flex Credits, and which automation on your objects could raise the cost of an agent's updates. You will also get the key dates before metering begins.
interest_score: 8
depth_score: 8
novelty_score: 8
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Enterprise agent actions are charged differently depending on whether they are simple or automated
  left:
    heading: Standard action
    points:
      - One create, read, update or delete
      - Single object only
      - 2 Flex Credits, $0.01
  right:
    heading: Advanced action
    points:
      - Multi-object work or Flow or Apex call
      - Includes Record-Triggered Flows
      - 20 Flex Credits, $0.10
  icons:
    - check
    - bolt
image: https://salesforcetime.com/wp-content/uploads/2026/12/image-48.png
figure_image: /figures/2026-12-24/03-salesforce-time-salesforce-mcp-pricing-what-you-need-to-know.png
---

Salesforce has announced pricing and packaging for its MCP Server, which lets AI agents such as Claude, ChatGPT or Copilot connect to Salesforce under the user's own permissions. Until now the connection has been free, but Salesforce has said metering will begin after at least 30 days' written notice. Personal agents, which sign in as a specific user, come with each licensed user's monthly allowance and need no extra purchase. Enterprise agents, which run independently and act for the whole org, are metered with Flex Credits from the first action.

The monthly allowance depends on edition, ranging from 12,500 agent actions per user on Max and Agentforce 1 down to 200 on Starter and Pro Suite. All licensed users share one pool that resets each month, so 100 Enterprise users share 50,000 actions. Salesforce says its typical top beta user takes fewer than 200 actions a month. The announcement gives no allowance for Professional or Performance Edition, only upgrade options. Discover and Describe steps are subject only to fair-use limits, while Dispatch calls, including read-only ones, count as actions. Failed requests are not counted, and one prompt can produce several actions.

For enterprise agents, Standard actions cover a single create, read, update or delete on one object and cost 2 Flex Credits, or $0.01 at list price. Advanced actions cover everything else, including multi-object work and calls that trigger a Flow or Apex, and cost 20 Flex Credits, or $0.10. The author's example shows the effect: 1,000 Case updates with no automation cost $10, but the same updates firing a Record-Triggered Flow cost $100. The author suggests reviewing automation on the objects agents touch, and notes that the announcement does not say whether a flow that fails its entry conditions still makes the call Advanced.

The timeline runs from personal agents and agent registration becoming generally available on December 8, 2026, through targeted general availability of enterprise and partner agents in February 2027, to March 8, 2027 as the deadline to register existing personal agents.
