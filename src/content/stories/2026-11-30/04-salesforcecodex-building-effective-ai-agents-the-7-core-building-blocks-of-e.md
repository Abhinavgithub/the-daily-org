---
title: Seven building blocks of an enterprise AI agent architecture
original_title: "Building Effective AI Agents: The 7 Core Building Blocks of Enterprise AI Agent Architecture"
url: https://salesforcecodex.com/salesforce/enterprise-ai-agent-architecture/
source: SalesforceCodex
source_type: community
date: 2026-11-30
section: agentforce-and-ai
personas:
  - architect
  - developer
tags:
  - ai-agents
  - enterprise-architecture
  - rag
  - agent-orchestration
  - perception-reasoning-execution
authors:
  - Dhanik Lal Sahni
why_read: You will learn the seven architectural layers an enterprise AI agent needs beyond an LLM and a prompt, including perception, planning, memory and retrieval, execution, and feedback. The article walks through a flight-change example to show how the layers interact.
interest_score: 6
depth_score: 7
novelty_score: 4
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: parts
  caption: The article's enterprise AI agent architecture is built from seven blocks
  whole: Enterprise AI agent architecture
  parts:
    - Perception
    - Reasoning and planning
    - Memory and retrieval
    - Action and execution
    - Feedback and adaptation
  icons:
    - search
    - layers
    - database
    - gear
    - chart
image: https://res.cloudinary.com/duws9yaa5/image/upload/v1795852520/enterprise-ai-agent-architecture-SalesforceCodex_aznmo2.webp
held_from: 2026-11-29
---

The article argues that an AI agent for business is more than a language model with a good prompt. It contrasts a traditional chatbot, which explains policies and hands off to a person, with an agent that can read a booking, evaluate alternatives, calculate charges, execute an approved change through APIs and verify the result. The author frames agents as engineered enterprise systems that must run reliably, securely and within existing processes.

The first two building blocks are perception and reasoning and planning. Perception covers collecting input from several channels, processing it, identifying intent and entities, enriching context from enterprise systems, and handling multimodal input such as screenshots. Reasoning and planning covers understanding the objective, evaluating information, deciding on options, decomposing tasks, managing dependencies and validating the plan before execution. The article stresses that critical eligibility, financial or compliance decisions should not rest on LLM reasoning alone, and that human approval should apply to high-impact steps.

The next blocks cover memory and retrieval, and action and execution. Memory is described as working, long-term, episodic and semantic, with retention and consent controls, while retrieval-augmented generation grounds answers in current enterprise knowledge. Action and execution covers tool selection, API invocation, authorization, workflow orchestration, transaction execution, result verification and error recovery. The article notes that idempotency, least-privilege access, transaction integrity and auditability matter, and that an agent should verify outcomes rather than assume success from an accepted API request. The seventh block, feedback and adaptation, is introduced at the end and the article is cut off partway through that section.
