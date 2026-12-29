---
title: Using the Salesforce CLI for admin and Developer tasks
original_title: "Salesforce CLI: The Command Line Every Admin and Developer Should Know"
url: https://dev.to/rohanmehta/salesforce-cli-the-command-line-every-admin-and-developer-should-know-4io7
source: dev.to
source_type: community
date: 2026-12-29
section: devops
personas:
  - admin
  - developer
tags:
  - salesforce-cli
  - sf-command
  - scratch-orgs
  - metadata-deployment
  - soql
authors:
  - Rohan Mehta
why_read: You will learn what the sf command covers, a handful of commands for querying, auditing and deploying, and safe habits such as dry runs and sandbox-first testing. It is a practical introduction rather than a deep reference.
interest_score: 6
depth_score: 5
novelty_score: 3
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: none
---

The Salesforce CLI, invoked as sf, is Salesforce's official command-line tool. It lets you authenticate to orgs, retrieve and deploy metadata, run SOQL queries, execute anonymous Apex, manage Scratch Orgs, run Apex tests and move data. Because each action is a typed command, the work can be scripted, repeated and kept under version control, which clicking through Setup cannot offer.

The article argues that admins gain as much as developers. A quick SOQL query is a faster audit than building a one-off report, bulk record updates through sf data update record are safer than Data Loader clicks and document the change, and retrieving configuration into files makes metadata easier to inspect and track over time.

To start, install the CLI from the official installer or with npm, and authenticate to a sandbox or Developer Edition org rather than production. Practise read-only commands first, use --dry-run before deploying, and deploy to a sandbox before production. The author also suggests pairing the CLI with an AI coding assistant that drafts commands for you to review.

Common mistakes include authenticating to the wrong org, deploying without a dry run or tests, and leaving admins out of CLI use. Keeping the CLI updated with sf update is also recommended.
