---
title: Winter '27 Agent Script adds safety tuning, retriever actions and model control
original_title: What’s New in Agent Script for Winter ’27
url: https://developer.salesforce.com/blogs/2026/12/whats-new-in-agent-script-for-winter-27
source: Salesforce Developers Blog
source_type: official
date: 2026-12-16
section: agentforce-and-ai
personas:
  - developer
  - architect
tags:
  - agent-script
  - agentforce
  - safety-classifications
  - retriever-actions
  - model-config
  - adaptive-language
authors:
  - Mohith Shrivastava
why_read: You will learn how to redefine Agentforce safety classifications, ground answers with retriever actions, route output per channel, and move an agent to GPT-5.6 Luna before GPT-4.1 retires. The post also shows how to inspect the compiled agent to confirm what actually runs.
interest_score: 9
depth_score: 9
novelty_score: 8
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key dates for moving agents off GPT-4.1 and the new model
  events:
    - when: Winter '27
      label: Agent Script features reach production
    - when: March 2027
      label: OpenAI retires GPT-4.1, so plan the move
image: https://d259t2jj6zp7qm.cloudfront.net/images/20261215065510/DoubleHeadshot-9-e1797346526535.png?w=1000
figure_image: /figures/2026-12-16/03-sf-developers-what-s-new-in-agent-script-for-winter-27.png
---

Winter '27 gives Agent Script developers more control over agents in production. Subagents named after the built-in safety classifications (Reverse_Engineering, Prompt_Injection, Inappropriate_Content) let you redefine what those classifications match, using the subagent description as the rule. The post advises naming subagents sensibly, writing descriptions as explicit rules with exclusions, retesting after each change, and noting that custom refusal wording requires contacting Salesforce Customer Support.

An action can now target a retriever directly with retriever://, without a Prompt Template. The retriever can come from Data 360 or from an Agentforce Data Library, which can be built from your own files with Salesforce CLI commands. Option A lets the LLM decide when to search, which costs an extra LLM call per turn, while Option B always searches in before_reasoning and passes the passages to the instructions. The validate command does not check that a retriever exists, so a wrong name only fails when a preview session starts.

Connection instructions and render rules let you set tone, length and output format per channel, and the reserved json format sends raw action output to a messaging client. Adaptive language mode, now generally available, lets the agent reply in the language of each message, though voice channels need a fixed default locale and mid-conversation switches need an explicit instruction. Models can be set at agent, subagent and background process level through model_config and processors blocks, with a warning that a bad groundedness setting can break every turn.

The post closes by recommending live previews with sf agent preview start and trace reading, and by showing how to compile the agent to JSON with the open-source @Salesforce/agents library to confirm conditions, render rules and models.
