---
title: Four kinds of technical debt that Agentforce agents turn into risk
original_title: "Technical Debt Is Now an AI Agent Risk: 4 Places Your Salesforce Org Leaks It"
url: https://dev.to/ashapurasoftechinc/technical-debt-is-now-an-ai-agent-risk-4-places-your-salesforce-org-leaks-it-1nf6
source: dev.to
source_type: community
date: 2026-12-07
section: agentforce-and-ai
personas:
  - admin
  - architect
  - developer
tags:
  - agentforce
  - technical-debt
  - permission-sets
  - least-privilege
  - agent-actions
  - flow-builder
authors: []
why_read: You will learn how four familiar Salesforce shortcuts (over-broad permissions, uncurated knowledge, vague naming and no post-launch process) become live risks once an AI agent acts on the org. You also get a short pre-launch checklist to run before exposing an agent.
interest_score: 6
depth_score: 6
novelty_score: 5
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Each familiar shortcut becomes a live risk once an agent acts on it
  left:
    heading: Before (human-facing)
    points:
      - Clumsy flow names
      - Broad profiles
      - Stale knowledge articles
      - One-time deployments
  right:
    heading: After (agent-facing)
    points:
      - Over-privileged agent user
      - Outdated retrieval input
      - Ambiguous topics and actions
      - No regression testing
  icons:
    - people
    - robot
image: https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fj7wsr75mdz5vlx49tpp7.png
held_from: 2026-12-04
---

The author argues that Salesforce technical debt matters more now that AI agents read and act on what an org contains. A human might work around a clumsy Flow name or a broad Profile, but an agent takes it at face value. Drawing on Salesforce's list of five pitfalls from more than 80 live Agentforce deployments, the author maps four of them onto older forms of debt. The mapping is the author's own interpretation, not Salesforce's wording.

The first is permission debt. Salesforce calls over-privileged agent users the most significant security risk it has seen, often caused by cloned admin Profiles, integration Profiles with Modify All Data, or an agent user sitting in the Role Hierarchy. The suggested fix is to build a new user and Profile from zero access, grant object and field permissions through Permission Sets, keep the agent out of the Role Hierarchy, and use targeted Sharing Rules. The second is content debt. Connecting a whole Knowledge base floods retrieval with outdated articles, which Salesforce links to hallucinations. Curating the Agentforce Data Library, setting identifying and content fields for Salesforce Knowledge, and testing retrieval with real questions are the remedies listed.

The third is naming debt, which the author calls the most developer-flavored problem. Vague Topic and action descriptions, and cryptic Flow parameter names such as input1, lead to misrouting and wrong actions. If two people would disagree about which Topic a request belongs to, the agent will too. The fourth is process debt: treating deployment as a one-time project, with no regression testing or monitoring. Suggested habits include Testing Center batch tests, conversation data in Event Logs, separate development, test and production versions, phased rollouts and regular review of Utterance Analysis.

The author adds a fifth area the source omits: Flow quality. Agent actions often call Flows, and a survey cited in the piece found only 57% of admins confident with Flow Builder. The post closes with a 30-minute pre-launch check covering agent user permissions, Knowledge article age, parameter names and post-launch monitoring ownership. The author notes that the pitfall list and survey data are not neutral benchmarks and recommends testing changes in a Sandbox first.
