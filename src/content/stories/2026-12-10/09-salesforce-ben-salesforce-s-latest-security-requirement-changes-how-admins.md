---
title: Salesforce's November security requirements and how admins should prepare
original_title: "Salesforce’s Latest Security Requirement Changes: How Admins Can Prepare"
url: https://www.salesforceben.com/salesforces-latest-security-requirement-changes-how-admins-can-prepare/
source: Salesforce Ben
source_type: community
date: 2026-12-10
section: architecture
personas:
  - admin
  - architect
tags:
  - security-requirements
  - sso
  - mfa
  - soap-api-login
  - guest-user-access
  - graphql-api
authors:
  - Ross Collie
why_read: You will learn which four platform security changes Salesforce is enforcing, the dates for Sandboxes and production, and how to find affected users, Permission Sets, IP ranges and guest access settings with No Code and Pro Code methods.
interest_score: 9
depth_score: 8
novelty_score: 7
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Key enforcement dates for the SSO MFA change and the SOAP login change in sandboxes and production
  events:
    - when: 7-18 Jan 2027
      label: MFA direct-login block in Sandboxes
    - when: 4-20 Feb 2027
      label: MFA direct-login block in Production
    - when: 15 Dec 2026
      label: SOAP login security token in Sandboxes
    - when: 31 Jan 2027
      label: SOAP login security token in Production
    - when: Summer '27
      label: SOAP API login() retired
image: https://www.salesforceben.com/wp-content/uploads/2026/12/secup1.webp
---

Salesforce has sent admins a notice about last-minute platform security updates. The article recommends preparing in a Sandbox first, using local metadata copies and tools such as SFDX, Workbench or Salesforce Inspector Reloaded to find dependencies, and checking installed and managed packages and integration platforms. It also warns that Salesforce may delay, narrow or cancel updates, so the latest documentation should be checked.

The first change blocks direct username and password login for SSO users who would have to register an MFA method for the first time. Login History, which is kept for six months, can identify affected users, and the article advises getting SSO users to register an MFA method so they are not locked out during an SSO outage. The second change replaces the Is Single Sign-On Enabled permission with a Single Sign-On Required permission, with eligible orgs migrated automatically. Admins can check the Disable login with Salesforce credentials setting, the Delegated Gateway URL and profile or Permission Set assignments.

The third change retires SOAP API login() in Summer '27 for API versions 31.0 to 64.0. From December 15, 2026 in Sandboxes and January 31, 2027 in production, logins from broad IP ranges will need a security token, and unused orgs will have the call disabled. The article defines a broad range as larger than a /8 block for IPv4 or a /29 block for IPv6, and recommends moving to an External Client App with OAuth 2.0. The fourth change blocks unauthenticated Guest User access to the GraphQL API, which has been used to query CRM data through the Guest User. Admins should review Guest profiles, Site settings and custom components, disable unneeded access, regression test each site as the Guest User, and then deploy the changes to production.
