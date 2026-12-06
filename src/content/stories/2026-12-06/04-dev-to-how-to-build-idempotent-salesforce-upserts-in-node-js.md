---
title: Making Salesforce upserts idempotent from a Node.js worker
original_title: How to Build Idempotent Salesforce Upserts in Node.js
url: https://dev.to/sanya_mittal_a509a2c50a2d/how-to-build-idempotent-salesforce-upserts-in-nodejs-3kn1
source: dev.to
source_type: community
date: 2026-12-06
section: integration
personas:
  - developer
  - architect
tags:
  - upsert
  - external-id
  - rest-api
  - idempotency
  - node-js
  - api-limits
authors:
  - Sanya Mittal
why_read: You will learn how to add a unique external ID field and use a PATCH upsert so retried writes update rather than duplicate records. You will also see which errors are safe to retry and why quota errors should not be.
interest_score: 7
depth_score: 7
novelty_score: 4
utility_score: 8
model: anthropic/claude-haiku-5.5
held_from: 2026-12-03
figure:
  kind: steps
  caption: The three setup requirements for retry-safe Salesforce writes, in order
  steps:
    - Create unique external ID field
    - Store stable source system key
    - Retry only safe errors
---

Webhook consumers and queue workers that retry on failure can write the same invoice to Salesforce twice, leaving duplicate Opportunities that inflate pipeline and revenue. The article's remedy is to stop inserting and instead upsert against an external ID, so that a repeated write produces the same final state.

The setup needs three things: a unique external ID field, a stable key from the source system, and a policy that retries only safe errors. The author adds a Text(40) field named Billing_Ref__c on Opportunity, ticking both External ID and Unique so the database rejects duplicates even when workers race. The article also notes that retries consume quota, because the daily API allocation applies to the whole org, and calls past it fail with HTTP 403 and REQUEST_LIMIT_EXCEEDED.

The Node.js client sends a PATCH to the external ID path, which creates the record if the key is new and updates it if not. The key sits in the URL rather than the body, and the function returns 201 for created or 204 for updated. Retries are limited to errors that clear on their own, such as UNABLE_TO_LOCK_ROW, SERVER_UNAVAILABLE, server errors and network failures, with exponential backoff and jitter. Quota errors are excluded because they will not clear in seconds.

The article closes with trade-offs: query-then-insert adds a call and a race window, while sObject Collections handle up to 200 records per call but require reading per-record results. A short FAQ covers insert versus upsert, the 200-record limit, Bulk API 2.0 for larger loads, and the causes of UNABLE_TO_LOCK_ROW.
