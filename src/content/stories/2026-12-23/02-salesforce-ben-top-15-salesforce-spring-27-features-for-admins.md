---
title: "Spring '27 changes for admins: Reporting, Dashboards, security and Setup"
original_title: Top 15 Salesforce Spring ’27 Features for Admins
url: https://www.salesforceben.com/top-15-salesforce-spring-27-features-for-admins/
source: Salesforce Ben
source_type: community
date: 2026-12-23
section: releases
personas:
  - admin
  - architect
tags:
  - spring-27
  - release-notes
  - reports-and-dashboards
  - sso
  - setup-audit-trail
  - security
authors:
  - Tom M
why_read: You will learn which Spring '27 features matter for admins, which are generally available and which are still Beta, how to enable them, and which security changes and enforcement dates to plan for before rollout.
interest_score: 8
depth_score: 7
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: none
image: https://www.salesforceben.com/wp-content/uploads/2026/12/image-7ff8ff23.png
---

The article walks through fifteen Spring '27 features aimed at admins, most of them with no extra licence or code needed. The release is still in preview, so details may shift before general availability, and several reporting features are in Beta and must be switched on under Reports and Dashboards Settings.

On reporting, Lightning Reports can now preview a record in a side panel without losing filters or columns, which is generally available. Dashboards gain Beta filter logic using AND, OR and NOT across numbered filters, Beta Pages (up to ten per dashboard) to split audiences, and Beta Dashboard Explore, which lets users regroup a chart segment by another field across up to three levels. Summary Reports can be filtered on custom summary formulas, and joined reports can show only rows common to every block, both in Beta.

On security and identity, users can generate single-use recovery codes as a backup to their MFA method, and a new Single Sign-On Required permission replaces the older combination of settings, with an optional Emergency Direct Login Access permission. Direct username and password login will be blocked for SSO users without a Salesforce-registered MFA method, though API logins are unaffected. The Insights page shows security controls for each Connected or External Client App, and the Setup Audit Trail now records changes to Public Groups and Queues, with a new View Setup Audit Trail permission needed for new Profiles and Permission Sets.

Finally, smaller admin updates include translatable List View names through Translation Workbench, two new picklist operators (Is Blank and Is Not Blank) for Lightning App Builder visibility rules, three custom notification priority tiers, and a change letting addresses ending in .invalid block email without verification. The author advises testing the reporting features in a sandbox first, since most are still Beta.
