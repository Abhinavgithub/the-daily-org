---
title: Salesforce spring '27 Sales updates and the retirements admins must plan for
original_title: Top Salesforce Spring ’27 Features for Sales
url: https://www.salesforceben.com/top-salesforce-spring-27-features-for-sales/
source: Salesforce Ben
source_type: community
date: 2026-12-23
section: releases
personas:
  - admin
  - architect
tags:
  - spring-27
  - pipeline-inspection
  - momentum
  - agentforce-prospecting
  - microsoft-graph
  - salesforce-to-salesforce
authors:
  - Ross Collie
why_read: You will learn what Spring '27 changes in Pipeline Inspection, Momentum, Agentforce Engagement and Agentforce Prospecting, and which retirements and Microsoft 365 authentication changes have deadlines. The retirement dates are the part most admins must act on.
interest_score: 8
depth_score: 7
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
image: https://www.salesforceben.com/wp-content/uploads/2026/12/sales_spr27_1.webp
figure:
  kind: timeline
  caption: Key dates for the Salesforce retirements and migrations that admins must plan around
  events:
    - when: October 2026
      label: Microsoft retires Exchange Web Services
    - when: 30 January 2027
      label: Salesforce for Outlook stops working
    - when: February 2027
      label: Activity 360 Reporting retires
  icons:
    - warning
    - clock
    - chart
---

Spring '27 adds several enhancements to Pipeline Inspection and Forecasting. Admins can now tune the thresholds and priorities behind Basic Deal Insights rather than only switching insights on or off. New AI-powered Deal Insights flag roadblocks such as missing approvals, contract delays and switching costs inside Pipeline Inspection and Forecasts, and are on by default for organizations already using Deal Insights. Custom Deal Insights can be built from Flow logic or from generative AI analysis of sales conversations. A Pipeline Agent can suggest a forecast category with its reasoning, though the rep makes the final choice. This feature requires an Enterprise or Unlimited Edition with the Agentforce for Sales add-on, or Agentforce 1 Edition.

Momentum, recently acquired by Salesforce, captures sales calls, meetings and emails, and surfaces customer concerns, buying signals, competitor mentions and next steps in Salesforce. Admins can connect Google Workspace and Zoom with one organization-wide authorization, and Momentum Capture can now run alongside Einstein Activity Capture so users can be moved over gradually. Users switching to Momentum must reconnect their Google or Microsoft accounts or their email and calendar data will not sync. Admins can also test Autopilot field updates interactively before enabling them, instead of waiting overnight for a run.

Agentforce Engagement offers a Pay per Lead Worked pricing model alongside Pay per Action, and custom engagement rules let agents follow instructions from the first matching rule in numerical order. Agentforce Prospecting can require human approval before creating Prospect records, assign Prospects to a Queue, and show an Agent Activity view of each run.

The article also flags two migrations. Microsoft is retiring Exchange Web Services in October 2026, so Inbox and Einstein Activity Capture must move to Microsoft Graph with Azure admin approval and user reconnection. Activity 360 Reporting, Activity Metrics and the Activities Analytics Dashboard retire in February 2027, with email to be synced as Salesforce Activity records. Salesforce to Salesforce is retired and needs migration to a recommended alternative, and Salesforce for Outlook stops working on 30 January 2027, earlier than originally planned.
