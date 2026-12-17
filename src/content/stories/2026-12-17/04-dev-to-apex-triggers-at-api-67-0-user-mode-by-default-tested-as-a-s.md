---
title: Apex triggers at API 67.0 run in User mode and fail or silently change results
original_title: "Apex triggers at API 67.0: user mode by default, tested as a standard user"
url: https://dev.to/samarth_ahuja_e461f83d0db/apex-triggers-at-api-670-user-mode-by-default-tested-as-a-standard-user-4hl7
source: dev.to
source_type: community
date: 2026-12-17
section: apex-and-platform
personas:
  - developer
  - architect
tags:
  - apex-triggers
  - user-mode
  - api-version-67
  - sharing-rules
  - system-mode
  - runas-testing
authors:
  - Samarth Ahuja
why_read: You will learn why triggers that worked at API 66.0 break or quietly change behavior at 67.0, how to identify the three failure types, and how to pin each query and DML to system or user mode. You will also see why tests run as an administrator miss these failures.
interest_score: 9
depth_score: 9
novelty_score: 8
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Trigger behaviour at API 66.0 against 67.0 and later, for the same three triggers
  left:
    heading: Saved at 66.0
    points:
      - Gold account read and Priority set High
      - Account stamped with the case date
      - Lead from a customer rated Hot
  right:
    heading: Saved at 67.0 and later
    points:
      - "Field read fails: No such column"
      - Field update fails and rolls back the save
      - Lead saves with no rating and no error
figure_image: /figures/2026-12-17/04-dev-to-apex-triggers-at-api-67-0-user-mode-by-default-tested-as-a-s.png
---

Since API version 67.0 (Summer '26), the queries and DML inside an Apex trigger run in user mode unless a mode is set explicitly. The trigger itself still runs without sharing, but user mode overrides that for each database operation in its body, so the saving user's record visibility and field access apply. The author tested three ordinary triggers saved at 66.0, 67.0 and 68.0 in a Scratch Org, saving records over the REST API as a Standard User.

A trigger that reads a field the user cannot see fails at 67.0 with a 'No such column' error that points at a typo rather than access. A trigger that updates a field the user cannot edit fails with a DmlException, and the whole save rolls back. The worst case is a lookup for an account the user cannot see: it finds nothing and raises no error, so leads that should be Hot quietly stay unrated. Using a without sharing handler class does not help, because the version of the class containing the query decides the mode.

Tests run as an administrator pass at 67.0 while real users get errors, so the author recommends adding tests that use System.runAs with a minimum-access user and assert the result. The fix is to decide for each query and DML whether it should use the user's access or system access, and state that in the code with WITH SYSTEM_MODE or WITH USER_MODE, or AccessLevel in Database methods. Granting the missing access in a Permission Set is another option, and leaving the trigger at 66.0 buys time only. WITH SECURITY_ENFORCED no longer compiles at 67.0 and must be replaced with WITH USER_MODE. Handler classes keep their own version, so their versions must be checked too.
