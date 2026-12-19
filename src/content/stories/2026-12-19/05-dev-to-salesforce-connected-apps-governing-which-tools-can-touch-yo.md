---
title: Governing which external tools can access your Salesforce org through Connected Apps
original_title: "Salesforce Connected Apps: Governing Which Tools Can Touch Your Org"
url: https://dev.to/rohanmehta/salesforce-connected-apps-governing-which-tools-can-touch-your-org-5a9i
source: dev.to
source_type: community
date: 2026-12-19
section: architecture
personas:
  - admin
  - architect
tags:
  - connected-apps
  - oauth
  - security-governance
  - permitted-users
  - refresh-token-policy
authors:
  - Rohan Mehta
why_read: You will learn how Connected Apps tie API access to specific tools and which settings, namely Permitted Users, IP Relaxation, refresh token expiry and scope choice, limit what each one can do. The article also outlines a quarterly review of unused or unowned apps.
interest_score: 6
depth_score: 5
novelty_score: 3
utility_score: 7
model: anthropic/claude-haiku-5.5
held_from: 2026-12-16
figure:
  kind: steps
  caption: The suggested quarterly Connected Apps cleanup, in order, takes about an hour
  steps:
    - List every app with owner and last-used date
    - Revoke tokens for apps with no owner
    - Revoke tokens for apps with no recent use
    - Confirm Permitted Users setting for survivors
    - Confirm refresh token expiry suits data
  icons:
    - doc
    - person
    - clock
    - lock
    - check
---

A Connected App is the registered identity an external tool uses when it connects to Salesforce through OAuth. It sets the callback URLs the tool may return to, the OAuth scopes it can request and the policies that govern its sessions. Because tokens are issued against the app, every API call the tool makes can be traced back to it.

In Setup, under Connected Apps OAuth Usage, you can see which apps hold active tokens, how many users have authorized them and when they were last used. The author treats an app that has been idle for six months as either dead weight or a forgotten back door, and says both need attention. Three policies do most of the governance work. Permitted Users should be set to admin-approved pre-authorization for sensitive apps, so individual users cannot grant access themselves. IP Relaxation should be enforced where the tool supports it, so a stolen token fails from an unknown network. Refresh Token Policy should expire tokens on a schedule so access must be earned again periodically.

Scopes need the same care. A reporting tool rarely needs full access, and read-only API scope is usually enough. Accepting the default full scope is how a minor vendor breach can become a breach of your own data.

The suggested quarterly cleanup takes about an hour. List every Connected App with its internal owner and last-used date, then revoke tokens for apps that have no owner or no recent use, since a legitimate tool can simply re-authorize. For the rest, confirm that the Permitted Users setting and refresh token expiry still suit the sensitivity of the data involved.
