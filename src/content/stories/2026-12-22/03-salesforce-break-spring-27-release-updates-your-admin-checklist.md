---
title: Spring '27 release changes that can lock users out or break integrations
original_title: "Spring ’27 Release Updates: Your Admin Checklist"
url: https://salesforcebreak.com/2026/12/21/spring-27-release-updates/
source: Salesforce Break
source_type: community
date: 2026-12-22
section: releases
personas:
  - admin
  - developer
tags:
  - spring-27
  - release-updates
  - sso
  - mfa
  - connected-apps
  - oauth
authors:
  - Meredith Anglin
why_read: You will know which Spring '27 changes need action before upgrade, including the email domain switch, stricter SSO and direct login rules, retiring OAuth flows and Connected Apps, and the dates each one takes effect. The article gives a checklist you can work through in date order.
interest_score: 9
depth_score: 8
novelty_score: 7
utility_score: 9
model: anthropic/claude-haiku-5.5
image: https://i0.wp.com/salesforcebreak.com/wp-content/uploads/2026/12/admin-spring-27-part-1.webp?fit=1200%2C627&ssl=1
---

Spring '27 includes several changes that can lock users out or break integrations, so the article treats it as a maintenance list rather than a feature release. The dates are spread across January to April 2027 for sandboxes and production, with Connected App support ending in Summer '27 and Salesforce for Outlook retiring on January 30, 2027. The exact timing depends on the instance, and the article advises checking Salesforce Trust Status under Maintenance.

The first items are about access. Automated messages such as welcome emails and password resets move from Salesforce.com to notifications.force.com, and Salesforce offers no way back to the old domain, so mail filters and allowlists should be updated with both notifications.force.com and .notifications.force.com. Direct login becomes stricter for SSO users who still rely on a Salesforce password without a registered MFA method, while API logins are unaffected. Users with the MFA waiver permission must move to a phishing-resistant method, since the waiver previously let privileged users skip it.

Integrations are the next concern. The OAuth username-password and user-agent flows are retiring, the SOAP API login() call needs the Use Any API Auth permission, and unused logins will be turned off after six months, with a security token required for wide IP ranges. Connected Apps keep working in Summer '27 but stop receiving fixes, so teams should move to External Client Apps. Salesforce for Outlook and three Einstein Activity Capture analytics tools are also retiring, and the article points to Outlook integration with Einstein Activity Capture or Momentum as replacements.

The article also covers a few narrower changes. The Setup Audit Trail now needs the View Setup Audit Trail permission, and it records more events. Experience Cloud guests get a separate field set, Guest_PersonalInfo_EPIM, and Sharing Rule activation is more visible. Salesforce to Salesforce is retiring, Salesforce Connect drops password and OAuth 2.0 authentication, Policy Center is off by default, TLS 1.3 becomes required, and Service Catalog retires in Spring '28.
