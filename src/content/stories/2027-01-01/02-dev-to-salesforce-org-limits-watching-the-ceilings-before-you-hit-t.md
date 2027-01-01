---
title: Monitoring Salesforce org limits before they become incidents
original_title: "Salesforce Org Limits: Watching the Ceilings Before You Hit Them"
url: https://dev.to/rohanmehta/salesforce-org-limits-watching-the-ceilings-before-you-hit-them-2893
source: dev.to
source_type: community
date: 2027-01-01
section: architecture
personas:
  - admin
  - architect
  - developer
tags:
  - org-limits
  - api-limits
  - data-storage
  - governor-limits
  - monitoring
  - batch-apex
authors:
  - Rohan Mehta
why_read: You will know which Salesforce limits tend to creep up unnoticed, how to check them in Setup, and the design habits and alert thresholds that keep an org under its ceilings.
interest_score: 6
depth_score: 5
novelty_score: 3
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The monthly routine for watching Salesforce org limits before they become incidents
  steps:
    - Check storage under Company Information
    - Check rolling API usage in the API usage view
    - Record the numbers monthly to see the trend
    - Ask whether growth is real value or junk
    - Ask whether the workload can be batched
    - Name an owner for each limit
    - Alert admins at 75 and 90 percent
  icons:
    - database
    - chart
    - doc
    - search
    - clock
    - person
    - warning
---

Most Salesforce orgs fail slowly rather than dramatically. Integrations start erroring at month-end or a nightly job stops finishing, and only then does someone discover a limit was crossed weeks earlier. The article treats org limits as the operating envelope of the CRM and argues they should be watched on a schedule rather than checked after an incident.

The article identifies the limits that tend to bite first. API requests draw from a rolling 24-hour pool shared by every integration and Connected App, so a new polling sync can exhaust it and break unrelated tools. Data and file storage grows gradually through records, attachments and email history, which is why it often crosses 90 percent during an ordinary quarter. Async and scheduled jobs such as Batch Apex, scheduled Flows and Queueable jobs have daily ceilings that a fan-out automation can exhaust, starving important syncs. Email and notification volume limits are usually discovered during a campaign launch.

For monitoring, the author suggests checking storage under Company Information in Setup and the API usage view, recording the numbers monthly so a trend line shows when a ceiling will be reached. For each limit approaching its threshold, ask whether the growth is real business value or junk such as duplicates and test data, whether the workload can be batched, scheduled off-peak or made event-driven rather than polled, and who owns the limit.

The design advice is to bulkify code so one query serves many records, to archive old Cases, closed Activities and attachments under a documented retention policy, and to run a scheduled check that alerts an admin channel at 75 and 90 percent of key limits. The article's conclusion is that teams who review these numbers on a calendar avoid the outages that come from meeting limits during an incident.
