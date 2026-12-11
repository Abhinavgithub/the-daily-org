---
title: Writing Apex triggers that stay safe when handling 200 records at once
original_title: "Salesforce Apex Triggers: The Patterns That Keep Your Code Bulk-Safe"
url: https://dev.to/rohanmehta/salesforce-apex-triggers-the-patterns-that-keep-your-code-bulk-safe-4eg7
source: dev.to
source_type: community
date: 2026-12-07
section: apex-and-platform
personas:
  - developer
  - architect
tags:
  - apex-triggers
  - bulkification
  - governor-limits
  - soql
  - trigger-testing
authors:
  - Rohan Mehta
why_read: "You will learn the core bulkification rules for Apex triggers: one trigger per object, collecting IDs before a single query, handling every trigger context, and testing with 200-record batches. These are the habits that stop triggers failing under Data Loader or mass updates."
interest_score: 6
depth_score: 6
novelty_score: 3
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Bulk-safe trigger pattern in the order the article recommends
  steps:
    - One trigger per object
    - Delegate logic to a handler class
    - Collect IDs in the loop
    - Query once and store in a map
    - Run one DML after the loop
    - Test with 200 records
held_from: 2026-12-04
also:
  - title: "One Trigger Per Object: A Bulk-Safe Apex Handler Pattern"
    url: https://dev.to/prince_6a5fbc059971cef8c8/one-trigger-per-object-a-bulk-safe-apex-handler-pattern-2bi5
    source: dev.to
---

Triggers often work with one test record and then fail in production because Salesforce runs them against batches of records. The article treats bulkification as the basic requirement for any trigger rather than an advanced topic. It recommends one trigger per object, which hands the logic to a handler class so the execution order is predictable and the code can be tested and reused.

The central mistake it covers is running a SOQL query or DML statement inside a loop, which can exhaust the governor limit of one hundred queries. The fix is to collect record IDs first, run one query outside the loop into a map, and perform a single DML statement after the loop. The article includes an Apex example of this pattern.

It also explains that a trigger fires on insert, update, delete and undelete, and on before and after events, and that a handler should check each context explicitly. Data Loader sends records in batches of up to 200, so a trigger that handles only one context can silently do nothing during bulk loads. Before triggers suit validating or changing records in flight, and after triggers suit updating related records.

Finally, the piece notes that triggers share execution order with Validation Rules, Flows and other automation, so testing should include the automations already active in the org. Every trigger test should insert 200 records in one DML statement and assert the results.
