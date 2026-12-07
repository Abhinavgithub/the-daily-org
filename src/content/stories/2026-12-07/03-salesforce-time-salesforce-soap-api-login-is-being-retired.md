---
title: SOAP API Login is being retired, and integrations are already breaking
original_title: Salesforce SOAP API Login is Being Retired
url: https://salesforcetime.com/2026/12/06/salesforce-soap-api-login-is-being-retired/
source: Salesforce Time
source_type: community
date: 2026-12-07
section: integration
personas:
  - admin
  - developer
  - architect
tags:
  - soap-api
  - oauth-2-0
  - external-client-app
  - use-any-api-auth
  - api-retirement
authors:
  - Yumi Ibrahimzade
why_read: You will learn which dated changes to SOAP API login affect your integrations, what error breaks them, how to apply the temporary Use Any API Auth fix, and which OAuth 2.0 flows to migrate to before Summer '27.
interest_score: 9
depth_score: 6
novelty_score: 8
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key dates in the phased retirement of SOAP API login
  events:
    - when: Winter '26
      label: SOAP login unavailable in API 65.0+
    - when: 1 Dec 2026
      label: Use Any API Auth permission mandatory
    - when: 15 Dec 2026
      label: Extra security rules in sandboxes
    - when: 31 Jan 2027
      label: Extra security rules in production
    - when: Summer '27
      label: SOAP login fully retired
  icons:
    - clock
    - clock
    - clock
    - clock
    - warning
image: https://salesforcetime.com/wp-content/uploads/2026/12/image-4.png
figure_image: /figures/2026-12-07/03-salesforce-time-salesforce-soap-api-login-is-being-retired.png
---

Salesforce is retiring the SOAP API login method with the Summer '27 release, but the change is already being phased in and some integrations have started failing. The article says some existing integrations stopped working this week with the error "SOAP Login requires the Use Any API Auth user permission". Since December 1, 2026, users authenticating through SOAP login must hold the Use Any API Auth system permission, in both production and sandbox environments.

The article gives a temporary fix: in Setup, create or open a Permission Set, enable Use Any API Auth under System Permissions, and assign it to the affected integration users. The author stresses this is only a stopgap, and that it should go only to users who truly need legacy authentication. It also stops working once the full retirement takes effect.

The retirement is staged. SOAP API login has been unavailable in API version 65.0 and later since Winter '26. The permission requirement became mandatory on December 1, 2026, additional security requirements are enforced in sandboxes from December 15, 2026 and in production from January 31, 2027, and the method is fully retired in Summer '27.

The article notes that Salesforce is retiring only the legacy login method, not the SOAP API itself. SOAP API operations can still be used by authenticating through OAuth 2.0. The options named are the OAuth 2.0 Client Credentials Flow, the JWT Bearer Flow and the Authorization Code Flow, each used with an External Client App. The author advises reviewing existing integrations now and migrating them to OAuth 2.0 rather than waiting for Summer '27.
