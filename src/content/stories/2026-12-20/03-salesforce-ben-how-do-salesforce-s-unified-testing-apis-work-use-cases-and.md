---
title: Using the Test Discovery and Test Runner APIs to run Apex and Flow tests together
original_title: How Do Salesforce’s Unified Testing APIs Work? Use Cases and Best Practices
url: https://www.salesforceben.com/how-do-salesforces-unified-testing-apis-work-use-cases-and-best-practices/
source: Salesforce Ben
source_type: community
date: 2026-12-20
section: devops
personas:
  - developer
  - admin
  - architect
tags:
  - unified-testing-api
  - test-discovery-api
  - test-runner-api
  - apex-tests
  - automated-flow-testing
authors:
  - Ross Collie
why_read: You will learn how the Test Discovery and Test Runner REST resources list and run Apex and Flow tests, including the asynchronous mixed-run pattern. The article also lists five places where a Developer Edition org differed from the v65.0 documentation.
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: none
image: https://www.salesforceben.com/wp-content/uploads/2026/12/testapi1.webp
held_from: 2026-12-17
---

The Test Discovery and Test Runner APIs are Tooling API REST resources that let a single client find and run both Apex test classes and automated Flow tests. Previously these two kinds of test sat in disconnected tools. They have been available from Winter '26 (API v65.0) in Enterprise, Performance, Unlimited and Developer editions.

The Test Discovery API is a single GET request that lists test classes and Flow tests in one response, with paging, a namespace filter and a signature that signals when the test set has changed. The author notes that private test classes are hidden unless showAllMethods=true is passed on the versions where that parameter is accepted, and that the documented Flow-only namespace filter was rejected in the demo org, so filtering has to happen locally.

The asynchronous Test Runner queues one job that can hold Apex and Flow tests together and returns a job Id to poll. The results are then read from ApexTestRunResult and ApexTestResult. The synchronous Test Runner returns results inline but accepts methods from only one class per call, and it reports coverage for both Apex classes and Flows in the same response.

The article closes with a table of the observed differences from the documentation, such as a lowercase flowtesting namespace and a bare job Id string in the asynchronous response, and recommends reading names from the discovery response, pinning the API version and polling until a run completes.
