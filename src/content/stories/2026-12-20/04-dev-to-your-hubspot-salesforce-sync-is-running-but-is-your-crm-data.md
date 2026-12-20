---
title: Checking a HubSpot-Salesforce Sync for data ownership, duplicates and API usage
original_title: Your HubSpot-Salesforce Sync Is Running. But Is Your CRM Data Actually Right?
url: https://dev.to/anuragsfdc/your-hubspot-salesforce-sync-is-running-but-is-your-crm-data-actually-right-6p1
source: dev.to
source_type: community
date: 2026-12-20
section: integration
personas:
  - admin
  - architect
tags:
  - hubspot-integration
  - field-mapping
  - duplicate-records
  - sync-rules
  - api-limits
  - data-quality
authors:
  - Anurag Bhardwaj
why_read: "You will know six areas to audit in a HubSpot-Salesforce integration: field ownership, record matching, sync direction, deletion rules, API consumption and a recurring health check. The post includes a duplicate-email SOQL query and the REST Limits call for checking DailyApiRequests."
interest_score: 6
depth_score: 6
novelty_score: 4
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Six checks to run on a HubSpot-Salesforce integration
  steps:
    - Define field ownership
    - Check record matching and duplicates
    - Review synchronisation rules
    - Understand deletion behaviour
    - Monitor API usage and sync errors
    - Run a regular health check
held_from: 2026-12-17
---

A HubSpot-Salesforce integration can look healthy while data problems go unnoticed. Contacts sync and teams can see records, but duplicates, overwritten fields and quiet sync errors often trace back to poor field mapping, unclear data ownership or weakly defined sync rules.

The author recommends deciding before configuration which platform owns each field, for example marketing controlling subscription status and campaign engagement in HubSpot while sales controls lead status and account ownership in Salesforce. Record matching is the next check: HubSpot matches contacts on email, which breaks down with missing, duplicated or changed addresses. A SOQL query grouping Contact by Email with a count above one is offered for finding duplicates before connecting, repeated for Lead.

Sync direction should be set per field, using options such as two-way sync, Salesforce always winning, Salesforce winning unless blank, or no sync. Deletion behavior also needs agreement in advance, since deleting a Salesforce lead or contact can be set to remove or keep the HubSpot record, and deleting in HubSpot does not remove the Salesforce record through the standard integration. The post suggests agreeing who may delete, and whether archiving is preferable.

Finally, the integration consumes Salesforce API calls, so usage should be watched, including via the REST Limits resource and DailyApiRequests. HubSpot's Sync Health view helps surface duplicates, missing permissions, mapping conflicts and picklist mismatches, and recurring errors should be investigated rather than cleared. A weekly health check with a named owner is proposed, and the author notes that rising inconsistencies or maintenance cost may justify reconsidering the integration or consolidating CRMs.
