---
title: Overriding Agentforce safety classifications with named Agent Script subagents
original_title: "Salesforce Agentforce Safety Classifications: Override Guide"
url: https://www.infallibletechie.com/2026/11/salesforce-agentforce-safety-classifications-override-guide.html
source: InfallibleTechie
source_type: community
date: 2026-12-01
section: agentforce-and-ai
personas:
  - developer
  - admin
  - architect
tags:
  - agentforce
  - agent-script
  - safety-classifications
  - subagents
  - prompt-injection
authors:
  - Magulan Duraipandian
why_read: You will learn how Agentforce screens messages before the LLM runs, how repeated violations escalate, and how to override a built-in safety classification by naming a subagent exactly as the classification. The article also gives a full sample script and test utterances.
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How Agentforce handles a user message against safety classifications
  steps:
    - User sends a message
    - Safety classification matched?
    - Turn halted, refusal returned
    - Third violation escalates to rep
    - "Clearly safe: business subagent runs"
figure_image: /figures/2026-12-01/01-infallibletechie-salesforce-agentforce-safety-classifications-override-guide.png
---

Agentforce checks every user message against built-in safety classifications before the agent's reasoning runs. If a message matches, the agent halts the turn and returns a refusal without calling the downstream LLM, so unsafe input never reaches your logic. A counter tracks violations within a session, and on the third the turn escalates to a human rep, but only if an escalation path is configured.

To change a classification's behavior, you add a subagent whose name exactly matches the classification, such as Prompt_Injection, and give it a description that governs when it applies. The name ties the override to the classification, while the description tells the agent both when to use the subagent and when not to. The article's sample Employee Agent overrides three classifications this way and routes safe requests to an Event_Management subagent, with the router instructed to check safety subagents first.

Each safety subagent in the sample pairs a "use for" description with a "Do NOT use for" list of ordinary business phrases to reduce false positives, and carries reasoning instructions that set a polite, non-echoing refusal tone. The Event_Management action is gated with an available-when condition on currentRecordId, with a fallback asking the user to navigate to a record. The article closes with test utterances for each override and best practices such as configuring an escalation path and routing distress cases to HR or a manager.
