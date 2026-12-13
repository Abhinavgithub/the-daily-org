---
title: Reopening a closed Case when a customer replies, using a Record-Triggered Flow
original_title: What Happens When a Customer Emails a Closed Salesforce Case? A Decision Guide for Admins
url: https://www.salesforceben.com/what-happens-when-a-customer-emails-a-closed-salesforce-case-a-decision-guide-for-admins/
source: Salesforce Ben
source_type: community
date: 2026-12-13
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - record-triggered-flow
  - email-message
  - case-reopen
  - closed-case
  - decision-element
authors:
  - Ross Collie
why_read: You will learn what Salesforce does by default when a customer emails a closed Case, and how to build a Record-Triggered Flow on Email Message that reopens recent cases and creates new ones for older replies. You will also see the limits of the approach.
interest_score: 7
depth_score: 8
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
image: https://www.salesforceben.com/wp-content/uploads/2026/12/case_1.webp
held_from: 2026-12-10
figure:
  kind: timeline
  caption: A customer reply on a closed Case reopens it or opens a new one, depending on how long after closure it arrives
  events:
    - when: Closure
      label: Support rep closes the Case
    - when: Within 7 days
      label: Customer reply reopens the closed Case
    - when: After 7 days
      label: Customer reply opens a new Case linked to parent
  icons:
    - check
    - flow
    - layers
---

By default, a customer reply attached to a closed Case does not change the Case status, so the Case stays out of the queues and views support agents work from. The author recalls cases where the context for a new problem was sitting in an earlier closed Case that nobody had seen, which is why admins often build automation for this.

The article argues that a single rule does not fit every reply. A quick thank-you sent after closure is not the same as a new problem three months later. The author suggests reopening the Case when the reply continues the same issue soon after closure, and opening a new Case, linked to the original as its parent, when the reply comes long after or concerns something else. Auto-replies and out-of-office messages also need handling, so a validity window in days is suggested, with notifications to the Case owner and periodic checks of results to catch mistakes.

The build follows Salesforce's Help steps with extra notes. The author first adds a Reopen value to the Case Status picklist, then creates a Record-Triggered Flow on Email Message that runs when a record is created. A Decision element filters for closed parent Cases and incoming emails, using IsClosed where several closed statuses exist. An Update Records element then sets the Case to Reopen.

For a window-based version, the author stores the day count in a constant, builds a cutoff date-time formula from NOW(), and splits the Decision into a recent-reply outcome that reopens the Case and an older-reply outcome that creates a new Case with the original as parent. The article notes the Flow fires on every incoming email, including out-of-office replies and spam, and does not fire when a customer starts a fresh email thread instead of replying.
