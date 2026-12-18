---
title: What an AppExchange listing does not show before you install
original_title: "How to Choose an AppExchange App: What the Listing Doesn’t Tell You"
url: https://salesforcebreak.com/2026/12/17/choose-appexchange-app/
source: Salesforce Break
source_type: community
date: 2026-12-18
section: flow-and-admin
personas:
  - admin
  - developer
tags:
  - appexchange
  - security-review
  - permission-sets
  - sandbox-testing
  - app-vetting
authors:
  - Serhat Cemil Kadem
why_read: You will know what the AppExchange security review does and does not cover, why search rank and listing text are weak signals, and a practical checklist for vetting an app's permissions, data flows and maintenance before installing it in your org.
interest_score: 7
depth_score: 7
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
image: https://salesforcebreak.com/wp-content/uploads/2026/12/Gemini_Generated_Image_2w8gil2w8gil2w8g-1024x576.jpeg
figure:
  kind: timeline
  caption: The author's app moved through Salesforce's security review, from submission to approval, in 11 days
  events:
    - when: 9 Nov 2026
      label: Security review submitted
    - when: 20 Nov 2026
      label: Security review approved
  icons:
    - doc
    - check
---

The author, who recently published a first app on AppExchange, argues that a listing is only the starting point for research because the vendor writes every word on it and can change the text at any time. Their own review took 11 days, with four days of submission verification and seven days of testing, and involved a security scan that flagged one security issue and nine code quality issues.

The article says the security review confirms an app is installable and handles security issues securely, but it does not judge quality, performance at scale or support responsiveness. It also does not follow every version: the author's app received two updates after approval through a checkbox declaration rather than a new test. Whether data may leave Salesforce, and where it goes, remains the customer's decision.

Ranking is also a weak signal, since the author's app jumped to first place after a text rewrite with no reviews. Instead, the author suggests searching with several phrases, reading review dates and vendor replies, checking the publisher's history and preferring specific, verifiable claims. For access, check the Permission Sets, question broad rights such as Modify All Data on read-only apps, read the third-party access list at install and review new triggers and flows under Installed Packages.

Finally, the author recommends asking for release notes, asking whether upgrades are pushed or installed, timing a support reply, installing in a sandbox as an admin and then as a regular user, testing with realistic data volumes, and trying the uninstall before committing.
