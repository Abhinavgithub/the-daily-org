---
title: Designing a channel for personal AI agents acting on customers' behalf
original_title: Prepare Your Channel Architecture for Personal AI Agents
url: https://www.salesforce.com/blog/channel-architecture-personal-ai-agents/
source: Salesforce Architects
source_type: official
date: 2026-12-10
section: architecture
personas:
  - architect
  - developer
tags:
  - personal-ai-agents
  - agent-channel
  - agent-registry
  - agent-identity
  - delegated-authority
  - agentforce
authors:
  - Andrew Tait
  - Miriam McCabe
why_read: "You will learn four architecture decisions for serving customers' personal AI agents: exposing data, assigning ownership, verifying agent identity and authority, and enforcing money decisions in deterministic logic. The article is a practical guide for architects building an agent-facing channel."
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The four decisions for launching an agent channel, in the order the article presents them
  steps:
    - Open data to agents first
    - Name an owner and set targets
    - Verify agent identity and authority
    - Put money decisions in Flow or Apex
  icons:
    - database
    - people
    - shield
    - gear
image: https://www.salesforce.com/blog/wp-content/themes/salesforce-blog/dist/images/offer-block/offer-illustration-layout-one.png
---

Personal AI agents from providers such as OpenAI, Google, Meta and Amazon increasingly act for customers, and the article argues that businesses need an agent channel alongside their human channels. It cites Salesforce data showing AI and agents influenced $262 billion of global online sales in the 2025 holiday season, and says customers used retailers' service agents 126% more during the holiday rush. The authors suggest the next request a contact center receives may come from a customer's agent rather than the customer.

The first decision is to open your data to agents before deploying your own business agent. Publishing a catalog and APIs lets the customer's agent reason over your data, though it may choose offers on price alone. A business agent of your own lets you respond where margin depends on retention or negotiation. Either way, each domain should have one system of record for price, plan, policy and consent, and journeys should be tested by walking them through the website, APIs and phone line as an agent would.

The second decision is to give the channel a named owner, track task completion, containment, policy exceptions and cost per resolution, and register each tool in Agent Registry as a release gate. The third is to verify agent identity and delegated authority, with the customer authorizing their agent through Customer Identity, every action identifying the customer from the token, and writes made idempotent because retries can run them twice. The fourth is to implement refunds, credits, discounts and retention offers as deterministic Flow or Apex rules, recomputing eligibility on each action rather than leaving it to an LLM's reasoning, which a persistent agent could eventually talk around.

The article closes by recommending starting with two or three journeys, such as order status or plan changes, and running agents on the same data and rules as human channels. It points to further reading on integration patterns, trust and outbound MCP traffic.
