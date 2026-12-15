---
title: Connecting an AI agent to hosted MCP servers through the Headless Toolkit App
original_title: How to Connect an AI Agent to Salesforce Hosted MCP Servers Using the Headless Toolkit App
url: https://salesforcetime.com/2026/12/14/how-to-connect-an-ai-agent-to-salesforce-hosted-mcp-servers-using-the-headless-toolkit-app/
source: Salesforce Time
source_type: community
date: 2026-12-15
section: agentforce-and-ai
personas:
  - admin
  - developer
  - architect
tags:
  - mcp-server
  - headless-toolkit
  - agent-identity
  - external-client-app
  - oauth-scope
authors:
  - Yumi Ibrahimzade
why_read: You will learn why the mcp_api scope is gone from new External Client Apps and how to register an agent in the Headless Toolkit App so your MCP client can connect. You will also know the usage-based billing requirement and the December 8, 2027 deadline for older connections.
interest_score: 8
depth_score: 7
novelty_score: 8
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How to register an agent and connect it to a hosted MCP server
  steps:
    - Assign Manage Headless Toolkit Permission Set
    - Register agent in Headless Toolkit App
    - Copy Consumer Key and Secret
    - Add MCP server URL to MCP client
    - Send a test request in the chat
image: https://salesforcetime.com/wp-content/uploads/2026/12/image-24.png
figure_image: /figures/2026-12-15/04-salesforce-time-how-to-connect-an-ai-agent-to-salesforce-hosted-mcp-servers.png
---

Salesforce stopped letting you add the mcp_api OAuth scope to new, manually created External Client Apps from December 8. If you try to save an app with it, the org returns an error, and the scope no longer appears under Available OAuth Scopes. The author explains that this is intentional: new connections must go through the Headless Toolkit App, which creates the External Client App in the background and applies agent security settings.

To register an agent, an admin first assigns the Manage Headless Toolkit Permission Set, which bundles the Access Headless Toolkit, Manage Agent Identity and View Agent Observability user permissions. The registrant then opens the app from the App Launcher, starts registration, names the agent, sets its owner, and chooses whether it runs on a provider's server or on a user's local machine. They keep the With Salesforce (OAuth) option and enter the redirect URL from the agent provider's documentation. A Permission Set can optionally restrict who may use the agent, and a scope can narrow which objects and fields it reaches; without a scope the agent can do anything the user can.

Next, the consumer key and secret are copied from Agent Identity, under the Authentication section, after verifying identity. The hosted MCP server URL and these credentials are then added to the MCP client, and a test request is sent. In a production org, registering an agent requires usage-based billing. The Salesforce MCP Server and the Metadata Grounding MCP Server both require a registered agent, and the author notes that dedicated agent identities let Salesforce meter AI-driven interactions separately from traditional API integrations.

Existing External Client Apps that use the MCP scope keep working, but after December 8, 2027 Salesforce blocks them and only registered agents can connect, with a warning shown on the MCP Servers page in Setup. If the Headless Toolkit App cannot be found, the user probably lacks the Manage Headless Toolkit Permission Set, and production registration also needs Flex Credits and Digital Wallet access.
