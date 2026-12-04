---
title: Governing proactive AI agents that hold CRM access
original_title: "OpenAI dots at work: governing proactive agents with CRM access"
url: https://dev.to/arslan578/openai-dots-at-work-governing-proactive-agents-with-crm-access-5af9
source: dev.to
source_type: community
date: 2026-12-04
section: agentforce-and-ai
personas:
  - architect
  - admin
tags:
  - proactive-agents
  - prompt-injection
  - crm-access
  - least-privilege
  - audit-attribution
authors:
  - Arslan Zaheer
why_read: "You will see why proactive agents with CRM access create a different risk from chat, and what controls to set now: Connected App reviews, least-privilege Permission Sets, human gates on outbound actions, and hostile-content testing."
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: A practical sequence for governing a proactive agent with CRM access
  steps:
    - Find existing Connected Apps and OAuth grants
    - Take a written position on use
    - Scope CRM access with least privilege
    - Gate outbound and irreversible actions
    - Test with hostile content in a sandbox
    - Make agent actions attributable in logs
    - Update vendor register and assessments
  icons:
    - search
    - doc
    - lock
    - shield
    - test
    - server
    - check
---

OpenAI has made dots, its proactive assistant, available to ChatGPT Plus subscribers worldwide, and has expanded a Salesforce plugin that brings sales, marketing and revenue operations workflows into ChatGPT and dots. The author argues that the combination matters more than either announcement: an agent that acts on its own initiative, sold to individuals on personal plans, can be connected to the system holding pipeline, contacts and revenue data. The customer examples cited show dots catching problems and coordinating follow-ups without being asked.

The author identifies three shifts: agents that act rather than wait to be asked, adoption driven by individual employees rather than procurement, and delegated, ongoing access to systems of record. Against that background, the risk is different from chat. CRM records are full of external content, so an agent that reads them and can act is exposed to indirect prompt injection. Proactive behavior also removes the human checkpoint, and agent actions may appear in audit logs under a user's name, making attribution hard. The announcements do not say how the Salesforce plugin scopes permissions or labels activity, so the author treats this as a question for each organization to answer.

For the coming week, the author recommends finding out whether such integrations already exist by reviewing Connected Apps and OAuth grants, then taking a written position of either approving use through a managed plan or pausing with a review date. If access is allowed, use a dedicated least-privilege Permission Set, starting read-only and excluding bulk export, mass email and deletion. Put approval gates on outbound and irreversible actions, and test with hostile instructions hidden in a Sandbox record. Finally, update the vendor register, data protection impact assessments and SOC 2 or ISO 27001 evidence to reflect the new processor of CRM data.
