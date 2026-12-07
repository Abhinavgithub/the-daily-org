---
title: How Agentforce agents route, reason and bill their work
original_title: Comment fonctionne Salesforce Agentforce
url: https://dev.to/antoine_laurentt/comment-fonctionne-salesforce-agentforce-3hed
source: dev.to
source_type: community
date: 2026-12-07
section: agentforce-and-ai
personas:
  - admin
  - architect
  - developer
tags:
  - agentforce
  - atlas-reasoning-engine
  - agent-script
  - einstein-trust-layer
  - flex-credits
authors:
  - Antoine Laurent
why_read: You will understand how an Agentforce agent moves from a user message through sub-agents, actions and the Atlas engine to a reply, and what each run costs under the current pricing. You will also see where Agentforce stops and external coding agents would have to take over.
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How an Agentforce message is handled, as the article describes the routing and reasoning loop
  steps:
    - Message sent to a starting sub-agent
    - Instructions resolved into a prompt
    - LLM picks an action or a reply
    - Results loop back, up to seven passes
    - Agent replies to the user
  icons:
    - mail
    - gear
    - robot
    - bolt
    - check
image: https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fcift25njsit3j3nz08bs.png
held_from: 2026-12-04
---

Agentforce is Salesforce's platform for AI agents, and each agent is built from sub-agents (called Topics until April 2026), each holding instructions and Actions. The Atlas reasoning engine is graph-based: it routes a message to a sub-agent, resolves the logic you wrote, calls the language model only after that step, and loops through Actions up to seven reasoning passes before replying. Agents run as the logged-in user, as a dedicated agent user, or as a verified site user, depending on their type, and the article warns that unverified web chat customers can reach every record the agent user can see.

Agents can read CRM data within the permission model, and unstructured content can be added through Agentforce Data Libraries or the Search the Web Action, with retrieval-augmented generation recommended for that content. Model choice is limited to Salesforce's options: a Salesforce default mix, Anthropic Claude Haiku 4.5 on Amazon Bedrock, or Google Gemini on Vertex AI. Every model call passes through the Einstein Trust Layer, which masks sensitive data, checks toxicity and enforces zero retention with external providers. Testing runs in batches through the Agentforce Testing Center, and the article advises running it in a Sandbox because tests consume credits and can change CRM data.

Pricing is listed at a Salesforce Foundations price of $0, Flex Credits at $500 per 100,000 credits (20 per standard Action), Conversations at $2 each, add-ons at $150 per user per month and an Agentforce User License at $5 per user per month. The author works through the example of a three-Action service chat, which costs 60 credits or $0.30 on Flex Credits against $2 under per-conversation pricing. Flex Credits and Conversations cannot coexist in one org, and unused credits do not carry over. The article ends by noting what Agentforce does not do: it cannot run external coding agents, use bring-your-own models in its core engine, or operate outside Salesforce.
