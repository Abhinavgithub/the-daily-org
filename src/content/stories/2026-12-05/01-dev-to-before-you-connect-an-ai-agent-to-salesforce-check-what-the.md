---
title: Check the integration user's access before connecting an AI agent to Salesforce
original_title: Before You Connect an AI Agent to Salesforce, Check What the Integration User Can Read
url: https://dev.to/juanma_garrido_1974/before-you-connect-an-ai-agent-to-salesforce-check-what-the-integration-user-can-read-157
source: dev.to
source_type: community
date: 2026-12-05
section: agentforce-and-ai
personas:
  - admin
  - architect
tags:
  - integration-user
  - permission-sets
  - field-level-security
  - ai-agents
  - with-user-mode
authors:
  - Juan Manuel Garrido
why_read: You will know how to list an integration user's object, field and system-level permissions with four SOQL queries, and why record sharing and system-mode code also decide what an agent sees.
interest_score: 7
depth_score: 7
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The order of checks for an integration user's reach
  steps:
    - List assigned Permission Sets
    - Check object-level access
    - Check field-level read access
    - Check the view and modify all switches
  icons:
    - person
    - lock
    - database
    - shield
---

An AI agent that queries Salesforce does so as a user, usually an integration user, so its reach is set by that user's profile and Permission Sets. The author argues the first step is to measure this rather than assume it, and proposes a review of what the agent can actually read.

Four SOQL queries do the work. The first lists the Permission Sets assigned to the user, including the profile, which appears as a Permission Set owned by that profile. The second checks object-level access on Account, Contact and Opportunity, paying attention to PermissionsViewAllRecords and PermissionsModifyAllRecords, since either one bypasses record sharing for that object. The third lists the readable fields on Contact, to be checked against data you would not give a new employee, such as personal identifiers or regulated data.

The fourth query looks at PermissionsViewAllData and PermissionsModifyAllData. If either is true, the agent can effectively read everything, which the author notes is a common outcome when an integration user is cloned from an admin profile for a demo. Object and field permissions are only part of the picture, because org-wide defaults, role hierarchy and Sharing Rules also govern record visibility. Code that runs in user mode, through WITH USER_MODE or AccessLevel.USER_MODE, enforces the running user's permissions, while system-mode code ignores them.

The article closes with a checklist: create a dedicated agent user, grant a minimal read-only Permission Set to start, save the query output with project documents, and rerun the queries after each permission change. It also notes that deciding who validates the agent's answers is a business process question requiring a named owner.
