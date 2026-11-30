---
title: Use a Custom Object and Screen Flow to find breaks before automating with AI
original_title: Before an AI Agent Automates a Salesforce Process, Let the Team Flag What Breaks
url: https://dev.to/juanma_garrido_1974/before-an-ai-agent-automates-a-salesforce-process-let-the-team-flag-what-breaks-2h1n
source: dev.to
source_type: community
date: 2026-11-30
section: flow-and-admin
personas:
  - admin
  - developer
  - architect
tags:
  - screen-flow
  - quick-action
  - custom-object
  - agentforce
  - process-discovery
authors:
  - Juan Manuel Garrido
why_read: You will learn how to build a Process_Issue__c object and Quick Action that let front-line staff log process breakdowns, and how to read the results before designing an AI agent. The approach is practical, though the core ideas are fairly simple.
interest_score: 6
depth_score: 6
novelty_score: 4
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Order of work before an agent project, as the author describes it
  steps:
    - Staff log breaks in Process_Issue__c
    - Group open reports by process and step
    - Remove workarounds a rule or flow can fix
    - Build an agent for what remains
    - Update status and tell reporters
---

The author argues that an AI agent built on a broken process will automate the breakage, and that the people who run a process hold the knowledge needed to find the breaks. He proposes a small Salesforce setup that lets them record problems from the record they are working on. The setup is a Custom Object, Process_Issue__c, with fields for the process, the step where it breaks, the workaround, a weekly frequency estimate, the related record Id and a status. It is set to Public Read Only so people can see and add to existing reports rather than filing duplicates.

The reporting side uses a Screen Flow with a recordId input variable, which Salesforce fills when the flow runs from a Quick Action on a record page. The flow shows one screen for process, step, workaround and times per week, creates a New issue record, and confirms who reviews reports and when. The Quick Action is added to Case, Order and Opportunity, and one flow can serve all three because the related record Id is stored as text.

Before any agent project, the author suggests grouping open reports by process and step and sorting by estimated weekly hits, with a summary report as an alternative for managers who do not write SOQL. Where a manual workaround can be removed with a Validation Rule, required field or Record-Triggered Flow, that fix should come first. Only the remaining work that needs reading, interpreting or customer conversation is a strong candidate for an agent. Instructions should be drawn from the logged workaround wording, and statuses should be updated so reporters hear back, which keeps them reporting.
