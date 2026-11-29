---
title: When Salesforce runs Apex tests on a deployment, and how to run fewer
original_title: When does Salesforce run Apex tests on a deployment, and how do you run fewer?
url: https://dev.to/diffbridge/when-does-salesforce-run-apex-tests-on-a-deployment-and-how-do-you-run-fewer-3njm
source: dev.to
source_type: community
date: 2026-11-29
section: devops
personas:
  - admin
  - developer
  - architect
tags:
  - apex-tests
  - metadata-api
  - test-levels
  - run-specified-tests
  - quick-deploy
authors:
  - Diffbridge
why_read: You will learn which test levels Salesforce applies by default, the coverage rules that constrain RunSpecifiedTests, and five practical ways to shorten production deployments. The post also flags that one Flow-related default is not yet verified in production.
interest_score: 7
depth_score: 7
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How Salesforce decides which Apex tests to run on a production deployment
  steps:
    - Check whether the package contains Apex or Flows
    - Pick a test level or accept the default
    - Apply the 75% coverage rule
    - Quick deploy a validated package
  icons:
    - search
    - test
    - check
    - rocket
figure_image: /figures/2026-11-29/05-dev-to-when-does-salesforce-run-apex-tests-on-a-deployment-and-how.png
---

Apex tests are usually the slowest part of a Salesforce deployment to production. The article lists the test levels the Salesforce CLI offers: NoTestRun, RunSpecifiedTests, RunLocalTests, RunAllTestsInOrg and RunRelevantTests, the last still in beta. When no level is chosen, the default depends on the target: sandboxes and Developer Edition orgs run no tests, while production runs all local tests if the package contains Apex classes or triggers. The author notes that Flows set to activate on deployment also count, which is a common cause of unexpectedly slow deployments.

The coverage rules decide whether a production deployment can pass. With RunLocalTests or RunAllTestsInOrg, the org needs at least 75% Apex coverage overall and every test that runs must pass. With RunSpecifiedTests, each Apex class and trigger in the package needs 75% coverage on its own from the named tests, so a class with no selected test fails even when a full run would have passed.

The article gives five ways to run fewer tests: keep unchanged Apex out of the package, deploy only the differences from the target, specify tests while checking per-class coverage, consider RunRelevantTests with its beta limits in mind, and validate ahead then quick deploy within 10 days. It also suggests shipping configuration separately from code, since a package with no Apex needs no tests at the default level. The author tested check-only deployments against a Developer Edition org only, so the Flow default has not been confirmed in production. The post closes by describing how the Diffbridge tool's Smart test level automates these choices.
