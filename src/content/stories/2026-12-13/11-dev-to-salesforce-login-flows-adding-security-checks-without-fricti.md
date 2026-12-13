---
title: Using Login Flows to add security checks without slowing sign-in
original_title: "Salesforce Login Flows: Adding Security Checks Without Friction"
url: https://dev.to/rohanmehta/salesforce-login-flows-adding-security-checks-without-friction-afp
source: dev.to
source_type: community
date: 2026-12-13
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - login-flow
  - mfa
  - session-security
  - screen-flow
  - permission-sets
  - profiles
authors:
  - Rohan Mehta
why_read: You will learn what a Login Flow can check at sign-in, five practical checks to consider, and how to test and roll one out without locking users out.
interest_score: 6
depth_score: 6
novelty_score: 4
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: A Login Flow runs between authentication and session start
  steps:
    - User signs in and authentication succeeds
    - Login Flow runs its checks
    - Admit, challenge with MFA, or block
    - Session starts
held_from: 2026-12-10
---

Login Flows let admins run logic after authentication succeeds but before a session starts. Assigned to profiles under Setup, a Login Flow, which can be a Screen Flow or an autolaunched Flow, fires on each matching sign-in and can inspect IP address, device, location or time of day before deciding whether to admit, challenge or block the user.

The article lists five checks worth adding: prompting for extra verification on logins from an unusual location, requiring multi-factor authentication for high-privilege profiles alongside expiring Permission Sets, blocking sensitive profiles outside business hours, showing a logged terms-of-use acknowledgement, and routing first-time users to an onboarding screen. Each is framed as a targeted control rather than blanket friction.

The author warns against slow logic such as external callouts or heavy SOQL, since every second adds to the wait at sign-in. Stacking several Login Flows on one profile is discouraged because debugging which one blocked a user is hard, so one Flow per profile with clear branches is recommended. A Login Flow should also never be the only security layer.

For testing, the article advises trying the Flow on a test profile rather than your own admin profile, keeping a break-glass admin account with no Login Flow assigned, deploying it inactive, piloting it on one profile while watching Login History, and deactivating it from Setup if it misbehaves.
