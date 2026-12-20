---
title: Keeping Salesforce Storage under limits through retention, not deletion
original_title: "Salesforce Data Storage: Staying Under Your Limits Without Deleting History"
url: https://dev.to/rohanmehta/salesforce-data-storage-staying-under-your-limits-without-deleting-history-3bkl
source: dev.to
source_type: community
date: 2026-12-20
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - data-storage
  - file-storage
  - storage-usage
  - data-retention
  - recycle-bin
authors:
  - Rohan Mehta
why_read: You will know how to read Storage Usage by object, which culprits usually fill data and file storage, and how to clean up while keeping history through archiving, retention rules and automated purges.
interest_score: 6
depth_score: 5
novelty_score: 3
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: A routine that keeps storage under limits without losing history
  steps:
    - Check Storage Usage by object monthly
    - Set retention periods with the business
    - Export records before removing them
    - Link heavy files from an external system
    - Automate deletion of expired log records
    - Alert on monthly growth rate
held_from: 2026-12-17
---

Salesforce orgs have two storage buckets, data storage for records and file storage for attachments and documents, and admins who watch only one are often caught off guard. The article recommends checking Setup > Data > Storage Usage monthly and after large data loads, since the per-object breakdown usually shows a few objects, such as large Custom Object logs or Cases with long email threads, consuming most of the space.

The common causes it lists are legacy Notes & Attachments from migrations, files on old closed Cases, Email-to-Case threads in high-volume support orgs, and integration or audit log objects that grow without a retention rule. It also points out that records in the Recycle Bin still count against storage until they are permanently deleted, after 15 days or when emptied manually.

To reduce usage without losing history, the author advises setting retention periods with the business first, archiving records before removing them, and exporting them with Data Loader, a report export or a scheduled backup. For large files, keeping the record in Salesforce while linking to heavy documents in an external document system is suggested.

To prevent a repeat, the article suggests Validation Rules and defaults that keep records lean, scheduled Flows or Apex jobs that delete log records past their retention date, and alerts on growth rate rather than only on the limit, so a sudden jump of about 10% in a month can be investigated early.
