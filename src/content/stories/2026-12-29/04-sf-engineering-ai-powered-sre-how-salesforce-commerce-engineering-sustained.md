---
title: How Salesforce Commerce Engineering uses AI agents for SRE during peak traffic
original_title: "AI-Powered SRE: How Salesforce Commerce Engineering Sustained 99.999% Availability Under Peak Traffic and Bot Attacks"
url: https://engineering.salesforce.com/ai-powered-sre-how-salesforce-commerce-engineering-sustained-99-999-availability-under-peak-traffic-and-bot-attacks/
source: Salesforce Engineering
source_type: official
date: 2026-12-29
section: devops
personas:
  - developer
  - architect
tags:
  - sre
  - incident-response
  - bot-mitigation
  - root-cause-analysis
  - commerce-cloud
  - ai-agents
authors:
  - Shailesh Kumar
why_read: You will see how Commerce Engineering split bot detection from mitigation authority, how its agents ground root cause analysis in telemetry and a dependency graph, and what its accuracy evaluation found. The piece is a practitioner account of an internal system, not a product announcement.
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 5
model: anthropic/claude-haiku-5.5
image: https://engineering.salesforce.com/wp-content/uploads/2026/12/image-c9b560e4.png?w=1024
figure:
  kind: steps
  caption: How Odin moves a proposed firewall rule from observation to enforcement
  steps:
    - Run rule in log-only mode for five minutes
    - Sign-off from Performance, Edge and Support
    - Change record with backout plan and approval
    - Enforce rule and verify live configuration
    - On-call engineers monitor results for an hour
  icons:
    - search
    - people
    - doc
    - shield
    - clock
---

Salesforce Commerce Engineering, led by Shailesh Kumar, describes how it kept storefronts available through Cyber Week, a holiday period that generated $5.8 billion in gross merchandise value, while defending against malicious bots. The team built two AI agents: Gauntlet, which identifies automated traffic and recommends targeted protections, and Warden, which investigates production failures, identifies affected customers, and routes findings to the right engineers. The stated aim is to turn manual investigative routines into reusable agent skills so engineers spend less time gathering context.

To separate bot attacks from legitimate promotions, the team compares requests, sessions and orders against the previous 24 hours and the same period one week earlier. Rising requests without rising orders suggest bots or checkout failures, while rising sessions with orders suggest real demand. Cloudflare traffic across customer domains is analysed by requested pages and APIs, timing, response codes and workload to tell scraping from denial-of-service patterns.

Gauntlet can propose web application firewall rules but cannot change production itself. An orchestration service called Odin runs a proposed rule in log-only mode for five minutes, requires sign-off from three specialists in Performance Engineering, Edge and Support, and requires a change record with a backout plan and separate managerial approval before enforcement and monitoring. A separate path activates pre-approved protections automatically when storefront availability is threatened; the first such block stopped roughly 15 million requests during a scraping attack before Cyber Week.

For root cause analysis across 1,300 customer environments, the team built four components: a Git-based domain knowledge graph, investigation routing, reusable investigation skills and custom Model Context Protocol connectors to logs, metrics, traces and code. Warden used this to find eight customers affected by a noisy-neighbour problem that had not triggered alerts.

The team reports accuracy separately from speed. During Cyber Week an agent flagged likely bot activity within 3 minutes 25 seconds of an alert and produced a detailed report after 18 minutes 14 seconds. Scored against independent evidence, recommendations reached 84.1 out of 100 across 38 cases and incident causation 64.5 out of 100 across 55 cases. The authors say the gap reflects the agents identifying the affected component more reliably than the full causal chain.
