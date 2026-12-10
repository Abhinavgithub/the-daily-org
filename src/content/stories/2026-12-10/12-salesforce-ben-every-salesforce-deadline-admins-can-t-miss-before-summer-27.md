---
title: Salesforce retirements and security deadlines admins must act on before Summer '27
original_title: Every Salesforce Deadline Admins Can’t Miss Before Summer ‘27
url: https://www.salesforceben.com/every-salesforce-deadline-admins-cant-miss-before-summer-27/
source: Salesforce Ben
source_type: community
date: 2026-12-10
section: releases
personas:
  - admin
  - architect
  - developer
tags:
  - salesforce-deadlines
  - oauth-refresh-tokens
  - connected-apps
  - external-client-apps
  - lightning-sync
  - api-versions
authors:
  - Tom M
why_read: You will know the dated Salesforce and Microsoft changes that affect your org through Summer '27, what each one requires, and who has to act on it. The piece lays out the check and the action for each item, so you can start the inventory now.
interest_score: 9
depth_score: 8
novelty_score: 7
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key dates that affect Salesforce orgs from late 2026 through 2028
  events:
    - when: Nov 4, 2026
      label: 30-day refresh token limit starts
    - when: Jan 30, 2027
      label: Salesforce for Outlook retires
    - when: Feb 20, 2027
      label: Username-password OAuth flow ends
    - when: Apr 1, 2027
      label: Microsoft switches off EWS
    - when: Summer '27
      label: Connected App support ends
    - when: Feb 28, 2028
      label: Open CTI retires
image: https://www.salesforceben.com/wp-content/uploads/2026/12/image-2.png
figure_image: /figures/2026-12-10/12-salesforce-ben-every-salesforce-deadline-admins-can-t-miss-before-summer-27.png
---

The article lists the Salesforce deadlines that admins cannot miss between late 2026 and Summer '27, and it argues that some dates have moved earlier than expected. Salesforce for Outlook retirement has been brought forward from December 2027 to January 30, 2027, leaving users much less time to move to Outlook Integration and Einstein Activity Capture.

Several changes are already in effect. Since November 4, 2026, an OAuth refresh token that goes unused for 30 days expires, so integrations that run only occasionally need to be checked. Device-flow logins for Connected Apps ended on November 30, 2026, and those apps must move to local External Client Apps. Since December 1, 2026, the old support-granted email verification exception has been retired in favour of Authorized Email Domains, and DKIM does not replace that configuration.

The main dates ahead are the Spring '27 preview window from January 10 to February 20, 2027, the username-password OAuth flow ending on February 20, 2027, and the final Quip renewal date of March 1, 2027. Quip access is then restricted in stages, with a 90-day read-only period followed by 30 days of blocked logins. Microsoft is disabling Exchange Web Services in Exchange Online on April 1, 2027, which affects Lightning Sync, and the article notes that some tenants may already have been affected since October 2026.

In Summer '27, Salesforce ends support for Connected Apps and retires SOAP API login() for API versions 31.0 through 64.0, and it deprecates API versions 31.0 through 40.0, with removal following in Summer '28. Open CTI retires on February 28, 2028. The article's advice is to build an inventory, identify owners for each integration, and start vendor and procurement conversations now.
