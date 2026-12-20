---
title: Splitting monolithic agents into a three-tier hierarchy to control context bloat
original_title: Design Hierarchical Agent Networks That Scale
url: https://www.salesforce.com/blog/design-hierarchical-agent-networks/
source: Salesforce Architects
source_type: official
date: 2026-12-20
section: agentforce-and-ai
personas:
  - architect
  - developer
tags:
  - multi-agent-architecture
  - context-bloat
  - agent-hierarchy
  - agent-fabric
  - mulesoft
authors:
  - Scott Ratliff
  - Gulal Kumar
why_read: You will learn why a single agent with many tools degrades in cost, latency and accuracy, and how a strategic orchestrator, domain brokers and specialist agents divide the work. You will also see how Agent Fabric uses MCP, A2A and a declarative YAML topology to govern such a network.
interest_score: 6
depth_score: 6
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Requests pass from the top orchestrator down through domain brokers to specialist agents
  steps:
    - Strategic orchestrator reads user intent
    - Domain broker routes within its domain
    - Specialist agent runs a minimal toolset
image: https://www.salesforce.com/blog/wp-content/themes/salesforce-blog/dist/images/offer-block/offer-illustration-layout-one.png
held_from: 2026-12-17
---

The article argues that agents usually start small and grow into monoliths as tools and edge-case instructions accumulate. Because one context window is shared across all tasks, intermediate results pile up and carry into later steps, causing context bloat, higher token cost, slower responses and, eventually, instruction paralysis where overlapping tool definitions lead the model to pick the wrong action. Splitting work into smaller agents also makes each one easier to test and change without retesting the whole agent.

The proposed remedy is a three-tier hierarchy. A strategic orchestrator handles user intent and carries no execution tools, talking only to a few domain brokers. Domain brokers, for areas such as Order Management, Returns or Billing, route requests to three to five specialist agents without running tools themselves. Specialist agents hold a minimal toolset and narrow instructions. The authors note that a two-tier design fails at scale because the orchestrator must read every agent card on each request, and that another broker layer can be added when a domain grows too large.

The article also recommends grouping agents around stable business capabilities such as checking order status or processing a return, rather than around departments, since org charts change and mirroring them copies communication lines into software and duplicates reusable logic. Agent Fabric is presented as the control plane for such networks, defined in an agent-network.yaml file. It uses MCP for tool access and A2A for delegation between agents, and provides an Agent Registry, an Agent Broker, an Omni Gateway for schema validation, PII masking, rate limits and identity propagation, and an Agent Visualizer for tracing and OpenTelemetry metrics. The piece closes with three starting tasks: audit context boundaries, decouple topology into declarative specs, and enforce gateway governance.
