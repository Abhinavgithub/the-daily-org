---
title: What the sf project deploy exit codes mean for CI scripts
original_title: "sf project deploy exit codes: what 0, 1, 68 and 69 mean in CI"
url: https://dev.to/diffbridge/sf-project-deploy-exit-codes-what-0-1-68-and-69-mean-in-ci-3j92
source: dev.to
source_type: community
date: 2026-12-14
section: devops
personas:
  - developer
  - admin
tags:
  - sf-cli
  - deploy-exit-codes
  - ci-cd
  - source-deployment
  - sfdx-scripting
authors:
  - Diffbridge
why_read: You will learn what exit codes 0, 1, 68 and 69 signify for sf project deploy, and how to script handling so a job still running is not treated as a failure. You also get the CI flags that matter, with the warning against using --ignore-errors on production.
interest_score: 6
depth_score: 6
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
image: https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Frcmqx6nk5ngck6tsm16f.webp
figure:
  kind: steps
  caption: How a CI script should act on each sf project deploy exit code, in order of the codes
  steps:
    - "Code 0: succeeded, continue"
    - "Code 1: failed or canceled, stop job"
    - "Code 68: partial success, decide deliberately"
    - "Code 69: still running, resume the job"
  icons:
    - check
    - warning
    - search
    - clock
---

A CI job running sf project deploy start has to distinguish a failed deployment from one that is still running, and the exit code is what tells them apart. The post lists the codes the Salesforce CLI documents for the deploy commands in version 2.130.9: 0 for succeeded, 1 for canceled or failed, 68 for partial success, and 69 for in progress, pending or canceling. The author points out two things to watch: code 1 covers both failure and cancellation, so the output needs reading if the difference matters, and 69 is not an error because the deployment keeps running in the org.

The handling for each code is straightforward. Code 0 means continue. Code 1 means stop the job and show the deployment output, and the --junit, --coverage-formatters and --results-dir flags can write test results and coverage to files attached to the run. Code 68 needs a deliberate decision, since partial success is not a clean pass and --ignore-errors can leave a production org inconsistent. Code 69 means the command stopped waiting, not that the deployment stopped, so the job should resume with sf project deploy resume or report it using the job ID.

The post includes a shell example that starts a deployment with --wait 30 and, on code 69, runs resume with --use-most-recent, which only finds jobs started in the past three days. The other flags covered are --wait and --async, --json for machine-readable output, --ignore-warnings for cases such as destructive changes to components missing from the org, and the SF_USE_PROGRESS_BAR=false variable for cleaner logs. The example script was not run against a real org, and the article is written by a vendor of a deployment tool, so the author's own product is mentioned at the end.
