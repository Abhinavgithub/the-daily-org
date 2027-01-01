---
title: Real-Time updates for Salesforce, with the expensive eligibility run kept in the nightly batch
original_title: "Real-Time Data in Salesforce: When the Nightly Batch Is the Better Answer"
url: https://dev.to/modernstackmac/real-time-data-in-salesforce-when-the-nightly-batch-is-the-better-answer-2g9b
source: dev.to
source_type: community
date: 2027-01-01
section: architecture
personas:
  - architect
  - developer
  - admin
tags:
  - real-time-data
  - batch-processing
  - event-handling
  - rules-engine-limits
  - snowflake-integration
  - financial-services-cloud
authors:
  - Mac Nosek
why_read: You will learn how to split a real-time request so only the unpredictable events move immediately, while costly recalculations stay on their schedule to avoid run-limit overage. You also get a practical checklist for questioning any real-time requirement before building it.
interest_score: 7
depth_score: 7
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How the payment update is split so only the urgent event runs in real time
  steps:
    - Payment reversal arrives via existing API
    - Event handler writes update to the record
    - "Cheap actions run: SMS, remove from list"
    - Eligibility stays on the nightly batch
  icons:
    - bolt
    - database
    - mobile
    - clock
---

The author was asked to deliver payment updates in real time on a collections build in Financial Services Cloud for a consumer lender. The current path through Snowflake runs about 24 hours behind because the view refreshes only daily. Re-running eligibility on every intraday payment would exceed the rules engine allowance of 10,000 runs a month, since the nightly batch and agent-triggered checks already use about 8,000.

The solution was to split the work. The payment update itself goes real time through event handlers that write data onto the record as it arrives from the loan management system. Cheap downstream actions such as an SMS or removing an account from a list can then follow without rerunning eligibility. Whether eligibility should re-run intraday is a business decision, and the client's data team is checking how often a return would actually change the answer.

A second example covers a monthly debt sale file of about 70 columns, mostly held in Snowflake. Rather than copying those fields into Salesforce, the screen shows the Snowflake export as it stands, and users fix issues in the source system. Two decision steps stay in Salesforce: a maker-checker review before the sale and a sale-day lock that freezes the file and keeps an audit record. The population is limited to about 2% of a portfolio of more than 300,000 loans, so the data team builds the file only for those loans.

The author closes with four questions to ask about any real-time request: what a delay would cost, what the update triggers and whether those actions have limits, whether the urgent part can be a status change or notification instead of a recalculation, and whether Salesforce needs to store the data or only show it. The rule used on the project is that scheduled work runs in the batch and unpredictable events come through the API.
