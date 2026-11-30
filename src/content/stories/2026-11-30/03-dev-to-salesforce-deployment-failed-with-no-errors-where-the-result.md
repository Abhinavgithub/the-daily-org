---
title: Where the Metadata API deployment result keeps its errors and coverage warnings
original_title: Salesforce deployment failed with no errors? Where the result keeps them
url: https://dev.to/diffbridge/salesforce-deployment-failed-with-no-errors-where-the-result-keeps-them-1af5
source: dev.to
source_type: community
date: 2026-11-30
section: devops
personas:
  - developer
  - admin
tags:
  - metadata-api
  - deployment
  - checkdeploystatus
  - run-tests-result
  - code-coverage
authors:
  - Diffbridge
why_read: You will know which fields of the deployment result hold component errors, test failures and coverage warnings, and why a deployment can fail with an empty componentFailures list. The post also gives a checklist for diagnosing a failed deployment.
interest_score: 7
depth_score: 7
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Where to look when a deployment fails with no component errors
  steps:
    - Set includeDetails to true
    - Check componentFailures
    - Check runTestResult failures
    - Check runTestResult codeCoverageWarnings
  icons:
    - gear
    - search
    - test
    - shield
image: https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Ftvkme77gyk8icgn6l6mx.webp
figure_image: /figures/2026-11-30/03-dev-to-salesforce-deployment-failed-with-no-errors-where-the-result.png
---

A failed Metadata API deployment often reports no component errors because the cause sits in another part of the result. The post explains the result layout, using Salesforce's documentation. The overall outcome is in the DeployResult returned by checkDeployStatus(), but the detail is in its details field, which is only populated when includeDetails is set to true.

The details hold componentFailures and componentSuccesses, each a list of DeployMessage entries, plus runTestResult and retrieveResult where applicable. Each DeployMessage is typed as Warning or Error, a distinction that did not exist before API version 18.0, when every problem stopped the deployment. While a deployment is running, only componentFailures is filled in; the other fields appear after it finishes, so a mid-run check can show failures with no test results yet.

Test-side problems sit one level further down, in runTestResult. Failing tests are listed in its failures, and coverage problems in codeCoverageWarnings. A deployment can therefore fail with componentFailures empty and no test failing, for example when a class is not covered under a RunSpecifiedTests run. The post closes with a checklist: confirm includeDetails was set, check componentFailures, then check runTestResult failures and coverage warnings, make sure the deployment has finished, and compare the package's classes with the classes the named tests cover.

The post also notes that the component lists moved from the deployment result into details, a change Salesforce says took effect in API version 29.0, so older scripts may look in the wrong place.
