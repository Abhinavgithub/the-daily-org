---
title: How High Scale Flow's Time Queue raised message throughput from 1M to 15M per hour
original_title: "From 1M to 15M: How High Scale Flow and the Time Queue Re-Architected Enterprise Queuing"
url: https://www.salesforce.com/blog/from-1m-to-15m-how-high-scale-flow-and-the-time-queue-re-architected-enterprise-queuing/
source: Salesforce Blog
source_type: official
date: 2026-12-13
section: architecture
personas:
  - architect
  - developer
tags:
  - high-scale-flow
  - time-queue
  - message-queuing
  - back-pressure
  - idempotency
  - marketing-cloud-next
authors:
  - Qingsong Yao
why_read: You will learn how the Time Queue differs from standard queues, and how its back-pressure, fairness, retry and deduplication mechanisms let one engine handle enterprise message volumes. Most of this is about internal platform design, so the practical lessons are general rather than things you can configure.
interest_score: 6
depth_score: 7
novelty_score: 7
utility_score: 5
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: The Time Queue differs from a standard queue in how it handles delayed work and back-pressure
  left:
    heading: Standard queue
    points:
      - Pull-based consumers
      - Delay typically limited to 15 minutes
      - Fails or blocks under load
  right:
    heading: E360 Time Queue
    points:
      - Push-based, calls consumers
      - Future-dated scheduling, such as a week out
      - Moves work into the future under back-pressure
held_from: 2026-12-10
---

Salesforce engineers describe how High Scale Flow and the E360 Time Queue became the single engine for enterprise message rendering. The redesign removed intermediate API inbound services, standalone SQS queues and dispatcher services, so message ordering is handled in one place. High Scale Flow runs off-core as a Java application on a Kubernetes cluster and is the orchestration engine for Marketing Cloud Next.

Unlike pull-based standard queues, the Time Queue is push-based and supports future-dated scheduling, bulkification, non-blocking processing and rate-limiting. It responds to back-pressure from downstream services by moving work into the future rather than failing. Throughput first stalled at about 1 million messages per hour until the team moved early data binding into High Scale Flow, which gave roughly a tenfold boost to 10 million. Caching for consent checks, thread pool tuning and service mesh changes then carried it to a sustained 15 million per hour.

For traffic control, tenant limits act as both an hourly rate and a hard concurrency cap, evaluated every 10 seconds, with a 25% excess buffer for short bursts. An in-memory scheduler enforces inter-tenant fairness so one job cannot starve another pod, and intra-tenant fairness divides workers evenly among message groups. Delivery is at-least-once, with a RequestId used as an idempotency key, and consumers answer through Ack and Nack APIs, with Nack carrying an error code and a RetryDate. When a group's error rate exceeds 2.5%, its concurrency is lowered, then raised again as the rate recovers. A RealTime tier bypasses the queue for urgent requests, backed by a database entry that redelivers after 5 minutes if a pod crashes.
