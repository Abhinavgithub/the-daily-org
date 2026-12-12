---
title: Deciding whether to renovate, rebuild or re-platform a Salesforce org
original_title: "Salesforce Technical Debt: Renovate, Rebuild, or Re-Platform? A Decision Guide"
url: https://www.salesforceben.com/salesforce-technical-debt-renovate-rebuild-or-re-platform-a-decision-guide/
source: Salesforce Ben
source_type: community
date: 2026-12-12
section: architecture
personas:
  - architect
  - admin
tags:
  - technical-debt
  - org-intelligence
  - re-platforming
  - org-maintenance
  - architecture-decisions
authors:
  - Tom M
why_read: You will learn how to tell intentional from accumulated technical debt, the questions to ask about an org's legacy automation, and when renovation beats a fresh org. The piece also covers documenting debt so it can be funded.
interest_score: 6
depth_score: 5
novelty_score: 3
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: A decision path for choosing how to deal with accumulated org debt
  steps:
    - Document the debt and its business owner
    - Check whether the legacy processes still fit
    - Renovate the areas that block business value
    - Re-platform only when debt is extreme
image: https://www.salesforceben.com/wp-content/uploads/2026/12/Decision-tree-blog-graphic.webp
held_from: 2026-12-09
---

The article argues that technical debt in a Salesforce org is not always a failure. Some of it is taken on deliberately as a trade-off for faster delivery, and the real problem is long-term debt that builds up unnoticed until changes take days instead of hours. It frames debt as a symptom of drift between business priorities and the technical solutions meant to support them, and offers a set of questions to audit an org: which features are used, which automations overlap, which integrations depend on legacy components, and which behaviours are undocumented.

The author warns that analysis paralysis and competing demands for delivery keep debt at the bottom of the backlog. To address it, each item should be documented with what it is, why it exists, what it impacts, its business owner, the risk of leaving it, the cost to fix it, and a decision to fix, defer or accept. Legacy is not automatically a problem, and the author recommends renovation as continuous maintenance focused on areas where complexity blocks business value.

Re-platforming, meaning a new org with a lift-and-shift of data, is presented as a serious step that only makes sense when debt is extreme. The author cautions that a new org does not remove legacy baggage unless the team works out what to migrate and what to leave behind, and suggests asking whether a vendor pushing re-platforming has a commercial motive. The article also covers the role of AI-driven org intelligence in mapping dependencies and generating documentation, while advising that its output be checked against the org and stakeholder interviews. It closes by suggesting that framing debt work as an investment that unlocks capabilities, rather than a cleanup, is more likely to win executive sponsorship.
