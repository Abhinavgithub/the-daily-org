---
title: "Salesforce Authenticator app retires in 2027: admins must migrate MFA users"
original_title: Salesforce to Retire Salesforce Authenticator in 2027
url: https://www.salesforceben.com/salesforce-to-retire-salesforce-authenticator-in-2027/
source: Salesforce Ben
source_type: community
date: 2026-12-19
section: architecture
personas:
  - admin
  - architect
tags:
  - salesforce-authenticator
  - multi-factor-authentication
  - passkeys
  - lightning-login
  - two-factor-methods-info
authors:
  - Ross Collie
why_read: You will know the retirement dates for the Salesforce Authenticator mobile app, which users are affected, and how to find them with a SOQL query on TwoFactorMethodsInfo before migrating them to passkeys or TOTP.
interest_score: 8
depth_score: 6
novelty_score: 7
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key dates for retiring the Salesforce Authenticator mobile app
  events:
    - when: 23 Nov 2026
      label: Retirement notice published on help site
    - when: 1 Mar 2027
      label: New enrolments in the app close
    - when: 31 Oct 2027
      label: Users who still rely on the app are locked out
  icons:
    - doc
    - warning
    - lock
figure_image: /figures/2026-12-19/02-salesforce-ben-salesforce-to-retire-salesforce-authenticator-in-2027.png
---

Salesforce has announced that it will retire the Salesforce Authenticator mobile app in 2027. The app has been widely used for multi-factor authentication and Lightning Login. The retirement notice was published on the Salesforce help site on November 23, 2026, and it sets deadlines for closing new enrolments and for full retirement.

Salesforce says the change is part of its move toward phishing-resistant MFA. Push notification approvals, the way the app typically worked, are being replaced by stronger options such as passkeys. The author argues that a push approval still depends on a person tapping Approve, which social engineering can exploit, whereas a passkey only works on the genuine site and so cannot be used on a fake login page.

The timeline has two key dates. From March 1, 2027, users can no longer add new accounts to the app. From October 31, 2027, anyone still using the app in any capacity will be locked out unless they switch to a supported verification method. Anyone using the app for MFA or Lightning Login is affected, and Lightning Login in particular should be checked, since Salesforce's documentation says it requires Authenticator. The article notes no sign that Lightning Login itself is being retired, though SF Ben has asked Salesforce to confirm.

For practical action, the article recommends first identifying affected users with a SOQL query on TwoFactorMethodsInfo, filtering for HasSalesforceAuthenticator = true and active users, which requires the Manage MFA in API permission. Admins should then ensure the org's MFA settings allow passkeys or TOTP, roll out passkey enrolment with FIDO2/WebAuthn-compliant keys or digital passkeys, use TOTP where passkeys are not an option, and plan user communications and support before the deadlines.
