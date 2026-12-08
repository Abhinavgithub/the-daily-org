---
title: Single-token decision models cut Agentforce topic-routing latency by over 30x
original_title: "Engineering AI Decision Models: How Salesforce Slashed Agentforce Routing Latency by Over 30x"
url: https://engineering.salesforce.com/engineering-ai-decision-models-how-salesforce-slashed-agentforce-routing-latency-by-more-than-30x/
source: Salesforce Engineering
source_type: official
date: 2026-12-08
section: agentforce-and-ai
personas:
  - architect
  - developer
tags:
  - agentforce
  - topic-routing
  - latency
  - decision-models
  - single-token-prediction
  - zero-shot-classification
authors:
  - Sitaram Asur
  - James Zhu
  - Shiva Kumar Pentyala
why_read: You will learn how Salesforce replaced a generative model for topic routing with a single-token classifier that runs in under 50 milliseconds, and the training techniques that let it handle unseen categories. You will also get a set of criteria for deciding which decisions in your own agent workflows could move to a specialized model.
interest_score: 7
depth_score: 7
novelty_score: 7
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How Koa Decisions turns a routing choice into a single output prediction
  steps:
    - Reserve a control token per category
    - Describe each category in natural language
    - Randomize label-to-token mappings in training
    - Predict one control token at inference
    - Map the token to the routing decision
image: https://engineering.salesforce.com/wp-content/uploads/2026/12/image-7fa96a86.jpeg?w=1024
---

Salesforce set out to compress a roughly 1.5-second AI decision into under 50 milliseconds without losing the ability to interpret complex instructions or handle categories not seen in training. Its answer is Koa Decisions, an in-house model built on the patented HyperClassifier technology and trained on Google's open-weight Gemma model. The team argues that a general-purpose generative model is not needed for every intelligent decision, and that separating discrete decisions from content generation is the key architectural step.

The core design change is to treat classification as one atomic prediction rather than generating a category name. Each candidate is described in natural language and assigned a reserved control token, so a routing decision needs exactly one output prediction step regardless of how long the label would be as text. Key-value caching avoids reprocessing stable instructions. The article notes that input prefill still scales with prompt length, so the constant-time property applies to output steps only.

To make this work without fixed label mappings, training supervises only the final output position, randomizes the association between labels and control tokens, and performs a restricted argmax over valid tokens at inference. Randomization pushes the model to read candidate descriptions instead of memorizing token assignments, which supports zero-shot classification of new categories. The authors say the method is model-agnostic and have applied it to Gemma, Mistral and GPT-OSS families, with up to 500 control tokens reserved in their framework.

For Agentforce topic routing, replacing the general-purpose GPT model with the decision model cut latency from about 1.5 seconds to under 50 milliseconds. The same approach was applied to semantic endpointing in voice AI. In a separate intent-routing benchmark the article reports 85.5% accuracy at about half a second, with up to 7.5x faster median inference than the frontier LLMs tested. The team says it evaluates against production prompts and synthetic datasets, and does not fine-tune on customer data.

The article closes with a set of criteria for finding similar opportunities: classification, agent and model routing, policy enforcement, safety checks and voice AI. It suggests weighing how often a decision occurs, whether it sits on the critical path, its latency cost and the impact of a wrong prediction. Salesforce says it has identified roughly 10 to 20 potential applications internally.
