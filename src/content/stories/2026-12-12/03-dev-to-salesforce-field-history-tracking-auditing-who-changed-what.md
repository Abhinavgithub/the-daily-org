---
title: Setting up Field History Tracking to answer who changed what, and when
original_title: "Salesforce Field History Tracking: Auditing Who Changed What, and When"
url: https://dev.to/rohanmehta/salesforce-field-history-tracking-auditing-who-changed-what-and-when-58bj
source: dev.to
source_type: community
date: 2026-12-12
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - field-history-tracking
  - field-audit-trail
  - setup-audit-trail
  - shield
  - audit-trail
authors:
  - Rohan Mehta
why_read: You will know how to enable Field History Tracking, choose which of the 20 allowed fields to track, and plan for the 18-month retention limit. You will also see how it differs from Setup Audit Trail.
interest_score: 6
depth_score: 6
novelty_score: 3
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Field History Tracking audits data while Setup Audit Trail audits configuration
  left:
    heading: Field History Tracking
    points:
      - Audits record data
      - Who changed an Amount
      - Retained 18 months
  right:
    heading: Setup Audit Trail
    points:
      - Audits configuration
      - Who changed a Validation Rule
      - Covers profiles and workflows
  icons:
    - database
    - gear
---

The piece explains that Field History Tracking answers the common question of who changed a field and when. To enable it, open Object Manager for the object, go to Set History Tracking, check Enable History, and select up to 20 fields. The author then adds the history Related List to the page layout so users can see the change trail.

The author advises choosing the 20 fields carefully, focusing on fields tied to money, compliance or accountability such as Amount, Close Date, Stage, Owner and key Custom Fields. Every tracked change is logged, whether made through the UI, API, bulk loads or automation. Some limits apply: long text, rich text and multi-select picklist fields show only that a change occurred, Formula Fields and roll-up summaries cannot be tracked, and encrypted fields have restrictions, so history should not be relied on as the compliance record for sensitive data.

History is retained for up to 18 months through the UI and API, and up to 24 months via the API with Field Audit Trail. Longer retention, up to 10 years and 60 fields per object, requires Salesforce Shield's Field Audit Trail as a paid add-on. The author recommends scheduled exports if auditors may ask about older changes.

The article distinguishes Field History Tracking, which audits data, from Setup Audit Trail, which audits configuration. History objects such as OpportunityHistory can be reported on and queried with SOQL to spot patterns like repeatedly slipping deals.
