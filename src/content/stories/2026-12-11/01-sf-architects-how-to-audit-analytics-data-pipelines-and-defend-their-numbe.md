---
title: Auditing CRM Analytics data pipelines to prove, flag and guard their numbers
original_title: How to Audit Analytics Data Pipelines and Defend Their Numbers
url: https://www.salesforce.com/blog/how-to-audit-analytics-data-pipelines-and-defend-their-numbers/
source: Salesforce Architects
source_type: official
date: 2026-12-11
section: architecture
personas:
  - architect
  - developer
  - admin
tags:
  - analytics-pipeline
  - crm-analytics
  - data-governance
  - incremental-sync
  - row-level-security
  - data-audit
authors:
  - Mark Tossell
why_read: You will learn a structured four-area audit for CRM Analytics pipelines, covering limits, ownership, replication, joins, schedules and row-level security, and how to classify each finding as proven, flagged or guarded.
interest_score: 7
depth_score: 8
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The four areas of the pipeline audit, following the data from source to maintenance
  steps:
    - "Governance: ownership and trusted definitions"
    - "Replication: bring the data in completely"
    - "Transformation: shape data into datasets"
    - "Maintenance: keep capacity and access healthy"
  icons:
    - people
    - cloud
    - flow
    - gear
image: https://www.salesforce.com/blog/wp-content/uploads/sites/2/2026/12/unnamed.png?strip=all&#038;quality=95
figure_image: /figures/2026-12-11/01-sf-architects-how-to-audit-analytics-data-pipelines-and-defend-their-numbe.png
---

The article argues that an analytics pipeline grows one change at a time until nobody can explain its numbers, and that it should be reviewed like any other system. It proposes checking every design decision in one of three ways: prove a fact from metadata or run history, flag a question that a person must decide, or guard a fact that can change later, such as a platform limit after a license change.

The pipeline is reviewed in four areas that follow the data: governance, replication, transformation and maintenance, with platform limits and row-level security cutting across all of them. Limits should be recorded with their period and scope, since a daily or monthly allowance can be misread as per-job. Redesign is preferred where consumption is waste, and added capacity where business volume will keep growing. Ownership should be written down, datasets named after their output, and descriptions kept current so tools such as Tableau Agent read them correctly.

For replication, incremental sync is recommended as the default, but it misses hard deletes, so the copy must be reconciled with a scheduled full sync or by comparing record IDs. Transformations need the grain defined first, because lookups, multiplying joins and cross joins can give wrong totals without raising an error. Concurrency is shared across recipes, so long historical jobs can delay short ones. Maintenance covers retiring unused datasets and leaving room between scheduled runs. Row-level security must be set on the dataset rather than only in the recipe, and the Integration User should be limited to the fields consumers need. The article closes with an audit table listing each check and its evidence, to be repeated whenever a workload, license or release changes.
