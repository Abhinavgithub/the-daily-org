---
title: Salesforce Threat Intelligence warns of AI-Driven attacks on Salesforce orgs
original_title: "Salesforce AI Attacks Are Coming: Here’s How to Prepare in 2027"
url: https://www.salesforceben.com/salesforce-ai-attacks-are-coming-heres-how-to-prepare-in-2027/
source: Salesforce Ben
source_type: community
date: 2026-12-13
section: architecture
personas:
  - admin
  - architect
tags:
  - security
  - agentic-ai
  - mfa
  - oauth
  - ip-allowlisting
  - threat-intelligence
authors:
  - Ross Collie
why_read: You will learn what the ARTEX offensive framework is, what Salesforce's Threat Intelligence team observed against customer environments, and which baseline controls to review before the next year-end audit.
interest_score: 7
depth_score: 5
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Stages of the stolen-credential campaign as the report describes its method
  steps:
    - Attacker supplies target and objective to ARTEX
    - AI agents coordinate the intrusion
    - Compromised application credentials used
    - Trusted integration sessions exploited
  icons:
    - bolt
    - robot
    - lock
    - plug
---

Salesforce's Threat Intelligence team has published an analysis of ARTEX, an open-source, multi-agent offensive framework originally built to automate penetration testing. With ARTEX, an attacker supplies a target and an objective and AI agents coordinate much of the intrusion. The article notes that this method has been linked to nation-state and financially motivated attacks, as well as to leaked secrets at other companies, including Microsoft.

For Salesforce specifically, the team observed a stolen-credential-driven campaign against customer environments that used compromised application credentials and trusted integration sessions. Salesforce says the activity did not stem from a flaw in the platform itself. The report states that the operational scale and speed of the campaign far exceeded what human operators could manage, which strongly suggests an agentic-like operator.

The recommended defences include phishing-resistant MFA, user email domain restrictions for all user accounts, short-lived and context-bound OAuth tokens, and enforcement of IP allowlisting for users and Connected Apps. The article also advises treating any exposed secret found by a scan as compromised, along with the applications it belongs to.

The article quotes Beech Horn, a technology manager and architect, who warns about opening data to AI through insecure setup and prompt injection, and about the risk of vendor fixes arriving too late or too soon. His advice for organisations that doubt Salesforce's security direction is to keep business processes contained and to start the review somewhere small.
