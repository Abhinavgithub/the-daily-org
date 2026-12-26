---
title: How MCP Apps bring interactive interfaces to AI chat and what Salesforce has committed to
original_title: The Salesforce Professional’s Guide to MCP Apps
url: https://www.salesforceben.com/the-salesforce-professionals-guide-to-mcp-apps/
source: Salesforce Ben
source_type: community
date: 2026-12-26
section: agentforce-and-ai
personas:
  - developer
  - architect
  - admin
tags:
  - mcp-apps
  - model-context-protocol
  - agentforce-360
  - sandboxed-iframe
  - claude-integration
authors:
  - Ross Collie
why_read: You will learn what MCP Apps are, how their sandboxed iframe and host-controlled permissions work, which AI tools support them, and how Salesforce has begun adopting them through Slack and Claude.
interest_score: 6
depth_score: 6
novelty_score: 6
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The four stages of the MCP App flow, from preload to bidirectional communication
  steps:
    - UI preloading via ui:// resource
    - Resource fetch of the HTML
    - Sandboxed rendering in an iframe
    - Bidirectional communication with host
held_from: 2026-12-23
---

MCP Apps extend the Model Context Protocol so that AI tools can return interactive HTML interfaces, such as dashboards, forms or visualizations, inside a chat or other surface. The article presents them as a step beyond MCP responses that were mostly static text, images or structured data. It argues that MCP Apps stay within the conversation, can call MCP tools for fresh data without the extra APIs and state management a separate web app would need, and can delegate actions to the host's connected abilities.

The article walks through the flow in four stages: UI preloading, where the tool points to a ui:// resource the host can load before the tool is called; resource fetch, where the host retrieves the HTML from the server; sandboxed rendering, where the HTML runs in an isolated iframe; and bidirectional communication, where the app can request tool calls, send messages, update the model's context and receive data. The security model is central. The sandboxed app cannot read the parent page's DOM, cookies or local storage, cannot navigate the parent page and cannot run scripts in the parent context. The host decides what MCP capabilities each app may use and passes on only a subset of its own permissions.

For Salesforce builders, the article notes that Claude, ChatGPT, VS Code, GitHub Copilot, Microsoft 365 Copilot, Goose, Postman and others support MCP Apps, and that many Salesforce users already work in these tools. It records that in February 2026 Salesforce announced MCP Apps support, beginning with a Slack MCP expansion in Claude that lets permissioned users access Slack data there and share outputs back to Slack. An Agentforce 360 expansion was announced for later and the article mentions the Sales Cloud in Claude plugin on AgentExchange. It also says Salesforce has not confirmed whether AIforce in Slackforce, Claudeforce or Agentforce Coworker uses the MCP App model.
