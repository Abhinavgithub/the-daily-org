---
title: Building an Agentforce Service Agent that reads uploaded files into Cases
original_title: Salesforce Agentforce Service Agent File Handling
url: https://www.infallibletechie.com/2026/12/salesforce-agentforce-service-agent-file-handling.html
source: InfallibleTechie
source_type: community
date: 2026-12-25
section: agentforce-and-ai
personas:
  - developer
  - admin
  - architect
tags:
  - agentforce
  - agent-script
  - file-upload
  - apex-invocable-action
  - service-agent
authors:
  - Magulan Duraipandian
why_read: You will learn how the file_upload modes in Agent Script work, how uploaded files reach a subagent, and how an Apex invocable action turns file contents into a linked Case. You also get the permissions, limits and test scenarios needed before shipping.
interest_score: 8
depth_score: 9
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How an uploaded file becomes a Case in the sample agent
  steps:
    - Customer uploads PNG, JPEG or PDF
    - Router routes on the typed text
    - IT_Support reads the files
    - Agent fills the Create IT Ticket action
    - Apex creates the Case and links the session
  icons:
    - doc
    - plug
    - search
    - robot
    - database
held_from: 2026-12-23
figure_image: /figures/2026-12-25/04-infallibletechie-salesforce-agentforce-service-agent-file-handling.png
---

The article walks through a working Agentforce Service Agent that accepts customer files such as VPN logs, screenshots and receipts, and uses them to create support Cases. It explains the supported file types (PNG, JPEG, PDF), the 5 MB per-file limit, the five-files-per-message and ten-files-per-conversation caps, the channels that accept uploads, and the restriction to OpenAI GPT 4.1 at the documented release.

The sample Agent Script sets file_upload to auto mode with a custom message, routes between IT, expense and escalation subagents using a HyperClassifier router that cannot read images, and injects uploaded files into the IT_Support subagent via @system_variables.uploaded_files. The author explains the four modes (auto, managed, disabled, error) and why file-handling subagents need explicit instructions to avoid falling through to the Off Topic subagent.

The Apex invocable class CreateITTicketAction receives subject, description, priority and the Messaging Session ID, inserts a Case with Origin set to Agentforce, and links the session without rolling back the Case if the link fails. The article covers the Einstein Agent User permissions needed, org and channel setup such as Data 360 and file sharing, and a test plan with core and edge scenarios.

The closing recommendations flag issues the author sees in the sample, including that uploaded files are not attached to the Case, that the link result is computed but unused, that plain insert is all-or-nothing, and that system-mode DML needs user-mode enforcement. Several of these are the author's interpretation and should be validated in your own org.
