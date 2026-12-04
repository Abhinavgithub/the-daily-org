---
title: Salesforce gives AI agents their own identity, shared memory and a per-action meter
original_title: Salesforce Gives AI Agents an Identity, a Memory and a Meter
url: https://salesforcedevops.net/index.php/2026/12/03/salesforce-agent-identity-memory-pricing/
source: SalesforceDevOps.net
source_type: community
date: 2026-12-04
section: agentforce-and-ai
personas:
  - architect
  - developer
  - admin
tags:
  - agent-identity
  - agent-memory
  - agent-pricing
  - flex-credits
  - mcp-server
authors:
  - Vernon Keenan
why_read: You will learn how Agent Identity and Agent Memory work, the release dates for each piece, and how Salesforce will meter outside and enterprise agents through Flex Credits, including the rule that can turn one update into a ten-times-costlier action.
interest_score: 8
depth_score: 8
novelty_score: 8
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Standard and Advanced enterprise agent actions differ tenfold in Flex Credits
  left:
    heading: Standard action
    points:
      - One create, read, update or delete
      - One object
      - 2 Flex Credits per action
      - $0.01 per action
  right:
    heading: Advanced action
    points:
      - Work across several objects
      - Calls that trigger a Flow or Apex
      - 20 Flex Credits per action
      - $0.10 per action
image: https://salesforcedevops.net/wp-content/uploads/2026/12/02-agent-identity-before-after-scaled.png
---

Salesforce has launched Agent Identity and Agent Memory as part of what it calls trusted agent infrastructure for AI agents built on any platform. Agent Identity gives each agent its own login separate from the employee it works for, with Scoped Access defining what it can see and do. An agent acting for an employee never exceeds that employee's permissions, and its actions are logged separately. The general availability release is due Dec. 8, with premium governance and observability features expected on Jan. 21, 2027, and org-wide agents targeted for February.

Agent Memory is the new name for the Agent Context Engine shown at Dreamforce. Built on Data 360, it gives agents a shared, governed foundation of customer data, Salesforce metadata and documents, connecting to sources such as Snowflake and Databricks through Zero Copy. Its parts include Intelligent Context, Salesforce Catalog and Context Assembly, which selects authorized records and memories for a task. A knowledge graph underlies it, with GraphRAG expected in early 2027.

The pricing post splits agents into personal agents, which sign in as one employee and are free on most editions with a monthly allowance of agent actions per user, and enterprise agents, which act for the organization and are metered from the first action in Flex Credits. A Standard action, meaning one create, read, update or delete on one object, costs 2 Flex Credits ($0.01). An Advanced action, covering work across several objects or a call that triggers a Flow or Apex, costs 20 Flex Credits ($0.10). A simple update can count as Advanced if it fires an older Record-Triggered Flow or Apex trigger. Registration of every agent is mandatory, with existing personal agents to be registered by March 8, 2027. Nothing is billed yet, and metering starts only after at least 30 days' written notice.

The pricing has open questions. Predictability suffers because the same call can cost one cent or ten depending on a customer's automation. Customers might move logic out of Salesforce to save money, which would undercut governance. Always-on agents could exceed the allowances, and the post does not say how bulk queries are counted or when billing begins.
