---
title: Securing Salesforce Data before rolling out AIforce agents
original_title: "Prep Your Data for AIforce: Admin Security Audit Checklist"
url: https://admin.salesforce.com/blog/2026/prep-your-data-for-aiforce-admin-security-audit-checklist
source: Salesforce Admins Blog
source_type: official
date: 2026-12-20
section: agentforce-and-ai
personas:
  - admin
  - architect
tags:
  - agentforce
  - permission-sets
  - field-level-security
  - least-privilege
  - event-monitoring
  - external-client-apps
authors:
  - Kate Lessard
why_read: You will learn why legacy profiles, sharing and integration users become a risk once AI agents query the data model directly, and get a checklist of settings to audit before a pilot.
interest_score: 7
depth_score: 6
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: none
held_from: 2026-12-17
---

Salesforce admin Kate Lessard argues that permission and security work matters more in the agentic era. AI agents query the underlying data model rather than the page layout, so fields hidden from the screen but accessible to a user can be exposed. Good enough security, such as broad profiles, hidden-but-accessible fields and legacy Sharing Rules, is no longer adequate.

The article focuses on four areas for admins to tighten. The first is data classification and hygiene, where fields holding PII or confidential data should be labeled with Data Classification metadata and duplicate or stale records cleaned up so agents work from an accurate source. The second is profiles, Permission Sets and sharing, where the author recommends removing unnecessary View All and Modify All permissions, moving to a permission-set-led model, and applying the Principle of Least Privilege.

The third area is external connections. Forgotten Connected Apps, broad OAuth scopes and shared integration users widen the trust boundary, and MCP servers should be vetted and authenticate per user rather than through a shared admin token. The fourth is real-time monitoring, which means human approval for high-risk or irreversible agent actions and enabling Event Monitoring to spot anomalies.

The piece closes with a long audit checklist covering data prep, user permissions, external AI governance, monitoring and guardrails, and governance processes, plus advice to start with a pilot and a limited-scope agent.
