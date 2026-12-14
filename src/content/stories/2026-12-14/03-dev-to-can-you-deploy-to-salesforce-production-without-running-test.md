---
title: NoTestRun is not a production option, but some deployments run no tests
original_title: Can you deploy to Salesforce production without running tests?
url: https://dev.to/diffbridge/can-you-deploy-to-salesforce-production-without-running-tests-2hoc
source: dev.to
source_type: community
date: 2026-12-14
section: devops
personas:
  - developer
  - admin
  - architect
tags:
  - sf-project-deploy
  - test-levels
  - runlocaltests
  - quick-deploy
  - production-deployment
authors:
  - Diffbridge
why_read: You will learn why NoTestRun cannot be used to skip tests in production, when the default runs no tests, and three ways to run fewer tests. You will also see why validating first helps.
interest_score: 7
depth_score: 6
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Test levels for a production deployment, as the CLI help describes them
  left:
    heading: Default in production
    points:
      - RunLocalTests if Apex is included
      - No tests if no Apex classes or triggers
      - NoTestRun is not available here
  right:
    heading: Running fewer tests
    points:
      - Validate first, then quick deploy
      - RunSpecifiedTests with --tests
      - RunRelevantTests (Beta)
image: https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2F72cx9cqj9fh4wujhv4p5.webp
---

The short answer to whether you can deploy to Salesforce production without running tests is no, at least not by choosing NoTestRun. According to the Salesforce CLI help for sf project deploy start in version 2.130.9, NoTestRun applies only to development environments such as sandboxes, Developer Edition and trial orgs, where it is the default. For production, RunLocalTests is the default when the deployment includes Apex classes or triggers, and it runs every test in the org except those from installed managed and unlocked packages.

The default depends on package contents rather than on what changed. The author reports that Salesforce's Metadata API documentation says a production package with no Apex classes or triggers needs no tests at the default level. A deployment of only fields, layouts or flows may therefore run none, so the deployment result should be checked before assuming tests will run.

There are three ways to run fewer tests. A check-only validation runs the tests once, and sf project deploy quick deploys a successful validation without running them again. RunSpecifiedTests lets you name the tests with --tests, but each class and trigger in the package must then be covered at 75% by those tests on its own, which is stricter than the org-wide rule. RunRelevantTests, still in beta, has Salesforce select tests from the deployment payload and its dependencies under the same per-class 75% rule.

The author recommends running sf project deploy validate first. It deploys nothing, shows which tests would run and whether per-class coverage holds, and so surfaces a failing class before the release window. The article is written by the team behind Diffbridge, a commercial tool, which the reader should weigh when considering its comparisons.
