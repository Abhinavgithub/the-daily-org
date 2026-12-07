---
title: Headless 360 exposes Salesforce capabilities to AI agents through MCP and APIs
original_title: "Salesforce Headless 360 Explained: How It Fits Agentforce"
url: https://dev.to/bhavik168/salesforce-headless-360-explained-how-it-fits-agentforce-moh
source: dev.to
source_type: community
date: 2026-12-07
section: agentforce-and-ai
personas:
  - developer
  - admin
  - architect
tags:
  - headless-360
  - mcp
  - agentforce-vibes
  - agent-script
  - einstein-trust-layer
authors:
  - Bhavik Mehta
why_read: You will learn what Salesforce Headless 360 ships at TDX 2026, how its three pillars of build, deploy and govern work, and what the free Developer Edition limits mean for trying it. You will also see where the governance and licensing constraints sit before you plan any production use.
interest_score: 7
depth_score: 6
novelty_score: 6
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: parts
  caption: The three structural pillars of Salesforce Headless 360
  whole: Headless 360
  parts:
    - Build Any Way You Want
    - Deploy to Any Surface
    - Govern What Agents Do
  icons:
    - code
    - layers
    - shield
image: https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fk2vknqq2zt2deksakuql.png
---

Salesforce Headless 360 is the company's bet that enterprise software will increasingly be used by AI agents rather than through a browser. It exposes capabilities across Salesforce CRM, Agentforce, Data Cloud and Slack as APIs, MCP tools and CLI commands. The article lists what shipped at TDX 2026, including more than 60 MCP tools, more than 30 coding skills, the Agentforce Experience Layer, Agentforce Vibes 2.0 and the AgentExchange marketplace.

The platform is organised around three pillars. The first, build, ships in the @Salesforce/mcp package within the SF DX toolchain and gives coding agents such as Claude Code and Cursor live access to a real org. Salesforce reports a 40% reduction in build cycle times during early access, a figure the author says will need independent testing. The second pillar, deploy, is the Agentforce Experience Layer, which lets a workflow component be built once and rendered in Slack, Microsoft Teams, ChatGPT and other MCP clients. The third pillar, govern, includes Testing Center, custom evals, Agent Script, A/B testing, session tracing and the Einstein Trust Layer, which applies to every session and masks PII before data reaches an external model.

Agentforce Vibes 2.0 is a browser-based VS Code IDE included in every free Developer Edition org, with Claude Sonnet 4.5 as the default model and a plan mode that previews changes before they run. The author notes that the free edition allows 110 MCP requests a month, so production use needs an Enterprise Edition license and an Agentforce add-on. Early adopters cited include Engine, which runs an agent handling half of its customer service cases, and several AgentExchange listings reporting shorter sales cycles.
