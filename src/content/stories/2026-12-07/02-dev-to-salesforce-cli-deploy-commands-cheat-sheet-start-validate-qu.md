---
title: "Salesforce CLI Deploy commands: What each of the six does and how a release uses them"
original_title: "Salesforce CLI deploy commands cheat sheet: start, validate, quick, report, cancel, resume"
url: https://dev.to/diffbridge/salesforce-cli-deploy-commands-cheat-sheet-start-validate-quick-report-cancel-resume-20k6
source: dev.to
source_type: community
date: 2026-12-07
section: devops
personas:
  - developer
  - admin
  - architect
tags:
  - salesforce-cli
  - deployment
  - quick-deploy
  - validation
  - test-levels
authors:
  - Diffbridge
why_read: You will know what each of the six sf project deploy commands does, which flags matter, and the four-command order for a production release using validate and Quick Deploy. The article also notes job ID lifetimes and the limits of --use-most-recent.
interest_score: 6
depth_score: 7
novelty_score: 4
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: A production release sequence using the deploy commands, in order
  steps:
    - Validate with the test level needed
    - Report the validation status
    - Quick deploy inside the window
    - Cancel if it hangs or changes
  icons:
    - check
    - search
    - rocket
    - warning
image: https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fd0i57cm5gu8h2b3gjzon.webp
---

The Salesforce CLI provides six sf project deploy commands, and the article sets out what each one does: start deploys metadata, validate runs a check-only deployment that returns a job ID, quick deploys a previously validated deployment, report shows status, cancel stops an unfinished operation, and resume re-attaches to an operation and updates source tracking. The author checked the reference against CLI version 2.130.9 and advises running --help on your own version, since flags change.

The article covers the deploy start flags in detail: source-dir, metadata and manifest for choosing what to deploy, test-level and tests for Apex testing, dry-run for validation without saving, and the destructive-change, junit and results-dir options. It also explains that validate always runs tests because NoTestRun is not an accepted value there, and that a validation job ID is valid for 10 days.

Quick Deploy skips Apex tests because they ran during validation, and the validated deployment must have succeeded. The article notes it is meant for production orgs and does not support source tracking, and that --use-most-recent only finds jobs from the past three days, so older validations need --job-id. It then gives a four-command production release sequence: validate before the window, report to check, Quick Deploy inside the window, and cancel if needed.

The piece closes by pointing to related posts on test levels and a commercial queueing tool from its author, which the reader should weigh as a vendor's own product.
