---
title: Keeping Agentforce Conversations in the Current Subagent with reset_to_initial_node
original_title: Stop Unnecessary Agent Router Hops in Salesforce Agentforce with reset_to_initial_node
url: https://www.infallibletechie.com/2026/12/stop-unnecessary-agent-router-hops-in-salesforce-agentforce-with-reset_to_initial_node.html
source: InfallibleTechie
source_type: community
date: 2026-12-14
section: agentforce-and-ai
personas:
  - developer
  - admin
tags:
  - agentforce
  - agent-script
  - reset-to-initial-node
  - agent-router
  - subagent
  - apex-invocable-method
authors:
  - Magulan Duraipandian
why_read: "You will learn what reset_to_initial_node: False changes in Agent Script, when to use it, and how subagents hand control back to the Agent Router. The post includes a full working agent configuration and the Apex invocable actions it calls."
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Default routing against reset_to_initial_node set to False, per user turn
  left:
    heading: "reset_to_initial_node: True"
    points:
      - Each turn restarts at start_agent
      - Router re-evaluates intent every turn
      - Suited to unrelated topic jumps
  right:
    heading: "reset_to_initial_node: False"
    points:
      - Turn resumes in the active subagent
      - No extra routing hop
      - Subagents return to router on topic shift
held_from: 2026-12-11
---

By default, every user message in an Agentforce conversation restarts at the start_agent block, the Agent Router. That re-evaluates intent on each turn, which suits unrelated requests but adds routing hops, latency and context-switching during multi-turn work within one domain. Setting reset_to_initial_node to False in the Agent Script runtime configuration lets each new turn resume inside the subagent where the previous turn ended, skipping the router entirely.

The trade-off is that subagents must detect topic shifts themselves and transition back to the router when a request falls outside their scope. The author sets out the two modes in a table, with True suited to general-purpose agents and False to domain workflows such as querying records and asking follow-up questions. A three-turn example walks through an Account_Summary subagent answering follow-ups directly, then calling return_to_router so the Agent Router can send a scheduling request to an Event_Management subagent.

The post then gives a complete Employee Agent Script with the runtime setting, the router model and the two subagents, each with its own return_to_router transition. Two Apex invocable classes support it: AccountSummaryAction, which queries an Account with its open Cases, Opportunities and Contacts and returns JSON, and CreateDemoEventAction, which inserts a 30-minute Event using partial-success handling in Database.insert.
