---
title: Using Security Health Check to find risky org settings before an audit
original_title: "Salesforce Security Health Check: Finding Risky Settings Before an Auditor Does"
url: https://dev.to/rohanmehta/salesforce-security-health-check-finding-risky-settings-before-an-auditor-does-4al3
source: dev.to
source_type: community
date: 2026-12-18
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - security-health-check
  - password-policy
  - session-settings
  - sharing-defaults
  - permission-sprawl
authors:
  - Rohan Mehta
why_read: You will learn how to read Security Health Check results, which high-risk findings to fix first, and how to make the review a recurring admin habit. The piece is a general process guide rather than a deep technical walk-through.
interest_score: 6
depth_score: 5
novelty_score: 3
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: A repeatable way to work through Health Check findings
  steps:
    - Run Security Health Check in Setup
    - Fix the high-risk rows first
    - Ask why each setting is as it is
    - Test changes in a sandbox
    - Log results and rerun monthly
held_from: 2026-12-15
---

Salesforce orgs drift over time, as temporary permissions, loosened sharing settings and relaxed password policies accumulate. Security Health Check compares an org's security settings against a Salesforce baseline and produces a score, a list of risks and a route to fixing the worst ones first. The article presents it as the tool to use when an auditor, a customer questionnaire or an incident asks for proof that the org is configured safely.

The check is opened from Setup by searching for Health Check. Results are grouped as high, medium, low and informational, and each row shows the current value, the baseline value and the risk rating where they differ. The author treats the side-by-side view as the main benefit, since it shows the gap and explains why it matters without the admin needing to memorize best practice. The checks cover password policies, session settings, sharing defaults, and whether multi-factor authentication and enhanced transaction security are in place.

The author advises working the high-risk rows before chasing the overall score, because a score can rise through many trivial fixes while a dangerous setting stays in place. For each high-risk item, the admin should ask why it is set as it is, who would be affected by a change, and whether the change can be tested in a sandbox first. Some settings differ from the baseline for valid business reasons, and these should be documented and revisited. The article lists settings that often persist unnoticed, including long session timeouts, broad Modify All Data grants, public access on sites and communities, and Connected Apps with wide OAuth scopes. It notes that Health Check does not catch permission sprawl, which needs its own review.

Finally, the article recommends running the check monthly and after every major release or integration go-live, keeping a short log of results and changes so that the answer to an auditor is ready. It also suggests guardrails such as required fields, review of new profiles and Permission Sets, and expiry dates on temporary access changes.
