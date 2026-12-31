---
title: How Salesforce built EngOS to orchestrate Claude across 3,000 developers
original_title: "Claude Beyond Code Generation: Architecting Autonomous Engineering at Scale"
url: https://engineering.salesforce.com/claude-beyond-code-generation-architecting-autonomous-engineering-at-scale/
source: Salesforce Engineering
source_type: official
date: 2026-12-31
section: architecture
personas:
  - architect
  - developer
tags:
  - claude
  - autonomous-engineering
  - event-driven-architecture
  - gus
  - engos
  - ci-pipelines
authors:
  - Billy Ma
why_read: You will learn how Salesforce structured a Claude orchestration layer over many codebases, using GUS as the state machine and an event-driven design across about 30 systems. You will also see why CI capacity, not code generation, is the likely next bottleneck.
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How EngOS turns a GUS work item into a finished pull request
  steps:
    - Work item event raised in GUS
    - Fields set user, skills, codebase, workflow
    - EngOS runs the matching workflow with Claude
    - Subsystems exchange ticket ID, type and status
    - Pull request generated for human validation
image: https://engineering.salesforce.com/wp-content/uploads/2026/12/image-a4e35fb6.png?w=1024
---

Salesforce Principal Architect Billy Ma describes EngOS, the Engineering OS framework that orchestrates Claude to turn specifications into production-quality software for about 3,000 developers across several clouds. The team delivered a first version in roughly two weeks, after evaluating existing AI skills and mapping common engineering activities. Preliminary results showed automatic pull request generation for 56% of work items, with human validation, and some teams reported up to 5x productivity gains.

To handle more than 3,000 independently developed skills, the team organized EngOS around jobs to be done such as feature development, bug fixes and investigations. A cloud segment's 72 workflows were consolidated into nine. Three integration mechanisms let skills cooperate: long-running skills run through subagents, self-context-management skills use context hooks, and routing logic is kept separate from skill execution and reverified whenever mappings change. Skills are reviewed weekly.

Rather than building another IDE, the team wrapped Claude in a lightweight layer using repository-level delegation, persistent configuration that survives releases, and lazy context loading. Deterministic execution comes from GUS, the internal work-item tracker, whose fields map to behaviour: assignee sets the user, team sets skills and codebase, status selects tickets, and record type selects the workflow. Subsystems share event payloads of ticket ID, ticket type and status, use deterministic APIs rather than agents for lookups, and make only synchronous calls.

The article closes on infrastructure. CI runs take roughly four to 32 hours, and virtual workspace capacity limits parallel changes, so faster code generation alone will not raise overall throughput.
