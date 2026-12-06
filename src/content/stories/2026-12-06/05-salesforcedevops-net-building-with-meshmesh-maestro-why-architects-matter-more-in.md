---
title: Reviewing a MeshMesh maestro design shows where architects still add value
original_title: "Building With MeshMesh Maestro: Why Architects Matter More in the Agentic Era"
url: https://salesforcedevops.net/index.php/2026/12/02/salesforce-meshmesh-maestro/
source: SalesforceDevOps.net
source_type: community
date: 2026-12-06
section: agentforce-and-ai
personas:
  - architect
  - developer
tags:
  - meshmesh-maestro
  - data-360
  - agentic-orchestration
  - contact-point
  - solution-architecture
authors:
  - Mehmet Gökmen Orun
why_read: The reader learns how a practitioner tested MeshMesh's Data 360 contact-point design, where the agent's recommendation fell short, and why profiling the data and questioning recipes still falls to the architect.
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: The agent's first design against the questions the author raised about it
  left:
    heading: Initial recommendation
    points:
      - Predefined Sales bundle proposed
      - Relied on primary contact fields
      - Contact data not profiled first
      - Alternate contact points not weighed
  right:
    heading: Questions the author asked
    points:
      - What about Contacts with only personal email?
      - Are alternate phone numbers covered?
      - Why this key qualifier?
      - Bundle or selective objects and fields?
  icons:
    - doc
    - search
image: https://salesforcedevops.net/wp-content/uploads/2026/12/image-3-1024x611.png
held_from: 2026-12-03
---

The author attended a Salesforce training session on MeshMesh and Fin, working with three agents on Data 360, Salesforce Knowledge and Fin at once. While one agent configured work, the author reviewed plans, challenged recommendations and tested assumptions. The agent produced three Data 360 batch transforms that unpivot Contact email addresses, phone numbers and physical addresses into contact-point records, along with a reusable Python generator and validation queries. The time savings it estimated are the vendor agent's own figures, and the author notes that most of the saving was implementation effort rather than architecture work.

The author then examined the contact-point design, which matters for identity resolution, segmentation and activation. The initial recommendation used a predefined Sales bundle and relied on primary fields. When asked to assess its own design on correctness, completeness, clarity and cost-effectiveness, the agent admitted it had misunderstood a key qualifier, conflicted with the intended contact-point design and had not profiled the Contact data. Its later analysis suggested that relying on primary fields could exclude 96 Contacts from email output and 134 from phone output, though these are not necessarily distinct individuals.

The author argues that recipes are useful accelerators but remain starting points, and that judging when their assumptions hold is still an architectural responsibility. The piece is the first of three parts, and it closes by noting that reinvesting saved implementation time in design quality may create more value than delivering the original design faster.
