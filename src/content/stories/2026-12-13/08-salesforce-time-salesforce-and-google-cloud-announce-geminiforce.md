---
title: Salesforce and Google Cloud bring Salesforce, Slack and Tableau into Gemini
original_title: Salesforce and Google Cloud Announce Geminiforce
url: https://salesforcetime.com/2026/12/09/salesforce-and-google-cloud-announce-geminiforce/
source: Salesforce Time
source_type: community
date: 2026-12-13
section: agentforce-and-ai
personas:
  - admin
  - architect
  - developer
tags:
  - geminiforce
  - salesforce-in-gemini
  - headless-360
  - slack-gemini-integration
  - tableau-in-gemini
authors:
  - Yumi Ibrahimzade
why_read: You will learn what the Geminiforce partnership includes, which integrations are available now versus in beta or coming soon, and the licensing and permission rules that apply to Salesforce in Gemini.
interest_score: 6
depth_score: 5
novelty_score: 6
utility_score: 5
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Salesforce in Gemini works as a plugin on top of existing Salesforce permissions
  left:
    heading: Before Geminiforce
    points:
      - Work done inside Salesforce or Slack
      - Separate tools for analytics
      - Manual record updates
  right:
    heading: With Geminiforce
    points:
      - Salesforce data in Gemini Enterprise
      - Slack and Gemini in both directions
      - Record changes need approval
  icons:
    - doc
    - robot
image: https://salesforcetime.com/wp-content/uploads/2026/12/image-13.png
also:
  - title: "Google and Salesforce Just Launched Geminiforce: Gemini Now Works Inside Salesforce, Slack and Tableau"
    url: https://dev.to/paullovelace/google-and-salesforce-just-launched-geminiforce-gemini-now-works-inside-salesforce-slack-and-43om
    source: dev.to
held_from: 2026-12-10
---

Salesforce and Google Cloud have announced Geminiforce, an expanded partnership that brings Salesforce, Slack and Tableau into Google's Gemini agent. The article presents it as a further step in Salesforce's Headless 360 vision, letting employees reach business data and run operations from within Gemini without migrating that data.

The announcement covers three integrations. Salesforce in Gemini is built on the Headless 360 MCP Server and is a new enterprise plugin that gives sales staff prebuilt and custom skills. Users can prepare for customer meetings, review pipelines, research accounts, draft follow-up emails and create or update Salesforce records using natural language. Salesforce and Google Cloud also plan to extend this into Google Workspace so sellers can prepare for calls from their calendars and log meeting outcomes in Salesforce.

The Slack and Gemini integration is bidirectional. Users can already search Slack conversations and send messages from Gemini, and mentioning Gemini inside Slack to create Google Docs, Slides, Sheets or Calendar events is due soon. Tableau in Gemini lets users ask questions in natural language and generate visualizations from live Tableau data, respecting Tableau's governance and row-level security.

For admins, the key points are the access rules and availability. Salesforce record changes need employee approval and respect existing Salesforce permissions. Salesforce in Gemini is in beta and requires a Gemini Enterprise subscription, available in Enterprise, Performance, Unlimited and Developer editions. The article also notes that it replaces the earlier Agentforce Sales Agent for Gemini.
