---
title: What the Agentforce Specialist exam covers and how to prepare for it
original_title: Salesforce Agentforce Specialist Certification Guide & Tips
url: https://www.salesforceben.com/salesforce-agentforce-specialist-certification-guide-tips/
source: Salesforce Ben
source_type: community
date: 2026-12-20
section: agentforce-and-ai
personas:
  - developer
  - admin
  - architect
tags:
  - agentforce-specialist
  - agent-script
  - prompt-builder
  - data-360
  - agentforce-testing-center
  - certification
authors:
  - Lauren Metcalf
why_read: You will know the exam format, the five weighted topic areas, and the specific concepts most likely to be tested, including the distinction between filters and instructions and how RAG retrieval is configured in Data 360. You will also get a study plan built on the official exam guide and Trailhead trails.
interest_score: 7
depth_score: 8
novelty_score: 5
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: parts
  caption: The exam is split into five weighted topic areas, the largest being AI Agents
  whole: Agentforce Specialist exam
  parts:
    - "AI Agents: 35%"
    - "Prompt Engineering: 20%"
    - "Data 360 Fundamentals: 20%"
    - "Testing and deployment: 10%"
    - "Governance and observability: 10%"
    - "Multi-agent orchestration: 5%"
  icons:
    - robot
    - doc
    - database
    - check
    - shield
    - flow
held_from: 2026-12-18
---

The Agentforce Specialist certification tests how to configure, apply, test and deploy Agentforce from a sandbox. The exam has 60 multiple-choice and multiple-select questions, 105 minutes, a 72% pass mark, a $200 fee and $100 retakes, with no prerequisites. The author suggests the Platform Administrator and Platform App Builder certifications as useful background if your Salesforce foundations are thin.

AI Agents is the largest area at 35% and has changed most, with its objectives now built around the new Agentforce Builder and Agent Script. Agent Script combines LLM reasoning with deterministic logic, and it can be viewed as Canvas blocks or as raw script. The author stresses that a filter (an available-when clause) is a hard gate the LLM cannot bypass, while a prompt instruction is only guidance, so an 'must never run before verification' requirement points to a filter. Service agents act as a dedicated agent user with that user's permissions, whereas Employee agents respect the logged-in user's permissions and sharing.

Prompt Engineering (20%) covers when to use Prompt Builder, the Field Generation and Flex template types, separate permissions for managing and running templates, grounding techniques, and the Einstein Trust Layer. Only the active version of a template runs, and grounding respects the running user's object and field permissions. Data 360 Fundamentals (20%) walks through the retrieval-augmented generation pipeline of ingestion, chunking, embedding, retrieval, grounding and generation, and compares vector and hybrid search. Hybrid search costs roughly twice the Data 360 credits and adds latency, and a retriever can only query one search index.

The smaller areas are Testing, Deployment and Maintenance (10%), Governance and Observability (10%), and Multi-Agent Orchestration (5%). Deployment needs dependencies, the agent user, channel configuration and active versions checked, not just the metadata. Session tracing must be enabled before launch because analytics cannot reach back to earlier conversations. For the multi-agent topic, MCP connects agents to tools and A2A connects agents to other agents. The guide closes with a study plan and exam tactics.
