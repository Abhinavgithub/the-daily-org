---
title: Preparing for the Salesforce Authenticator retirement before October 2027
original_title: How to Prepare for the Salesforce Authenticator Retirement
url: https://salesforcetime.com/2026/12/15/how-to-prepare-for-the-salesforce-authenticator-retirement/
source: Salesforce Time
source_type: community
date: 2026-12-17
section: architecture
personas:
  - admin
  - architect
tags:
  - salesforce-authenticator
  - mfa
  - passkeys
  - totp
  - two-factor-authentication
  - soql
authors:
  - Yumi Ibrahimzade
why_read: You will know the retirement dates for Salesforce Authenticator, how to find users who rely on it with a SOQL query, and which replacement MFA methods to offer them. You will also know which steps to take before the deadlines.
interest_score: 8
depth_score: 6
novelty_score: 6
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key dates for the Salesforce Authenticator retirement
  events:
    - when: March 1, 2027
      label: New enrollments stop
    - when: October 31, 2027
      label: Salesforce Authenticator is retired
image: https://salesforcetime.com/wp-content/uploads/2026/12/image-39.png
---

Salesforce is retiring the Salesforce Authenticator app. New enrollments stop on March 1, 2027, and the app is retired on October 31, 2027, after which users without another supported method cannot log in. MFA itself is not going away, so orgs will still need a second verification method. The retirement affects users who use the app for MFA and for Lightning Login, and the author warns that Lightning Login users are easy to overlook when checking MFA users.

Salesforce says the change is about moving customers to phishing-resistant MFA. A push notification can be approved by an attacker who tricks a user into approving a fake login, whereas passkeys are tied to the real website and cannot be used on a fake login page.

To find affected users, the author describes running a SOQL query against TwoFactorMethodsInfo in the Developer Console or Salesforce Inspector and checking the HasSalesforceAuthenticator field. Adding a filter for HasSalesforceAuthenticator = true and User.IsActive = true produces the migration list.

The recommended replacement is passkeys, which Salesforce strongly recommends, using Face ID, Touch ID, Windows Hello or similar. TOTP apps such as Google Authenticator or Microsoft Authenticator are a fallback, though the author notes TOTP is not phishing-resistant and can still be typed into a fake page. The suggested steps are to allow the new methods in the org, run the query, test a passkey registration with your own user, communicate the change, update onboarding documentation, and re-run the query before October 31, 2027.
