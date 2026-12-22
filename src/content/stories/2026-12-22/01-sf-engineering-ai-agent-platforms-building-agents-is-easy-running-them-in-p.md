---
title: Running AI agents in production needs a shared platform, not just a demo
original_title: "AI Agent Platforms: Building Agents Is Easy. Running Them in Production Takes a Platform"
url: https://engineering.salesforce.com/ai-agent-platforms-building-agents-is-easy-running-them-in-production-takes-a-platform/
source: Salesforce Engineering
source_type: official
date: 2026-12-22
section: agentforce-and-ai
personas:
  - architect
  - developer
tags:
  - ai-agents
  - llm-gateway
  - ai-platform
  - trust-layer
  - model-routing
  - agent-observability
authors:
  - Bhavesh Doshi
why_read: You will learn why building an agent is the easy part, how Salesforce layered its AI platform around an LLM Gateway and AI Router, and the rule for deciding what the platform owns versus what application teams own.
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How a request moves through the Salesforce AI platform layers described in the article
  steps:
    - "LLM Gateway: access, routing and metering"
    - "Trust Layer: PII masking and injection defense"
    - "AI Router: regional routing with data residency"
    - Multi-tenant model hosting and inference
    - Experimentation and observability
---

The author argues that coding agents make it quick to build an AI agent, but operating many agents securely, reliably and cost-effectively across regions is a different problem. Once an organization has many teams, models and integrations, the operational burden grows as fast as the agent count, so a shared platform becomes necessary.

Salesforce describes its AI platform as a set of layers exposed to product teams through common interfaces. The LLM Gateway provides consistent access to external and internally hosted models, handling provider integration, authentication, routing, capacity, regional deployment, rate limiting and metering, and it connects to a Trust Layer offering PII masking, toxicity detection and prompt-injection defense. Behind it, multi-tenant model hosting and an AI Router send requests to the home region where possible and reroute them when capacity is constrained, subject to data-residency rules. Techniques such as quantization, dynamic batching and GPU sharing improve serving economics, alongside experimentation tooling that replays production traffic and observability that centralizes trace data.

The guiding rule is that the platform owns what is shared, undifferentiated and hard, while the application owns what differentiates the product. The author recommends standardizing shared services while exposing extension hooks, so teams can adapt metering or metrics without forking the platform. He also notes that global operation raises capacity and production-readiness challenges, and that agent behavior can shift when a model, prompt or data changes, which makes continuous evaluation core infrastructure.

The piece closes with practical guidance: decide how to roll back before launch, define what good means before customers see it, roll out changes on evidence, and treat model or provider changes as configuration rather than rewrites.
