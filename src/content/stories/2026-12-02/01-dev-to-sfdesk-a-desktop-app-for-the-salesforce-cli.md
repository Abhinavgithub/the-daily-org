---
title: sfDesk, a free desktop app that puts the Salesforce CLI behind buttons
original_title: "sfDesk: A Desktop App for the Salesforce CLI"
url: https://dev.to/ahmadezzat/sfdesk-a-desktop-app-for-the-salesforce-cli-182k
source: dev.to
source_type: community
date: 2026-12-02
section: devops
personas:
  - developer
  - admin
tags:
  - salesforce-cli
  - desktop-app
  - sfdesk
  - open-source
  - scratch-orgs
  - code-analyzer
authors:
  - Ahmad Ezzat
why_read: You will learn what sfDesk offers for org connections, querying, Apex, deployments, and org health, and how it keeps credentials and commands safe. It is useful if you want a GUI over the sf CLI.
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: none
image: https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto/https%3A%2F%2Fdev-to-uploads.s3.us-east-2.amazonaws.com%2Fuploads%2Farticles%2Fv47tc1wpicd1hl5nmqxx.webp
---

The author built sfDesk, a desktop app for macOS and Windows that wraps the Salesforce CLI in buttons instead of commands. It is free, open source under Apache 2.0, and released as version 0.1.0. It shows every org the computer is signed in to, grouped by type, and provides a page for everyday jobs such as querying data, running Apex, reading debug logs, running tests, deploying, building packages and checking org health.

The app follows three rules. Every action is a labelled button, with an option to display the underlying sf command. Queries only read, and production orgs ask for confirmation before Apex runs, record edits and deploys. Validation, which changes nothing, does not prompt. Most pages act on the active connection, which is separate from the CLI's default org.

The feature set covers connection management, Scratch Org creation and pools, a query editor with autocomplete and a Schema view, record editing with a preview of changes, and CSV, Excel or JSON import and export through the Bulk API. Apex and test pages include anonymous Apex, coverage views and log insights. Deploy and Retrieve offers a diff before any change, and Code Analyzer runs several engines. Org Info includes a Security Health Check view and an org comparison.

On security, sfDesk says it stores no passwords or tokens, runs only a fixed set of commands without a shell, and sends no data elsewhere beyond update checks. Exported sign-ins are encrypted with a password you choose. The app is built with Tauri 2, a Rust core and a React and TypeScript interface.
