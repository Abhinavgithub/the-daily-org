---
title: Enriching Salesforce leads from Apify Server Actors without starting a run
original_title: "New Apify Server Actors in Salesforce: enrich a lead without a run"
url: https://dev.to/kevinhall/new-apify-server-actors-in-salesforce-enrich-a-lead-without-a-run-54b2
source: dev.to
source_type: community
date: 2026-12-09
section: integration
personas:
  - developer
  - admin
  - architect
tags:
  - apify
  - server-actors
  - http-callout
  - named-credential
  - apex-queueable
  - lead-enrichment
authors:
  - Kevin Hall
why_read: You will learn how an Apify Server Actor answers a single HTTP request, how to call one from a Record-Triggered Flow or an Apex Queueable with a Named Credential, and which requests suit a waiting record and which should stay a scheduled run.
interest_score: 7
depth_score: 8
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How a Record-Triggered Flow calls an Apify Server Actor and updates the lead
  steps:
    - Lead created with an email address
    - Extract the email domain in a formula
    - Skip free mail domains
    - POST the domain to the Actor's address
    - Update the lead from the returned row
---

Until November, filling a Salesforce Lead from Apify meant starting an Actor run per record and then reading its dataset. Apify's Server Actors, formerly Standby mode, let an Actor answer one HTTP request at a fixed address and return the rows in the response. The caller pays only for the Actor's per-result events, with no start charge and no run in the caller's account, which suits a Salesforce Flow or an Apex callout.

The author moved eight of his Actors onto this interface, and the post describes the approach: a shared serving core that collects rows rather than writing a dataset, a charge sent to the caller's run per paid row with an idempotency key, and input checks applied by the Actor because raw requests bypass the platform's schema validation. Status codes are kept honest, so a 400 is returned only when nothing was charged. Docs are generated from each Actor's input schema.

For Salesforce the post gives two integration paths. A Record-Triggered Flow uses an External Credential with an Authorization header, a Named Credential per Actor address, an asynchronous path because callouts are blocked during save, and a filter that skips free mail domains. An Apex Queueable class sends up to 25 domains per request, fills only empty Lead fields, retries on 429 and 503, and comes with a trigger and a mocked test. The author also gives recipes for finding an email from a profile URL, a mobile number for a rep, and decision makers for an Opportunity, and notes that a weekly hiring-signal job should remain a scheduled run. Salesforce callouts time out at 120 seconds, so requests should stay small.
