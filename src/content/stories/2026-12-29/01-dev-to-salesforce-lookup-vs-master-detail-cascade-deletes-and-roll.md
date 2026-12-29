---
title: Choosing master-detail over lookup for cascade delete and roll-up summaries
original_title: "Salesforce Lookup vs Master-Detail: Cascade Deletes and Roll-Up Summaries (Admin Question)"
url: https://dev.to/no_by/salesforce-lookup-vs-master-detail-cascade-deletes-and-roll-up-summaries-admin-question-505p
source: dev.to
source_type: community
date: 2026-12-29
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - master-detail
  - lookup-relationship
  - cascade-delete
  - roll-up-summary
  - junction-object
  - data-model
authors: []
why_read: You will know why master-detail is the only custom relationship that gives both cascade delete and roll-up summary fields, what lookup delete options exist, and how to handle the cases where neither fits. The piece also walks through common exam traps about roll-up functions and sharing.
interest_score: 6
depth_score: 7
novelty_score: 3
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Lookup and master-detail relationships differ on delete behaviour, roll-ups and sharing
  left:
    heading: Lookup relationship
    points:
      - Child can exist without parent
      - Delete clears field or blocks
      - No roll-up summary on custom
  right:
    heading: Master-detail relationship
    points:
      - Detail needs a master
      - Delete cascades to detail
      - Roll-up summary on master
---

An admin building a custom Invoice object related to Account needs deleting an Account to delete its invoices, and the Account needs a roll-up total of those invoices. The article uses this scenario to frame a practice question on which relationship type meets both requirements. The correct answer is master-detail, since it enforces delete cascade and supports roll-up summary fields.

The article explains that a lookup relationship is a loose link where the child can exist without a parent. Deleting the parent does not delete the child; the lookup field can only be cleared or the parent deletion blocked, with no cascade option. Custom lookups also do not give the parent roll-up summary fields, though standard pairs such as Account to Opportunity are exceptions.

A master-detail relationship is a tight parent-child link in which the detail record needs a master and deletes cascade from the master. Roll-up summary fields live on the master and can use SUM, MIN, MAX or COUNT, but not AVG. Detail records inherit sharing and ownership from the master, and an object can have at most two master-detail relationships.

The article then explains why the other answer options are wrong and gives practical guidance. Use master-detail when cascade delete and roll-up are both needed, lookup for optional associations, and a junction object with two master-detail relationships for many-to-many links. When a lookup needs a roll-up, use a Record-Triggered Flow, an Apex trigger or an AppExchange app.
