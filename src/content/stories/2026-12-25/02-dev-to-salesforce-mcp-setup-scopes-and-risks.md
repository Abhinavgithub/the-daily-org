---
title: Setting up Salesforce MCP with Read-Only Access and scoped permissions
original_title: "Salesforce MCP: setup, scopes and risks"
url: https://dev.to/aiagentengineering/salesforce-mcp-setup-scopes-and-risks-4bil
source: dev.to
source_type: community
date: 2026-12-25
section: architecture
personas:
  - admin
  - architect
  - developer
tags:
  - salesforce-hosted-mcp
  - sobject-reads
  - agent-access
  - headless-toolkit
  - oauth-scopes
authors:
  - Manveer Chawla
why_read: You will know how to enable the SObject Reads hosted MCP server, register an agent identity, and restrict what an AI client can read. You will also see the cost model and the main risks to control.
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
---

Salesforce MCP lets AI clients reach Salesforce data and operations through Salesforce Hosted MCP Servers using the Model Context Protocol. The article recommends starting with the SObject Reads server in a sandbox, restricting who can authorize the connection, and limiting objects and fields before adding any write tools. It notes that the managed Salesforce in ChatGPT and Claude experiences use separate setup paths, and that the local Salesforce DX MCP package reached end of life on November 2, 2026.

The setup covers activating the server from API Catalog, using the sandbox or production endpoint, and registering an agent identity through the Headless Toolkit, which creates the External Client App automatically. The author advises requiring a pilot Permission Set so that only approved users can authorize the agent, and using Agent Access scopes to allow Read on Account while blocking Create, Edit and Delete. These scopes do not filter individual records, and Tasks, Events and setup objects fall outside them, so sharing and user permissions still decide what is visible.

The article walks through client configuration for a custom Claude connector, Claude Code, Cursor and Postman, with the callback URLs and OAuth settings for each. It also covers pricing: pooled monthly Agent Action allowances by edition, Standard and Advanced action rates, and the fact that refused writes can still consume an action. Legacy ECA refresh tokens have a migration deadline of December 8, 2027, and the older Headless 360 beta endpoint retires on March 8, 2027.

Finally, it covers verification and risk. Testing uses a synthetic Account and a Postman OAuth setup, with separate checks that excluded fields and records stay hidden and that the read tools expose no write operations. Hostile text in record fields, unintended writes, long-lived credentials and system-mode automation are listed as the main risks, with controls for each, and the API logs can be filtered by SALESFORCE_HOSTED_MCP to audit hosted MCP traffic.
