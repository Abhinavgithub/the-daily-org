---
title: Setting up Flex credit usage Alerts with a scheduled Flow template
original_title: How to Set Up Consumption Threshold Alerts With Flow
url: https://salesforcetime.com/2026/12/26/how-to-set-up-consumption-threshold-alerts-with-flow/
source: Salesforce Time
source_type: community
date: 2026-12-27
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - consumption-threshold-alerts
  - flex-credits
  - digital-wallet
  - record-triggered-flow
  - scheduled-flow
authors:
  - Yumi Ibrahimzade
why_read: "You will learn where to see Flex Credit consumption, how the Consumption Threshold Alerts template works, and how to change its recipients and thresholds. You will also know its limits: it only warns, it runs daily, and it works only in production."
interest_score: 7
depth_score: 6
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: none
image: https://salesforcetime.com/wp-content/uploads/2026/12/image-49.png
---

Consumption-based pricing means usage can grow unnoticed. Agentforce actions draw on Flex Credits, and the article notes that when credits run out, processes keep running and the extra usage is billed at the contracted rate in arrears. Unused credits do not roll over, so the author argues that admins need to watch usage early.

Usage can be checked in Digital Wallet, which needs the View Consumption permission, but the data refreshes during the day and can lag, so checking it by hand is easy to forget. Salesforce provides a Consumption Threshold Alerts flow template: a Schedule-Triggered Flow that runs once a day by default. It uses a Compute Consumption action to get usage and entitlements, and a Create Consumption Alerts action to notify users when a threshold is crossed. By default it alerts System Administrator profile users at 50, 70, 80, 85, 90, 95 and 100 percent, and repeats the 100 percent alert daily.

To set it up, open the template from Setup under Flows, review the Get Users filter to limit recipients, and edit the Assign Thresholds element to add or remove values, keeping 100. Set the schedule in the Start element, then save and activate. The article notes that from the Spring '27 release the flow can also run monthly or yearly.

The author lists caveats: alerts only warn and do not stop processes, the daily schedule and data lag can delay them, and if usage passes two thresholds between runs only the higher one is sent. The flow works only in production, not in Sandboxes.
