---
title: Using plauti to find, Merge and prevent Duplicate records in Salesforce
original_title: How to Find, Merge, and Prevent Duplicates in Your Salesforce Org
url: https://www.salesforceben.com/how-to-find-merge-and-prevent-duplicates-in-your-salesforce-org/
source: Salesforce Ben
source_type: community
date: 2026-12-02
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - duplicate-management
  - matching-rules
  - merge-rules
  - duplicate-prevention
  - plauti
authors:
  - Ross Collie
why_read: You will learn how the Plauti package builds deduplication scenarios, tests them, runs jobs, prevents duplicates at entry and restores merges. The review also shows where it goes beyond Salesforce's native Duplicate Rules.
interest_score: 6
depth_score: 7
novelty_score: 4
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Plauti's deduplication process runs from scenario to restore
  steps:
    - Build a matching scenario
    - Test it with Scenario Tester
    - Run jobs and review groups
    - Merge with AI recommendations
    - Restore if a merge was wrong
  icons:
    - search
    - check
    - flow
    - people
    - shield
image: https://www.salesforceben.com/wp-content/uploads/2026/11/plautinov26_1.webp
held_from: 2026-12-01
---

Salesforce's built-in Duplicate Rules cover only part of what organizations need for duplicate management. Plauti's managed package aims to fill the gaps by handling deduplication, merging and restoring records, with AI assistance layered on top. The article presents it as one of the phases of a wider data quality lifecycle covering monitoring, cleaning, prevention and action.

The core of the package is the scenario, which works much like a matching rule: it lists the fields to compare, a matching method and weighting for each, and a threshold above which records are flagged as duplicates. An AI agent can generate a scenario from a natural language prompt, and a Scenario Tester lets teams preview its behavior on real data before using it. Merge rules decide which record survives and which field values are kept, and multiple merge rule sets per object are supported. Duplicate prevention covers manual entry through overridden New and Edit pages, monitoring of API integrations, Data Loader imports and web forms.

Jobs run scenarios across objects on a schedule, with optional auto-merge, and results can be reviewed group by group, merged or marked as false positives. AI Match and Merge Recommendations help reviewers decide, and an audit log records who changed what. The package also offers a Model Context Protocol connection for running deduplication from a desktop AI client, and a restore feature that tracks changes to records so that mistakes can be reverted. Ten Flow actions and a Screen Flow component allow integration into declarative processes, and Apex plug-ins and a CLI support developer-led setup. The article's main use case is cross-object matching of Leads to existing Accounts, so that duplicate work and lost deals are avoided. Setup is largely guided in-app, enabling AI recommendations requires signing a DPA, and pricing is bespoke with a 14-day trial of premium features.
