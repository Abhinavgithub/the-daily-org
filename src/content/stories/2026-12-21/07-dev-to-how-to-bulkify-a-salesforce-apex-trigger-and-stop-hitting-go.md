---
title: Bulkifying an Apex Trigger to avoid SOQL and DML governor Limits
original_title: How to Bulkify a Salesforce Apex Trigger (and Stop Hitting Governor Limits)
url: https://dev.to/procyon-vignesh/how-to-bulkify-a-salesforce-apex-trigger-and-stop-hitting-governor-limits-4faa
source: dev.to
source_type: community
date: 2026-12-21
section: apex-and-platform
personas:
  - developer
  - architect
tags:
  - apex-triggers
  - bulkification
  - governor-limits
  - trigger-handler
  - apex-testing
authors:
  - B Vignesh
why_read: You will see why SOQL and DML inside a trigger loop fail on 200-record batches, how to restructure the trigger around one query and one update, and how to write a 200-record test that catches the problem.
interest_score: 6
depth_score: 6
novelty_score: 3
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: The original trigger against the bulk-safe version, per transaction
  left:
    heading: Per-record version
    points:
      - SOQL inside the loop
      - DML inside the loop
      - Fails at 200 records
      - Fires on every update
  right:
    heading: Bulk-safe version
    points:
      - One list of IDs collected
      - One update statement
      - Only acts on stage change
      - Logic in a handler class
  icons:
    - code
    - check
held_from: 2026-12-18
---

A trigger that works with one record in the UI can fail when 200 records arrive through Data Loader or an integration. The cause is usually SOQL or DML inside a loop. Synchronous Apex is limited to 100 SOQL queries and 150 DML statements per transaction, and a trigger receives records in batches of up to 200. One query or update per record therefore exceeds the limit and the transaction fails with a System.LimitException.

The article's example sets a Last_Won_Date__c field on Account when an Opportunity moves to Closed Won. The original version queries and updates inside the loop, and it also runs whenever a Closed Won opportunity is updated, not only when the stage changes. The fix keeps the trigger thin and hands the work to a handler class. The handler collects Account IDs from opportunities whose stage changed to Closed Won, compares against Trigger.oldMap, and issues a single update on a list of new Account records containing only Id and the field. If extra data is needed, one query with an IN clause loads it into a Map.

The article also recommends testing with 200 records rather than one, since a single-record test passes either version. Its test inserts 200 accounts and opportunities, moves every opportunity to Closed Won inside Test.startTest and Test.stopTest, and asserts that all 200 accounts were updated. Running the same test against the original code should reproduce the limit exception. A checklist closes the piece: no SOQL or DML in loops, IDs collected into a Set, oldMap used to detect real changes, logic kept out of the trigger body, and Limits class methods used to measure headroom. The author notes the code was not run in a real org and that governor limits may change between releases.
