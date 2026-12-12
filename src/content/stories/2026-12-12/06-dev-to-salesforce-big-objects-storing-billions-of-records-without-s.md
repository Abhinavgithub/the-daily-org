---
title: Using Big Objects to archive billions of records without slowing the org
original_title: "Salesforce Big Objects: Storing Billions of Records Without Slowing Your Org"
url: https://dev.to/rohanmehta/salesforce-big-objects-storing-billions-of-records-without-slowing-your-org-dmj
source: dev.to
source_type: community
date: 2026-12-12
section: architecture
personas:
  - architect
  - developer
  - admin
tags:
  - big-objects
  - data-archiving
  - async-soql
  - custom-index
  - data-volume
authors:
  - Rohan Mehta
why_read: You will learn when a Big Object suits archived data better than a Standard or Custom Object, how its index limits how it can be queried, and why records cannot be updated in place. It gives a sound overview of the trade-offs without going deep into implementation.
interest_score: 6
depth_score: 5
novelty_score: 4
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Big Objects trade CRM features for scale and cheap retrieval by index
  left:
    heading: Standard or Custom Object
    points:
      - Triggers and workflow rules
      - Validation Rules and formulas
      - Daily edits and List Views
      - Reports and interactive use
  right:
    heading: Big Object
    points:
      - Billions of records
      - Queried by a defined index
      - No triggers or Formula Fields
      - Records updated by delete and re-insert
  icons:
    - layers
    - database
held_from: 2026-12-09
---

Orgs that accumulate years of history eventually suffer slow reports, and deleting old data is often not an option because of compliance and audit needs. Big Objects are Salesforce's answer: a Custom Object built for scale that can hold billions of records. They are optimized for storage and retrieval by a defined index rather than the full CRM feature set, so Triggers, Workflow Rules and Formula Fields are not available on them.

Big Objects suit cases where volume matters more than interactivity. Typical uses include historical records kept for years but rarely edited, audit and compliance data, archives of data migrated from legacy systems that must stay queryable, and high-volume event data. Data that still needs Triggers, Validation Rules and daily edits belongs in a Standard or Custom Object instead.

A Big Object is defined with an index of up to five fields that uniquely identify each record, similar to a composite key in a database. Queries must filter on the index or a prefix of it, which keeps retrieval fast because the whole table is never scanned. The article gives an example of a nightly batch job that moves closed Cases older than two years into a Big Object and deletes them from the live Case object.

Two practical constraints shape the design. Big Objects can be queried with SOQL and Async SOQL but not through the List Views and reports users normally rely on, so a custom access route must be planned. Also, a record cannot be updated in place; it must be deleted and re-inserted, so the archive process should be designed around that.
