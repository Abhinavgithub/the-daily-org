---
title: Spring '27 brings ten Flow Builder and Screen Flow changes to know about
original_title: 10 New Salesforce Flow Features in Spring ’27
url: https://www.salesforceben.com/10-new-salesforce-flow-features-in-spring-27/
source: Salesforce Ben
source_type: community
date: 2026-12-26
section: flow-and-admin
personas:
  - admin
  - developer
tags:
  - salesforce-flow
  - spring-27
  - flow-builder
  - flow-test-mode
  - scheduled-flows
  - screen-flow
authors:
  - Tom M
why_read: You will learn which Spring '27 changes affect Flow Builder, Scheduled-Triggered Flows, Screen Flows and Flow Test Mode, including the new daily run limits and how to test Wait elements and record collection inputs.
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: numbers
  caption: Scheduled-Triggered Flow interview limit per day in Spring '27, up from 250,000
  numbers:
    - value: 500,000
      label: Interviews per day, or 200x user licenses if greater
    - value: 200x
      label: User licences multiplier for the daily limit
  icons:
    - flow
    - clock
image: https://www.salesforceben.com/wp-content/uploads/2026/12/image-eeb39c74.png
also:
  - title: "Salesforce Spring ’27: 10 New Flow Builder Features Every Admin and Architect Should Know"
    url: https://salesforcecodex.com/salesforce/salesforce-flow-features-spring-27/
    source: SalesforceCodex
held_from: 2026-12-23
figure_image: /figures/2026-12-26/01-salesforce-ben-10-new-salesforce-flow-features-in-spring-27.png
---

The author works through ten changes to Salesforce Flow in the Spring '27 release, drawing on the release notes. The first concerns data access: the Get Records element can now output a Map, with one field used as a key, so developers no longer need to loop through a collection to find a record. Scheduling changes follow. Scheduled-Triggered Flows can run up to half a million interviews a day, or 200 times the number of user licenses, whichever is greater, and the shared daily limit for scheduled and asynchronous paths rises to the same figure. Schedules also gain monthly, yearly and custom weekly options, so a flow can be set to run only on certain weekdays without a Formula Field to check the day.

The next group covers building and running flows. Scheduled or other flows can be enabled or disabled by an Invocable Action from inside another flow, which the author suggests for switching off a flow once a campaign ends. Dynamic path spacing is coming to Flow Builder to make better use of canvas space, though the author did not yet have it in their org. Screen Flows called from Quick Actions can be given a modal width, and their screens can be edited in a side panel so the canvas stays visible. Flows can also be saved while components still have errors.

The final changes concern support and testing. Flow error emails now start with the org name and Id, with sandbox names included for sandbox errors, and the subject says whether the error was handled. In Flow Test Mode, which is on by default in Spring '27, a Wait element can be given a mock output so testing does not pause, and a record collection can be supplied as a test input. The author also notes a redesigned Process Automation Settings page with collapsible sections.
