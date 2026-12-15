---
title: Testing Record-Triggered Flows with winter '27 Flow Test Mode
original_title: How to Test Salesforce Flows with the New Test Mode
url: https://salesforcebreak.com/2026/12/14/flow-test-mode/
source: Salesforce Break
source_type: community
date: 2026-12-15
section: flow-and-admin
personas:
  - admin
  - developer
tags:
  - flow-test-mode
  - record-triggered-flow
  - mock-outputs
  - regression-testing
  - apex-code-coverage
  - winter-27
authors:
  - Meredith Anglin
why_read: You will learn how to build saved Flow Test Mode scenarios with mocked subflow outputs and assertions, and why those tests do not count toward the Apex coverage gate at deployment. The walkthrough shows how to cover each branch of a Record-Triggered Flow before it goes live.
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
image: https://salesforcebreak.com/wp-content/uploads/2026/12/Gemini_Generated_Image_5bnqiz5bnqiz5bnq.jpeg
figure:
  kind: steps
  caption: The walkthrough sequence for building and saving a Test Mode regression test in Flow Builder
  steps:
    - Turn on Flow Test Mode in Process Automation
    - Build a scenario with triggering record
    - Mock the Find On-Call Owner subflow output
    - Run and save the scenario
    - Add assertions and convert to a regression test
    - Cover the unhappy path with more scenarios
  icons:
    - gear
    - flow
    - layers
    - bolt
    - check
    - test
---

Flow Test Mode became generally available in October 2026 after a September beta. It lets admins debug record-triggered and autolaunched flows, save reusable scenarios with their inputs and mocks, add assertions, and see coverage for passing scenarios, all inside Flow Builder. Screen Flows and scheduled flows are not supported, and the feature runs in Lightning Experience in several edition types.

The article separates two deployment gates that flow tests do not satisfy. The 75% rule applies to Apex code, and in production orgs the Process Automation setting "Deploy processes and flows as active" makes active flows also depend on Apex tests meeting a flow coverage percentage tracked through FlowTestCoverage. Declarative Test Mode scenarios earn no credit at either gate, so Apex tests must still be kept for deployment.

The worked example is a Case Escalation flow whose subflow reads a daily on-call schedule, making its output unstable. The author enables Test Mode in a sandbox, builds a scenario with rollback left on, mocks the subflow output to return a test user, runs and saves the scenario, and then converts it to a regression test with assertions on the Update Records element and the Case owner. A second scenario mocks a missing owner to cover the queue branch, and a third uses a Low Priority Case to confirm the subflow never runs.

The closing checklist asks you to cover every Decision outcome, attach assertions to automated scenarios, confirm the tests pass on the version you will activate, check that org data exists in production, and ship FlowTest metadata in the deployment package. The article also notes limits: mocks in beta cover only Actions and Subflows, data silos need Apex to set up, and Salesforce does not enforce Test Mode scenarios at deploy time.
