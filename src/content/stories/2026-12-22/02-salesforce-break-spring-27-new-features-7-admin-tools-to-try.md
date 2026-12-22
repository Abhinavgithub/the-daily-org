---
title: Seven Spring '27 admin features worth turning on first
original_title: "Spring ’27 New Features: 7 Admin Tools to Try"
url: https://salesforcebreak.com/2026/12/21/spring-27-new-features/
source: Salesforce Break
source_type: community
date: 2026-12-22
section: releases
personas:
  - admin
tags:
  - spring-27
  - lightning-dashboards
  - mfa-recovery-codes
  - picklist-visibility
  - advisements
  - email-deliverability
authors:
  - Meredith Anglin
why_read: You will know which of the seven Spring '27 admin features are generally available or in beta, which Editions and settings each needs, and where to turn it on. You will also see which ones are quick wins to try first.
interest_score: 7
depth_score: 6
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: numbers
  caption: Two limits from the Spring '27 changes that admins can plan around
  numbers:
    - value: "10"
      label: Dashboard pages a single dashboard can be split into (beta)
    - value: "500"
      label: External objects per org allowed by Salesforce Connect
  icons:
    - layers
    - plug
image: https://salesforcebreak.com/wp-content/uploads/2026/12/admin-spring-27-part-2.webp
---

This post picks seven Spring '27 features that improve everyday admin work, and notes that some are still in beta and that details may change before the release reaches orgs. Advisements turns org health recommendations into a checklist, with alerts now sent by Slack and email, and lets admins switch off a recommendation type and log a reason. It is available in Enterprise, Performance and Unlimited production orgs.

Three beta features improve Lightning dashboards: pages that split one dashboard into up to 10 pages, filter logic using AND, OR and NOT, and Explore, which regroups a chart slice by another report field up to three levels deep. Record preview is generally available in reports, and custom summary formula filters are in beta. Picklist visibility rules in Lightning App Builder gain Is Blank and Is Not Blank options, so components can show or hide based on empty values.

MFA recovery codes let users log in with a backup code when a device is missing, but codes must be generated in advance, are shown only once and work once each, and trigger an email on use. Adding .invalid to an email address stops outbound mail to it, and a new setting skips verification for such addresses. Custom notification types can be set to Standard, High or Emergency, with Emergency shown in red and, in the Field Service mobile app, as a time-sensitive iOS alert.

Smaller changes include translating public and shared List View names, keeping toast messages on screen for 20 seconds, verifying email subdomains through a parent domain, embedding Lightning reports in LWR sites, cloning Trusted URLs, and raising the Salesforce Connect limit from 200 to 500 external objects per org. The post suggests starting with blank picklist rules, testing dashboard pages and filter logic in a sandbox, and having users create MFA recovery codes early.
