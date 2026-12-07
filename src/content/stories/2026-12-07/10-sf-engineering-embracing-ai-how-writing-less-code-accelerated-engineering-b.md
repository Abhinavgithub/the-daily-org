---
title: How Agentforce Voice used AI coding agents to cut deployment and investigation time
original_title: "Embracing AI: How Writing Less Code Accelerated Engineering by 10x"
url: https://engineering.salesforce.com/embracing-ai-how-writing-less-code-accelerated-engineering-by-10x/
source: Salesforce Engineering
source_type: official
date: 2026-12-07
section: agentforce-and-ai
personas:
  - developer
  - architect
tags:
  - agentforce-voice
  - ai-assisted-development
  - agent-script
  - headless-apis
  - test-automation
authors:
  - Joe Chrzanowski
why_read: You will learn how the Agentforce Voice team used AI agents for configuration generation, simulated voice testing and issue investigation, and what results and limits they report. It is a practical account of an engineering workflow rather than a product pitch.
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Agentforce Voice deployment and customer milestones as reported in the article
  events:
    - when: June 2026
      label: Fewer than 10 customers live
    - when: Not dated
      label: Deployment cycles cut from months to weeks
    - when: Not dated
      label: Live customers grow past 130
  icons:
    - warning
    - rocket
    - people
image: https://engineering.salesforce.com/wp-content/uploads/2026/12/Embracing-AI-How-Writing-Less-Code-Accelerated-Engineering-by-10x-1.png?w=1024
held_from: 2026-12-04
---

The Agentforce Voice team struggled to get voice agents into production. Customer configurations grew to tens of thousands of lines with conflicting instructions, and voice-specific problems such as timing, speech quality and interruptions were not caught by transcript-based testing. Deployment cycles ran for five or six months, and by June 2026 fewer than 10 customers were live.

The team added AI-driven voice testing, using agents that place simulated calls, introduce interruptions and measure silence between responses. Forward-deployed engineers built reusable AI skills that connect Claude to Salesforce's headless APIs and generate Agent Script from customer requirements, with platform engineers reviewing the output and feeding improvements back into those skills. The article reports that customers grew confident as automated test success approached 95%, though it presents that figure as an observed pattern rather than a quality gate.

Internally, the team applies a test-first workflow in which agents investigate logs, write failing tests, implement fixes and run an initial review before human approval. The article reports roughly a 10x speed-up on certain investigations, and says multilingual normalizer work and model onboarding dropped from about a month to around two days of coding. Live customers rose from fewer than 10 to more than 130. The authors stress that humans still initiate tests, interpret results and approve deployments.
