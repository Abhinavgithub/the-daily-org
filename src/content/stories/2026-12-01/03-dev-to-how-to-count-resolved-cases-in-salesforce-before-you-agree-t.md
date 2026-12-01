---
title: Counting closed Cases in Service Cloud before agreeing to per-resolution pricing
original_title: How to Count Resolved Cases in Salesforce before You Agree to Pay per Resolution
url: https://dev.to/juanma_garrido_1974/how-to-count-resolved-cases-in-salesforce-before-you-agree-to-pay-per-resolution-26eg
source: dev.to
source_type: community
date: 2026-12-01
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - service-cloud
  - case-object
  - soql
  - case-history
  - pricing-models
  - ai-agents
authors:
  - Juan Manuel Garrido
why_read: You will know three SOQL queries that measure monthly closed Cases by channel, estimate reopen rate from CaseHistory, and the contract definitions to settle before pricing an AI agent per resolution.
interest_score: 6
depth_score: 5
novelty_score: 5
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The three checks to run before agreeing to per-resolution pricing
  steps:
    - Count closed Cases per month by Origin
    - Measure reopen rate from CaseHistory
    - Agree a written definition of resolved
  icons:
    - chart
    - search
    - doc
---

The author, a long-time enterprise software seller, argues that per-resolution pricing for AI agents is a significant shift in how software is sold. Vendors such as Sierra, Fin, HubSpot and Zendesk now charge per resolved conversation or incident. He suggests the first question to ask is how many resolutions you have today, which in Service Cloud usually means closed Cases.

The first query counts closed Cases per month over the last six full months, grouped by Origin. Grouping by channel matters because per-resolution offers often cover only chat, email or messaging, leaving phone cases out. Multiplying each channel's monthly total by the price gives a first estimate of the bill.

The second query looks at CaseHistory, which stores status changes when field history tracking is enabled for Status on Case. Because OldValue and NewValue cannot be filtered in a WHERE clause, the result is exported and filtered in a spreadsheet to find cases moved from a closed status back to an open one. Dividing these reopened cases by the closed total gives a reopen rate. Tracking only records changes from the point it is switched on.

The third step is to agree in writing with the vendor on what counts as resolved. The author lists three points: which statuses count, whether a reopen window stops a returning case being billed twice, and whether a case closed by a human after AI handoff should be billed the same as one the AI resolved alone.
