---
title: Salesforce sets out how agents connect, identify themselves and are priced
original_title: How Agents Will Work with Salesforce, and What It Will Cost
url: https://www.salesforce.com/news/stories/agents-pricing-packaging-update/
source: Salesforce News
source_type: official
date: 2026-12-03
section: agentforce-and-ai
personas:
  - admin
  - architect
  - developer
tags:
  - salesforce-mcp-server
  - agent-identity
  - agent-actions
  - flex-credits
  - agentic-security
authors:
  - Patrick Stokes
  - Rohan Kumar
why_read: You will learn how the Salesforce MCP Server exposes its four tools, which work counts against agent-action allowances, how personal and enterprise agents are metered, and the dates when registration and pricing take effect.
interest_score: 8
depth_score: 8
novelty_score: 8
utility_score: 8
model: anthropic/claude-haiku-5.5
also:
  - title: How the Headless Toolkit and AgentExchange Continue to Deliver Trusted Actions Everywhere
    url: https://www.salesforce.com/blog/headless-toolkit-and-agentexchange-deliver-trusted-actions/
    source: Salesforce Blog
  - title: "Salesforce Quarterly Highlights: FY27 Q3 Product Releases and Corporate Announcements"
    url: https://www.salesforce.com/news/stories/fy27-q3-highlights/
    source: Salesforce News
figure:
  kind: timeline
  caption: Key dates for personal and enterprise agents, from general availability to the registration deadline
  events:
    - when: December 8
      label: Personal agents and registration go GA
    - when: December 14
      label: Salesforce in Claude targeted for GA
    - when: January 21
      label: Premium Agentic Security targeted for GA
    - when: February
      label: Enterprise and partner agents targeted GA
    - when: 8 March 2027
      label: Personal agent registration deadline
figure_image: /figures/2026-12-03/04-sf-news-how-agents-will-work-with-salesforce-and-what-it-will-cost.png
---

Salesforce says it has listened to customers and partners since its MCP access plan was announced at TDX and the Headless 360 MCP server launched in beta. The company now sets out how agents will work with Salesforce and what they will cost. Personal agents, which sign in with an individual's identity and can do only what that person can do, are included with eligible editions. Agents acting for the whole organization are enterprise agents and will be metered on the work they do, using Flex Credits.

The Salesforce MCP Server is presented as the single front door for any agent, whether it is Claude, Microsoft Copilot, ChatGPT or another MCP-capable tool. It gives agents one entry point across Salesforce products, built-in skills, and the same page layouts and Validation Rules users face, so agents cannot make updates the org would reject. Agents work with semantic understanding of objects, fields and relationships, and Salesforce UI renders inside those tools. Scope of access can be defined per registered agent.

Metering turns on the agent action, which is an actual read, create, update, delete, Flow run or Apex execution. The MCP tools Discover and Describe are free within fair-use limits, while Dispatch and Dispatch read-only count. Failed requests are not counted. Each eligible edition includes a monthly pooled allowance per licensed user, from 200 on Starter and Pro Suite up to 12,500 on Max and Agentforce 1. Enterprise agent work is priced at 2 Flex Credits ($0.01) for a standard single-object operation and 20 Flex Credits ($0.10) for Advanced work, including anything that triggers a Record-Triggered Flow or Apex.

Every agent must register and identify itself on every request, and Agent registration replaces the External Client App setup. Registered agents get their own identity, scoped access and an activity record, with Premium Agentic Security available as an add-on or in Max and Shield. Nothing is charged today; metering starts only after at least 30 days' written notice. Key dates are December 8 for personal agents going generally available, December 14 for Salesforce in Claude, January 21 for Premium Agentic Security, and February for enterprise and partner agents, with personal agent registration required by March 8, 2027.
