---
title: Connected Apps and OAuth deadlines that can break Salesforce integrations, 2026-2027
original_title: "Salesforce Connected Apps and OAuth changes: the deadlines that can break your integrations (2026-2027)"
url: https://dev.to/vinu38/salesforce-connected-apps-and-oauth-changes-the-deadlines-that-can-break-your-integrations-366k
source: dev.to
source_type: community
date: 2026-12-14
section: architecture
personas:
  - admin
  - architect
  - developer
tags:
  - connected-apps
  - external-client-apps
  - oauth
  - sf-deadlines
  - integration-migration
authors:
  - Vinay Vernekar
why_read: You will know the dated OAuth and Connected App changes between November 2026 and Summer '27, how to find which of your integrations depend on the retiring flows, and which replacement flow to move each one to. The article works through each deadline in order and gives a triage checklist.
interest_score: 9
depth_score: 8
novelty_score: 8
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key OAuth and Connected App dates from November 2026 to Summer '27
  events:
    - when: 4 Nov 2026
      label: Idle refresh tokens expire after 30 days
    - when: 30 Nov 2026
      label: Device flow restricted to local apps
    - when: 20 Feb 2027
      label: Username-password flow retires
    - when: Spring '27
      label: Salesforce to Salesforce fully retired
    - when: Summer '27
      label: Connected Apps support ends
  icons:
    - clock
    - lock
    - warning
    - plug
    - layers
also:
  - title: "Salesforce Connected Apps Are Retiring: Why Your MuleSoft Integration Breaks on 20 Feb 2027 (And How to Fix It)"
    url: https://dev.to/niranjan_potter/salesforce-connected-apps-are-retiring-why-your-mulesoft-integration-breaks-on-20-feb-2027-and-3599
    source: dev.to
figure_image: /figures/2026-12-14/04-dev-to-salesforce-connected-apps-and-oauth-changes-the-deadlines-th.png
---

The piece sets out a sequence of deadlines for OAuth and Connected App changes that can stop integrations working. Idle refresh tokens in production expire after 30 days from 4 November 2026, the OAuth device flow is restricted from 30 November 2026, and the username-password, user-agent and hybrid user-agent flows retire on 20 February 2027. Salesforce to Salesforce is fully retired in Spring '27, and Connected Apps support ends in Summer '27, when SOAP login() in API versions 31.0 to 64.0 is removed. Existing Connected Apps keep working after support ends, but Salesforce stops fixing bugs for them. Creating new Connected Apps has been blocked by default since Spring '26 unless Salesforce Support re-enables it, so new integrations should be built as External Client Apps.

To find affected integrations, the author recommends starting with Connected Apps OAuth Usage in Setup, then reviewing every Connected App in App Manager and noting which come from managed packages, since vendors must ship their own External Client App versions. Login History can be filtered by the retiring login types and subtypes, and the API Total Usage event log shows SOAP login() or session use where rows lack a CONNECTED_APP_ID. Rarely run jobs such as year-end exports and disaster-recovery syncs carry the most risk, so each integration should be recorded with its owner, app, flow, frequency and applicable deadline.

For migration, a local Connected App can be converted with the Migrate to External Client App action in App Manager, and users do not need to re-authenticate. The article maps each retiring flow to a replacement: client credentials or JWT bearer for server-to-server jobs, the web server flow with PKCE for apps where people log in, and Named Credentials for the Salesforce Connect cross-org adapter. It advises testing in a sandbox first, including enabling the SOAP login() retirement update there, and keeping the old Connected App until the new one has run cleanly in production.
