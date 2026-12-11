---
title: Revenue Cloud Skills Library lets AI coding agents configure products and pricing
original_title: "Introducing the Revenue Cloud Skills Library: Let Your AI Agent Do the Setup"
url: https://www.salesforce.com/blog/introducing-the-revenue-cloud-skills-library/
source: Salesforce Blog
source_type: official
date: 2026-12-11
section: agentforce-and-ai
personas:
  - admin
  - architect
  - developer
tags:
  - revenue-cloud
  - ai-coding-agents
  - skills-library
  - dynamic-revenue-orchestrator
  - headless-toolkit
authors:
  - Annie Wright
why_read: You will learn what the Revenue Cloud Skills Library is, how AI coding agents use its playbooks to configure products, pricing, usage offers and fulfillment, and what human review and testing it still requires.
interest_score: 6
depth_score: 5
novelty_score: 7
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How the agent works through a Revenue Cloud task, with a human approving the plan
  steps:
    - Describe the task to the agent
    - Agent reads the skills playbook
    - Agent proposes the configuration plan
    - Human reviews and approves the plan
    - Agent configures and runs tests
  icons:
    - doc
    - robot
    - layers
    - person
    - test
image: https://play.vidyard.com/oxsaVV9k78fH1gLcwENiV8.jpg
---

Salesforce has released the Revenue Cloud Skills Library, a set of step-by-step playbooks that AI coding agents such as Claude Code, Cursor and Codex can follow to implement and configure Revenue Cloud. The skills capture guidance on what to configure, which dependencies to address first and how to verify the work. The agent runs on top of Salesforce's Headless Toolkit, which provides hosted MCP servers and the Salesforce CLI.

The article gives four example jobs. An agent can read a spreadsheet of products and create the products, pricing, attributes and selling models needed for quoting. It can also reconfigure pricing logic, such as a cost-plus model, and test that quotes reflect it. For usage-based offers, the agent can configure an included-usage allowance with an annual commitment and a fixed rate for extra consumption, then simulate customer usage. For fulfillment, it can set up product relationships and steps in Dynamic Revenue Orchestrator, using an electric bike with separately fulfilled frame, battery and charger as an example.

The library also covers testing and troubleshooting, where agents run test scenarios, analyze configurations, create automated browser tests and recommend fixes. It can spin up a temporary Scratch Org with sample data so teams can evaluate new Revenue Cloud features without touching production. Nothing is configured until a human reviews and approves the plan.

The library is publicly available on GitHub. Scratch Org testing requires access to a Salesforce Dev Hub, and the work requires a properly licensed Salesforce environment with the necessary permissions.
