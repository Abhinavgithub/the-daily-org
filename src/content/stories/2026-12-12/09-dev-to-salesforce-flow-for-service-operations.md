---
title: Building Case intake in Flow with fault paths and tests
original_title: Salesforce Flow for Service Operations
url: https://dev.to/ethan_mercer_eb399fbdfba9/salesforce-flow-for-service-operations-139e
source: dev.to
source_type: community
date: 2026-12-12
section: flow-and-admin
personas:
  - admin
  - architect
  - developer
tags:
  - salesforce-flow
  - record-triggered-flow
  - fault-path
  - entitlement
  - workflow-rules-migration
  - flow-testing
authors:
  - Ethan Mercer
why_read: You will know how to replace Workflow Rules and Process Builder on Case with a Record-Triggered Flow, how fault paths change rollback behaviour, and how to test and stage the change. The article covers the build, error handling, Test Mode and a rollout plan.
interest_score: 7
depth_score: 8
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The migration runs in seven gated steps, from inventory to deactivating the old process
  steps:
    - Inventory active rules and processes on Case
    - Write the flow contract
    - Build in the sandbox
    - Run Test Mode scenarios
    - Deploy and activate in a low-traffic window
    - Observe for 2 weeks
    - Deactivate the old process
  icons:
    - search
    - doc
    - code
    - test
    - rocket
    - clock
    - check
held_from: 2026-12-10
---

The article argues that new service automation should be built in Flow, since Workflow Rules and Process Builder no longer receive support after December 31, 2025, although active rules keep running. It maps common service events to flow types, from Record-Triggered Flows on Case to schedule-triggered, Platform Event, screen, autolaunched and Omni-Channel flows, and explains that Omni-Channel routing is a separate mechanism.

The core build is one after-save Record-Triggered Flow on Case. It looks up an active Entitlement, sets EntitlementId and OwnerId, routes cases needing review, and holds refunds above a threshold in Awaiting Approval. Every database and action element sends its fault connector to a single Log Error subflow that writes to a Custom Object log and notifies the queue owner, without a fault path on the logger itself.

The article explains rollback behaviour: a fault path lets the triggering change save, a Custom Error restores all-or-nothing behaviour, and exceeding a per-transaction governor limit rolls back the whole transaction regardless. It recommends Test Mode scenarios with assertions for every branch, using a Sandbox-only failure condition to reach the fault path, and a staged rollout from inventory through observation, with the old process deactivated last.
