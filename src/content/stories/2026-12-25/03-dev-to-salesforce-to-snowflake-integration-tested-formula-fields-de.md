---
title: "Salesforce to Snowflake Sync: Deletes persist as flags and formulas lag"
original_title: "Salesforce to Snowflake Integration, Tested: Formula Fields, Deletes and API Limits"
url: https://dev.to/techsourabh/salesforce-to-snowflake-integration-tested-formula-fields-deletes-and-api-limits-5ak
source: dev.to
source_type: community
date: 2026-12-25
section: integration
personas:
  - developer
  - admin
  - architect
tags:
  - salesforce-to-snowflake
  - change-data-capture
  - formula-fields
  - hard-delete
  - api-limits
  - estuary
authors:
  - Sourabh Gupta
why_read: "You will learn how a Salesforce to Snowflake pipeline behaves in practice: sync latency, how deletes and Formula Fields arrive, how new fields are handled, and what the API usage looks like. The two surprises, flagged deletes and stale cross-object formulas, affect any report built on such a pipeline."
interest_score: 7
depth_score: 8
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Observed lag from saving a change in Salesforce to it appearing in Snowflake
  events:
    - when: Within 10 min
      label: New records, updates, deletes and new fields
    - when: Up to a day
      label: Formula reading another object (Account)
    - when: Daily, 23:55 UTC
      label: Formula Field refresh
  icons:
    - bolt
    - clock
    - gear
image: https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Ffgaoud6xtnfny70f1669.png
held_from: 2026-12-22
---

The author built a Salesforce to Snowflake pipeline with Estuary's Salesforce connector on a free Developer Edition org, syncing Account, Contact and Opportunity, and ran eight tests in Snowflake. The connector loads existing records once and then polls Salesforce for changes, and with default settings new records, updates, deletes and a new Custom Field arrived about 8 to 10 minutes after they were saved in Salesforce. The author notes the connector's Salesforce access requirements, and that a Developer Edition org worked in practice despite the docs asking for Enterprise-tier access.

The main surprises concern deletes and formulas. Deleted Salesforce records stay in Snowflake as rows with ISDELETED set to TRUE, even with Hard Delete turned on, so reports need to filter them out. Formula Fields that depend on their own record update promptly, but a formula that reads another object, or one that changes over time such as a days-open count, is only refreshed on the daily formula refresh schedule, so values stayed stale until 23:55 UTC.

The article sets out the main integration routes (Data Cloud zero copy, CRM Analytics Sync Out, Snowflake Openflow, and third-party pipelines) and six questions to ask when choosing a tool. It then walks through the full setup: test fields, the connector configuration, the Snowflake key-pair authentication and roles, and the destination settings. The lab used 260 of 15,000 daily API requests, under 2%, for about two hours of syncing three objects.
