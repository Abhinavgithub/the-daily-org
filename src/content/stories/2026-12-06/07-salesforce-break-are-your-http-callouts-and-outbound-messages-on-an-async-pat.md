---
title: Run Flow callouts and outbound messages on the asynchronous path
original_title: Are Your HTTP Callouts and Outbound Messages on an Async Path?
url: https://salesforcebreak.com/2026/12/03/http-callouts-async-flow/
source: Salesforce Break
source_type: community
date: 2026-12-06
section: flow-and-admin
personas:
  - admin
  - developer
tags:
  - record-triggered-flow
  - run-asynchronously-path
  - http-callout
  - outbound-message
  - schedule-triggered-flow
  - uncommitted-work
authors:
  - Andy Engin Utkan
why_read: You will learn why Salesforce blocks callouts during uncommitted work, how to build the Run Asynchronously path for an ERP sync and a middleware notification, and how Wait elements handle schedule-triggered Flows. You also get the error-handling and fault-path rules to apply before release.
interest_score: 7
depth_score: 8
novelty_score: 4
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The order in which a Record-Triggered Flow commits and calls out
  steps:
    - Record saved and committed
    - Run Asynchronously path starts
    - Assignment maps record fields
    - HTTP Callout action runs
    - Decision checks response code
    - Update Records writes order number
  icons:
    - database
    - flow
    - gear
    - plug
    - check
    - doc
image: https://i0.wp.com/salesforcebreak.com/wp-content/uploads/2026/12/Are-Your-HTTP-Callouts-and-Outbound-Messages-on-an-Async-Path_.png?fit=1200%2C627&ssl=1
held_from: 2026-12-04
---

Salesforce requires HTTP callouts in Record-Triggered Flows to run on the Run Asynchronously path, after the triggering record has been committed. Outbound messages belong on the same path, though Salesforce queues and delivers them in the background. Schedule-triggered Flows have no async path, so a Wait element is used to commit the transaction before a callout.

The rule protects against three problems: data sent to an external system for a save that later rolls back, slow saves that hold up users and data loads, and longer record locks that raise the risk of UNABLE_TO_LOCK_ROW errors. The async path runs in its own transaction after commit, much like an @future method. Flow Builder flags HTTP Callout actions placed on the immediate path.

The post walks through three builds. The first sends Closed Won Opportunities to an ERP and writes the returned order number back, with the entry condition set to run only when a record is updated to meet the condition so the write-back does not re-trigger the Flow. The second sends high-priority escalated Cases to middleware through an outbound message, limited to the fields the ticket needs, and monitored under View Message Delivery Status. The third runs a nightly credit check from a schedule-triggered Flow, using a Wait element before the callout.

Order matters inside a transaction: a callout may follow DML but not precede it, and repeated callouts inside loops should be batched. Fault paths matter because a failed callout on the async path leaves no visible error, so the author recommends logging to a Custom Object and notifying an owner. The post closes with a checklist for integration Flows.
