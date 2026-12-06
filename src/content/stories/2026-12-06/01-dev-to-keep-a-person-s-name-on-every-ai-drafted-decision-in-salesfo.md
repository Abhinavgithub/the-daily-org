---
title: Recording a named human Reviewer for every AI-Drafted Salesforce record
original_title: Keep a Person's Name on Every AI-Drafted Decision in Salesforce
url: https://dev.to/juanma_garrido_1974/keep-a-persons-name-on-every-ai-drafted-decision-in-salesforce-4mpa
source: dev.to
source_type: community
date: 2026-12-06
section: architecture
personas:
  - architect
  - admin
  - developer
tags:
  - field-history-tracking
  - validation-rules
  - custom-object
  - soql
  - ai-governance
  - audit-trail
authors:
  - Juan Manuel Garrido
why_read: You will learn how to model a reviewer-decision object with Field History Tracking, enforce reviewer rules with Validation Rules, and report on who approves AI drafts. The pattern gives a named person a traceable decision on every AI-assisted output.
interest_score: 6
depth_score: 6
novelty_score: 5
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How an AI-assisted draft moves through the review record
  steps:
    - Draft_Review__c created for the draft
    - Reviewer records a decision on Status__c
    - Validation Rules check reviewer and note
    - Field History Tracking logs the change
---

The author argues that when teams draft replies, summaries and proposals with an AI assistant, the record of which person read the draft and chose to use it is often lost. He proposes a small pattern in Salesforce that keeps a human name attached to each AI-drafted decision, built from standard objects, Field History Tracking and SOQL.

The pattern uses a Custom Object, Draft_Review__c, with one record per AI-assisted draft. It holds the related record, the source (Human or AI-assisted), a status (Draft, Approved, Rewritten or Rejected), the reviewer as a lookup to User, and a short reviewer note of up to 255 characters. Field History Tracking is enabled on Status__c and Reviewer__c, which keeps old and new values and the user who changed them. The note is kept short because long text areas are tracked only as changed, without their values.

Two Validation Rules enforce the process. One stops the integration user who created a draft from also reviewing it. The other stops an AI-assisted draft being approved unless a reviewer note is filled in. The article also gives two SOQL queries: one groups approvals and rewrites by reviewer over the last 30 days, and the other lists status changes with who made them from the history object.

The author's point is that when a customer disputes an answer, the useful question is who decided to send it, and the data should answer that. He adds that the reviewer-rewrite query can reveal a reviewer who approves everything without reading.
