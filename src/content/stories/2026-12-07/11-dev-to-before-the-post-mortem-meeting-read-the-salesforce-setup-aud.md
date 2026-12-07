---
title: Using the Setup Audit Trail to trace who changed what during an incident
original_title: Before the Post-Mortem Meeting, Read the Salesforce Setup Audit Trail
url: https://dev.to/juanma_garrido_1974/before-the-post-mortem-meeting-read-the-salesforce-setup-audit-trail-1ek9
source: dev.to
source_type: community
date: 2026-12-07
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - setup-audit-trail
  - setupaudittrail
  - soql
  - governance
  - change-management
authors:
  - Juan Manuel Garrido
why_read: You will know how to query SetupAuditTrail for an incident window, what its DelegateUser field means, and why the log shows who executed a change but not who decided it.
interest_score: 6
depth_score: 5
novelty_score: 3
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: A checklist for reviewing configuration changes after an incident
  steps:
    - Query SetupAuditTrail for the incident window
    - Check DelegateUser on every row
    - Find who requested each relevant change
    - Discuss individual mistakes in private
held_from: 2026-12-04
---

After a release causes problems, such as a Validation Rule blocking orders or a Profile losing field access, the author argues that the first step before any blame discussion should be reviewing the Setup Audit Trail. The log records configuration changes across Setup, including Profiles, Permission Sets, Validation Rules, Flows, fields and users. It can be viewed in the UI, which shows the last 20 changes, or downloaded as a CSV covering 180 days, and it can also be queried through the SetupAuditTrail object.

The key fields are CreatedDate and CreatedBy for timing and the user responsible, Section and Display for the area of Setup and a readable description, and DelegateUser, which is populated when an administrator acted while logged in as another user. The author provides an example query for the last seven days and a second query for a narrower window around the incident, noting that SOQL datetime literals are in UTC.

The author stresses the limits of the log. It shows who saved a change, not who decided it. An admin may have acted on a request made in a chat, so the conversation in the meeting should go beyond the log to ask who requested the change and with what information. Approval history in ProcessInstance can answer that where an approval process was used. The article closes with a short checklist: query the incident window, check DelegateUser, trace each change to its request, and keep individual discussions out of the leadership meeting.
