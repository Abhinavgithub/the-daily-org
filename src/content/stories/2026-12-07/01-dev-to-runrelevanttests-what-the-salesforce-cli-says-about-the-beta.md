---
title: "RunRelevantTests in the Salesforce CLI: What the Beta test level does and does not promise"
original_title: "RunRelevantTests: what the Salesforce CLI says about the beta test level"
url: https://dev.to/diffbridge/runrelevanttests-what-the-salesforce-cli-says-about-the-beta-test-level-3ah4
source: dev.to
source_type: community
date: 2026-12-07
section: devops
personas:
  - developer
  - admin
  - architect
tags:
  - runrelevanttests
  - apex-test-levels
  - salesforce-cli
  - deployment-validation
  - code-coverage
authors:
  - Diffbridge
why_read: You will learn what the CLI help says RunRelevantTests selects, how the 75% per-class coverage rule still applies to it, and how to trial it on a sandbox or validation before trusting it on a production release.
interest_score: 6
depth_score: 6
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: none
image: https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fegbzb4k8lz9qhmr7sxgh.webp
---

The author describes RunRelevantTests as a fifth Apex test level in the Salesforce CLI, alongside NoTestRun, RunSpecifiedTests, RunLocalTests and RunAllTestsInOrg. According to the CLI help for version 2.130.9, it runs only the tests relevant to the files being deployed, with Salesforce choosing them automatically from an analysis of the deployment payload and its dependencies. The level is labelled Beta, so the author advises rechecking the behaviour on your own CLI version.

The coverage rule still applies. Each class and trigger in the package must be at least 75% covered by the executed tests, measured per class and not as the org-wide figure used by RunLocalTests. A class whose tests were not selected can therefore fail a deployment even when the org-wide number looks fine. The help also mentions annotations that can force certain tests to run, but the author has not tested these and does not describe them.

The article gives commands to try the level with start and validate against a sandbox, and recommends validating against production because a validation saves nothing. It suggests comparing the selected tests with those RunLocalTests would run for the same package, and checking per-class coverage rather than only the pass or fail result. It also raises open questions: whether the level is stable enough for a release process, what it selects for a change containing no Apex, and whether a validation qualifies for Quick Deploy. The selection rule is internal to Salesforce and cannot be inspected or changed. The post closes with a promotion for Diffbridge, the author's own tool, which shows the test plan in advance, and the reader should weigh that when comparing the two.
