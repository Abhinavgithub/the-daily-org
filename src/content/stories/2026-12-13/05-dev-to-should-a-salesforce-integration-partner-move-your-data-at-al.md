---
title: Deciding which Salesforce data to move, federate or leave in place
original_title: Should a Salesforce Integration Partner Move Your Data at All?
url: https://dev.to/rio_albert/should-a-salesforce-integration-partner-move-your-data-at-all-4c7e
source: dev.to
source_type: community
date: 2026-12-13
section: integration
personas:
  - architect
  - admin
tags:
  - zero-copy
  - data-360
  - query-federation
  - integration-architecture
  - data-movement
authors:
  - Albert Rio
why_read: You will learn a three-way framework for each data set, move, federate or leave, and the design and security questions to settle before building any pipeline. The article also works through a B2B example showing the trade-offs in practice.
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Copying every data set into Salesforce compared with classifying each one first
  left:
    heading: Copy everything
    points:
      - Storage cost grows with every copy
      - A pipeline to monitor for each copy
      - Sync failures leave stale data
      - Each copy adds personal data scope
  right:
    heading: Classify first
    points:
      - Move data users act on
      - Federate data used to inform decisions
      - Leave data nobody needs in the CRM
      - Flag residency and caching edge cases
  icons:
    - layers
    - check
held_from: 2026-12-10
---

The article argues that Salesforce integration work should start by asking whether data needs to be copied into the org at all. Historically, orgs became partial copies of other systems held together by scheduled pipelines, each adding storage cost, monitoring effort, API consumption and points where data can go stale or governance can break down.

Zero Copy in Data 360 offers a fourth option beside scheduled movement, real-time movement and not having the data in Salesforce. Its patterns include query federation, which processes results in memory without storing them, file federation in beta over Apache Iceberg, query pushdown, data sharing back to external platforms, optional caching, and physical ingestion where volume or speed requires it. The author cites Salesforce's figure of over 11 trillion external records processed in an 11-month period.

The proposed method classifies each data set. Data that users edit, that triggers automation or that must be available offline should be moved as records. Data read to inform decisions but not changed can be federated. Data nobody needs in the CRM can be left out. Edge cases such as real-time automation dependencies, self-service reporting needs and residency rules need explicit flags. A worked example of a B2B company shows usage summaries federated from a warehouse, open invoices integrated through an ERP API, closed history federated, and support tickets migrated once because the help desk is being retired.

The article also covers AI grounding, where stale nightly copies can give agents out-of-date answers, and questions to ask a partner about assessments, cost, freshness, failure handling and governance. Federated designs move security into the source system, requiring a dedicated read-only service account, data spaces and permission controls in Data 360, and confirmation that deletion and consent requests are honoured at source.
