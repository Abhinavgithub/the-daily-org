---
title: Designing Agentforce multi-agent systems around latency, trust and Context
original_title: "Multi-Agent AI Architecture: How Agentforce Balances Intelligence, Latency, and Security"
url: https://engineering.salesforce.com/multi-agent-ai-architecture-how-agentforce-balances-intelligence-latency-and-security/
source: Salesforce Engineering
source_type: official
date: 2026-12-18
section: agentforce-and-ai
personas:
  - architect
  - developer
tags:
  - agentforce
  - multi-agent-ai
  - agent-handoff
  - latency
  - mcp-tools
  - agent-architecture
authors:
  - Stephen Petschulat
why_read: You will learn when splitting work across Agentforce agents is worth the cost, how handoffs and decision models cut latency, and when a constrained capability should be an MCP tool instead of an agent.
interest_score: 8
depth_score: 8
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: A handoff moves the routing overhead to the first call instead of every call
  steps:
    - Initial agent receives the request
    - Decision model picks the right agent
    - Interaction hands off to that agent
    - Later turns run directly with that agent
image: https://engineering.salesforce.com/wp-content/uploads/2026/12/multi-agent-ai-architecture-how-agentforce-balances-intelligence-latency-security-1.jpeg?w=1024
figure_image: /figures/2026-12-18/03-sf-engineering-multi-agent-ai-architecture-how-agentforce-balances-intellig.png
---

The article argues that splitting an AI agent into several agents is not like splitting a microservice. Each agent brings its own context window and reasoning, which adds intelligence and can strengthen trust boundaries, but it also adds latency that can grow from milliseconds to tens of seconds, amplifies overlapping non-deterministic errors, and raises coordination costs because agents often talk to each other in text. The author's team saw two failure modes with early adopters: over-decomposed systems that slowed operations from five to 10 seconds to 10 to 20 seconds, and monolithic agents that crowded too much into one context window.

To decide where agent boundaries belong, the article proposes four questions: whether the capability needs independent intelligence, whether the application can tolerate the extra latency, whether it needs a separate trust boundary, and whether independent agents would add unpredictable overlap. If a capability does not need its own reasoning, it can be exposed as a constrained tool through a Model Context Protocol server instead. Team ownership should not drive the architecture, though it can shape it.

For latency, Agentforce offers agent supervision, where one agent keeps calling another, and agent handoff, where an initial agent routes the interaction and then steps out. Handoffs move the overhead to the first call. A fast decision model, a smaller and more constrained LLM sometimes called a System 1 model, can make that routing very cheap. The article also suggests matching each operation to a model by speed, cost, reasoning need, instruction adherence and tool-calling accuracy, rather than defaulting to a frontier model. It closes with six practices: define boundaries, evaluate critical-path latency, separate agents from tools, choose between supervision and handoff, match intelligence to the task, and refactor both monolithic and over-split designs.
