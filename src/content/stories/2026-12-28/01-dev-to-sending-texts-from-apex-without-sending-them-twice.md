---
title: Sending texts from Apex without sending them twice
original_title: Sending Texts From Apex Without Sending Them Twice
url: https://dev.to/prince_6a5fbc059971cef8c8/sending-texts-from-apex-without-sending-them-twice-39nc
source: dev.to
source_type: community
date: 2026-12-28
section: apex-and-platform
personas:
  - developer
  - architect
tags:
  - apex
  - callouts
  - queueable
  - named-credentials
  - idempotency
authors:
  - Prince
why_read: You will learn a queue-based pattern for outbound texts from Apex that respects callout limits and avoids duplicate sends. You will also see where the pattern still relies on the provider supporting idempotency keys.
interest_score: 6
depth_score: 7
novelty_score: 5
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How an appointment confirmation becomes a text without duplicates
  steps:
    - Trigger writes a Text_Request__c row
    - Unique Dedupe_Key__c blocks repeats
    - Queueable sends ten rows per job
    - Response sets Sent, Queued, Failed or Unknown
    - Sweeper retries stale Queued rows
---

The author starts from the problem of sending a confirmation text when an appointment is confirmed, and the risks of bulk updates, provider timeouts and duplicate messages. The core constraints are that a callout cannot follow pending DML in the same transaction, a transaction allows at most 100 callouts, and the total callout timeout is 120 seconds with a default of 10 seconds per callout.

The design has several steps. A trigger only writes a Text_Request__c row, with a unique Dedupe_Key__c so that repeated confirmations for the same appointment time fail harmlessly. A helper class saves those rows with partial success allowed, then enqueues a sender job if the org has room for another Queueable job. A Queueable sends ten rows at a time, makes all callouts before any DML, and maps responses to statuses: 2xx becomes Sent, 429 or 5xx stays Queued for retry, other 4xx becomes Failed, and a timeout becomes Unknown because the message may already have gone out.

A Transaction Finalizer re-enqueues the sender when an unhandled exception occurs, since try/catch cannot catch every error. The author warns that a rolled-back status update could cause duplicate sends unless the provider supports an Idempotency-Key header, in which case chunk size should drop to one. A scheduled sweeper then retries stale Queued rows up to an attempt limit, rechecking consent and whether the message is still timely. The post closes with test cases to write and a note on whether to build or buy when replies, opt-outs and receipts are also needed.
