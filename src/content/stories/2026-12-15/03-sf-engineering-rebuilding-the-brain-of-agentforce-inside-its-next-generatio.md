---
title: How Salesforce unified three Agentforce reasoning engines without breaking agents
original_title: "Rebuilding the Brain of Agentforce: Inside Its Next-Generation AI Reasoning Engine"
url: https://engineering.salesforce.com/rebuilding-the-brain-of-agentforce-inside-its-next-generation-ai-reasoning-engine/
source: Salesforce Engineering
source_type: official
date: 2026-12-15
section: agentforce-and-ai
personas:
  - developer
  - architect
tags:
  - agentforce
  - reasoning-engine
  - agent-script
  - mcp
  - voice-ai
  - backward-compatibility
authors:
  - Deepak Tundagura
why_read: You will learn how Salesforce merged separate text, voice and partner reasoning engines into one graph-based runtime, and the design choices behind deterministic execution, interruption handling and long-running agents. It is useful context for anyone building or architecting Agentforce agents.
interest_score: 7
depth_score: 8
novelty_score: 8
utility_score: 6
model: anthropic/claude-haiku-5.5
image: https://engineering.salesforce.com/wp-content/uploads/2026/12/image-ddba043c.jpeg?w=1024
figure:
  kind: compare
  caption: The unified engine replaces three separate reasoning engines with one shared graph-based engine
  left:
    heading: "Before: three engines"
    points:
      - Separate engines for text and voice
      - Partner-built engine maintained apart
      - Same instructions, different behavior
      - No native asynchronous support
  right:
    heading: "After: one unified engine"
    points:
      - Graph-based engine with plugin model
      - Build an agent once, deploy anywhere
      - Shared fixes benefit every channel
      - Asynchronous graph execution in progress
  icons:
    - layers
    - check
---

Salesforce's engineering team set out to replace three separate AI reasoning engines, used for text, voice and some partner integrations, with one unified engine. Agents built on the old engines behaved differently depending on the channel, and the lack of native asynchronous support blocked features such as long-running tasks and agent-to-agent interactions. The goal was to let customers build an Agentforce agent once and deploy it to voice, web, SMS, WhatsApp or other messaging channels, without asking them to rebuild existing agents.

The new engine is a graph-based design with a plugin model, so teams can add custom reasoning nodes, tools and request processors without forking the engine. OpenTelemetry standardizes telemetry across components. The team also added Agent Script to support deterministic business logic alongside LLM reasoning. To preserve backward compatibility when moving from the legacy Java engine to Python, they audited hundreds of documented work items and applied five layers of validation, including behavior-driven tests run against both engines with a 100% pass rate required before migration. Staged migration kept in-flight sessions on their existing engine while upgrade tooling helped customers convert and validate agents.

For security and control, authentication steps and other critical boundaries are enforced by the runtime rather than left to the model. Model Context Protocol tools are approved by administrators at design time, and the runtime compares tool schema signatures against approved versions to catch unauthorized changes. For voice latency, the engine runs a small-talk reasoner in parallel with the primary engine and uses an LLM judge to pick the response. Interruptions are handled through a locking mechanism and a judge that decides whether to cancel, ignore or queue incoming messages.

The article closes with the work under way for long-running autonomous agents, covering durable state, memory and context management, asynchronous graph execution, plan-act-evaluate loops, and checkpointing so interrupted workflows can resume.
