---
title: A minimal Salesforce CI/CD pipeline for teams of one to three
original_title: "Salesforce DevOps and CI/CD for a Small Team: The Smallest Pipeline That Works"
url: https://dev.to/modernstackmac/salesforce-devops-and-cicd-for-a-small-team-the-smallest-pipeline-that-works-gph
source: dev.to
source_type: community
date: 2026-12-30
section: devops
personas:
  - admin
  - developer
  - architect
tags:
  - ci-cd
  - github-actions
  - salesforce-cli
  - quick-deploy
  - source-tracking
  - devops-center
authors:
  - Mac Nosek
why_read: "You will see the smallest workable Git-based pipeline for a small Salesforce team: a validate-then-quick-deploy workflow, the job ID gotchas, and when a DevOps tool is worth adding. You will also learn the metadata traps that tend to bite small teams."
interest_score: 7
depth_score: 7
novelty_score: 4
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The validate-then-quick-deploy flow the article describes for production changes
  steps:
    - Open a pull request into main
    - Validate against production with RunLocalTests
    - Store the validation job ID
    - Approve the change
    - Quick deploy using the job ID
---

The author runs a small Salesforce shop where no change reaches production by hand. Every change goes through a branch, a pull request, validation and then promotion. For a team of one to three people, they argue the pipeline can be very small: metadata in a Git repo, every pull request validated against production with local Apex tests, and approved changes released as quick deploys using GitHub Actions and the Salesforce CLI.

The starting point is a first commit that captures production as the source of truth. A single GitHub Actions workflow runs on pull requests into main, logs in to production with a JWT Connected App, and runs sf project deploy validate with RunLocalTests. That validates the change without committing it. After approval, a second job runs sf project deploy quick using the stored job ID. The article notes that a validation job ID is valid for 10 days, that --use-most-recent only looks back 3 days so the ID should be passed explicitly, and that sandboxes skip tests by default, so the author uses a dry-run with RunLocalTests for sandbox checks. RunRelevantTests is in beta, so the author would keep production on RunLocalTests for now.

For branching, the author suggests main matching production with short-lived branches, and avoiding a multi-environment chain until two or more people start colliding. Admins can keep building in Setup in a Developer or Developer Pro sandbox with source tracking, retrieve only the changes, and open a pull request, or use DevOps Center for a clicks-based version. Common problems include profiles, which are easier to avoid by moving access into Permission Sets; deletions, which need a destructive changes manifest; sandbox data drift after refreshes, which a seeding script can mitigate; and tests that give false confidence. Agentforce Agent Script files can be handled the same way as Apex.

The author advises starting without a DevOps tool, adding one such as Copado once more people release than can sit in one review or when outsiders need visibility. Most of the effort, they say, goes into getting production into a clean first commit rather than building the pipeline itself.
