---
title: Salesforce expires idle OAuth refresh tokens after 30 days
original_title: "Salesforce’s 30-Day Token Limit: Are Your Integrations at Risk?"
url: https://www.salesforceben.com/salesforces-30-day-token-limit-are-your-integrations-at-risk/
source: Salesforce Ben
source_type: community
date: 2026-12-03
section: integration
personas:
  - admin
  - architect
  - developer
tags:
  - oauth
  - refresh-token
  - connected-apps
  - external-client-apps
  - integration-security
authors:
  - Ross Collie
why_read: You will learn which OAuth refresh tokens in your org now expire after 30 days of inactivity, how to audit your Connected Apps and External Client Apps, and how to fix integrations that fail with invalid_grant.
interest_score: 8
depth_score: 7
novelty_score: 6
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key dates for the refresh token change and related OAuth changes
  events:
    - when: 21 Oct
      label: Enforcement begins in sandboxes
    - when: 4 Nov
      label: Enforcement begins in production
    - when: 30 Nov 2026
      label: Device flow restriction listed
    - when: 20 Feb 2027
      label: Username-password flow retirement
  icons:
    - code
    - warning
    - flow
    - clock
image: https://www.salesforceben.com/wp-content/uploads/2026/12/integ1.webp
---

Salesforce now expires OAuth refresh tokens that go unused for 30 days, and each use restarts the clock. The change arrived with the Winter '27 release, with enforcement rolling out in sandboxes from October 21 and in production from November 4. It applies to both Connected Apps and External Client Apps, and it overrides the older "valid until revoked" policy. Related changes include the OAuth username-password flow retirement, moved to February 20, 2027, and a device flow restriction listed for November 30, 2026.

Integrations at risk are those that run less often than every 30 days, such as month-end or quarterly exports and seasonal year-end jobs. A monthly job that runs on the last day of the month is not automatically safe, because some months have 31 days. The article also warns that the clock restarts when the refresh token is used, not when the app calls Salesforce, so an app reusing a valid access token may never touch its refresh token and still lose it.

To check your org, list authorized apps under OAuth Usage for Connected Apps and External Client Apps, then review each refresh token policy. A policy of "valid until revoked" stops applying at enforcement, and its metadata must be changed manually to specific_inactivity:30:DAYS. Expired tokens return an invalid_grant error and stop the integration until it is re-authorized. You can test the re-authorization path in a sandbox by revoking a token and watching the integration's behavior.

The remedies are to re-authorize the connection, retire unused integrations, run a refresh before day 30 to reset the window, or move server-to-server integrations to the JWT bearer or client credentials flows, which requires app changes and vendor confirmation. Whichever you choose, assign an owner and an alert for authentication failures.
