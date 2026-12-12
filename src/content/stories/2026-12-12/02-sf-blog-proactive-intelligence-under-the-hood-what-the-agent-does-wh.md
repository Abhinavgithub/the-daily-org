---
title: How Tableau Agent investigates a change and what to verify before acting
original_title: "Proactive Intelligence Under the Hood: What the Agent Does, What Guides Your Action"
url: https://www.salesforce.com/blog/proactive-intelligence-under-the-hood-autonomous-insights/
source: Salesforce Blog
source_type: official
date: 2026-12-12
section: data-cloud
personas:
  - architect
  - admin
  - developer
tags:
  - tableau-next
  - autonomous-insights
  - semantic-model
  - proactive-intelligence
  - tableau-agent
authors:
  - Jon Drake
  - Libby Knell
why_read: You will learn how Tableau Agent runs an Autonomous Insights investigation, from brainstorming to ranked report, and how it keeps queries and statistics inside your semantic model. You will also get a checklist for reviewing a finding before acting on it.
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The five phases Tableau Agent works through on each investigation run
  steps:
    - Brainstorm questions from the semantic model
    - Prune weak lines of inquiry
    - Investigate by querying the model
    - Drill down into the affected group
    - Score and assemble a ranked report
  icons:
    - search
    - layers
    - flow
    - chart
    - doc
image: https://www.salesforce.com/blog/wp-content/uploads/sites/2/2026/12/autonomous-insights-under-hood_01-flow.png?strip=all&#038;quality=95
figure_image: /figures/2026-12-12/02-sf-blog-proactive-intelligence-under-the-hood-what-the-agent-does-wh.png
---

Tableau Agent is an always-on analytics agent in Tableau Next that starts investigations on a schedule and returns a short, ranked report of Autonomous Insights, each with evidence and recommended actions. The article uses a worked example in which North America customer churn rose from 8.0% to 12.2% in one quarter, concentrated in one segment. The agent works through five phases: it brainstorms questions from the semantic model, prunes weak lines of inquiry, investigates by querying the model, drills down into the affected group or period, and then scores and assembles the ranked report.

Findings are ranked by relevance to business outcomes, how far a change is from normal, urgency and whether someone can act on it. Two scores are reported, severity and confidence, and the article notes that neither replaces statistical significance or an assessment of business impact. Queries are restricted to the tables and columns the semantic model references, and a validation step rejects any query that reaches outside it before execution. Where statistics are needed, the agent retrieves governed data, generates Python to compute the result, and runs that code in a sandbox with no network access and a time limit.

Memory stores observations tied to a run, beliefs about normal business behaviour whose confidence changes as evidence accumulates or ages, and insights that persist across reports. Before relying on a finding, the article advises checking that both periods use the same definition, distinguishing a rate change from a mix change, checking the method behind any statistical test, separating observations from explanations, and deciding whether the next step is proportionate. Admins should review metric definitions, dimensions, time logic, relationships and access in the semantic model before switching the feature on.
