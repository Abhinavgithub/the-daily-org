---
title: Tooling and context matter more than the model for AI-assisted Salesforce work
original_title: Stop Chasing the Best AI Model for Salesforce
url: https://www.salesforceben.com/stop-chasing-the-best-ai-model-for-salesforce/
source: Salesforce Ben
source_type: community
date: 2026-12-18
section: agentforce-and-ai
personas:
  - developer
  - admin
  - architect
tags:
  - ai-agents
  - claude-code
  - salesforce-development-plugin
  - salesforce-skills-library
  - agent-harness
  - custom-instructions
authors:
  - Tom M
why_read: You will learn why the agent harness, meaning its tools and context, usually matters more than which model you choose for Salesforce development. You will also see which first-party Salesforce tools and instruction files to set up.
interest_score: 6
depth_score: 6
novelty_score: 5
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: The same model performs differently depending on the harness it runs in
  left:
    heading: Model alone
    points:
      - Claude Opus 4.5 direct
      - 45.9% of SWE-bench Pro solved
  right:
    heading: Model in Claude Code
    points:
      - Same Claude Opus 4.5 model
      - 55.4% of SWE-bench Pro solved
held_from: 2026-12-15
---

The author argues that the question of which AI model is best for Salesforce is the wrong one. In his experience the harness, the software layer that gives a model tools to take action, drives most of the improvement in performance. He cites a SWE-bench Pro result in which the same Claude Opus 4.5 model solved 45.9% of problems on its own but 55.4% through Claude Code, and a report of around 20% gains from choosing a harness.

He says Salesforce is a particularly demanding case because of its governor limits, architectural guidance, and org-specific naming and design standards, and because the platform changes so quickly that general-purpose models trained on dated data fall behind. Salesforce's first-party Salesforce Development Plugin and Salesforce Skills Library are presented as the main way to close that gap, connecting the agent to the Salesforce CLI, Salesforce-hosted MCP servers and current guidance.

Context is the second lever. He contrasts a vague request for a Lightning Web Component with a detailed one that names the object, fields, columns, paging behaviour and access rules, and recommends markdown instruction files at agent or project level to capture naming conventions and deployment standards without overloading the agent. He concedes the model still matters for complex, real-world tasks, citing the APEX-SWE benchmark where Claude Opus 4.6 outperformed Opus 4.5. His starting setup is to choose a client, install the plugin, authenticate the orgs, write a guidance file, and keep refining it as the platform and tools change.
