---
title: Refactoring legacy Apex and Flows so Agentforce can call them reliably
original_title: Preparing Legacy Apex & Flows for Agentic Workflows
url: https://dev.to/aninag/preparing-legacy-apex-flows-for-agentic-workflows-5ed8
source: dev.to
source_type: community
date: 2026-12-16
section: agentforce-and-ai
personas:
  - developer
  - architect
tags:
  - agentforce
  - invocable-method
  - apex
  - flow-refactoring
  - with-user-mode
authors:
  - AninditaSFCode
why_read: You will learn why legacy UI-coupled Apex and Flows fail under agent orchestration, and the concrete changes that make them safe to expose as agent actions. It includes a worked refactor of an @InvocableMethod and a testing checklist.
interest_score: 7
depth_score: 8
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Refactoring steps that turn legacy automation into agent-ready actions
  steps:
    - Decouple logic from UI screens
    - Tighten WITH USER_MODE boundaries
    - Write clear invocable contracts
    - Add fault paths and single-purpose subflows
---

Many teams find that the language model works in Agentforce but the agent fails to complete real business tasks, because the underlying Apex and Flows were built for humans clicking buttons on record pages. The article identifies four failure modes: UI-coupled logic such as @AuraEnabled methods and Screen elements that halt headless execution, vague invocable labels and undocumented inputs, non-bulkified or side-effect-heavy DML that is unsafe to retry, and helper classes without sharing that expose records.

The author sets out five rules for agent-ready Apex. Write descriptions aimed at the LLM planner, declare with sharing and run queries and DML WITH USER_MODE, define explicit no-argument constructors on wrapper classes, return concise structured output with clear empty-state messages instead of raw SObject lists, and keep actions bulk-safe and idempotent. A before-and-after example turns a legacy helper that returns raw Cases into a public with sharing invocable action that maps results by email, caps the summary length and reports zero matches in words.

For Flows, the checklist is to convert Screen Flows into headless Autolaunched subflows, route every fault connector to an output variable so the agent gets a readable reason rather than an opaque error, and keep each subflow single-purpose. The testing section recommends covering blank and malformed inputs, asserting that bulk lists keep their size and order, and running tests under a restricted persona with System.runAs().
