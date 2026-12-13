---
title: Using External ID fields to make Salesforce integrations re-runnable
original_title: "Salesforce External IDs: The Quiet Field That Makes Integrations Reliable"
url: https://dev.to/rohanmehta/salesforce-external-ids-the-quiet-field-that-makes-integrations-reliable-1a8l
source: dev.to
source_type: community
date: 2026-12-13
section: integration
personas:
  - admin
  - architect
  - developer
tags:
  - external-id
  - upsert
  - data-loader
  - bulk-api
  - data-quality
authors:
  - Rohan Mehta
why_read: You will learn what an External ID field does, why upsert on that field makes loads safe to retry, and the rules for choosing a stable, unique key. The piece also gives a short checklist to run before an integration goes live.
interest_score: 6
depth_score: 6
novelty_score: 3
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How an upsert on an External ID decides between update and insert
  steps:
    - Receive record with External ID value
    - Search for matching External ID
    - Update the record if found
    - Insert a new record if not found
  icons:
    - flow
    - search
    - check
    - rocket
---

Integrations often need to know which Salesforce record an outside system means, and searching by name invites duplicates and mismatches. The External ID attribute, applied to a text, number or email field, indexes the field and lets tools match records on that value rather than on the Salesforce record ID that the external system never stored.

The main benefit comes from upsert. Instead of guessing whether a record is new, the operation matches on the External ID, updating the record if it exists and inserting it if not. This makes failed loads safe to run again, removes the need to store Salesforce IDs externally, and stops a retried call from creating a second copy. Data Loader, the Bulk API and most middleware support it.

The author sets out rules for a good key: it must be unique in practice, which the Unique attribute can enforce; it must never change, so a natural key from the source system such as an ERP customer number is preferable to hand-typed values; and each source system should have its own field, with up to 25 allowed per object. Common mistakes include treating the field as an ordinary text field and using email addresses on Contacts, which change and can repeat.

The article ends with a checklist: identify a stable source key, create and mark the field, backfill existing records before the first sync, configure upsert rather than insert, and test by sending the same payload twice to confirm a single record.
