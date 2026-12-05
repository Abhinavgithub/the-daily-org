---
title: Before exposing Salesforce through MCP, review the REST API beneath it
original_title: Before You Put an MCP Server in Front of Salesforce, Check the API Underneath
url: https://dev.to/juanma_garrido_1974/before-you-put-an-mcp-server-in-front-of-salesforce-check-the-api-underneath-5ehh
source: dev.to
source_type: community
date: 2026-12-05
section: architecture
personas:
  - architect
  - developer
  - admin
tags:
  - mcp
  - rest-api
  - oauth
  - api-limits
  - integration-user
  - salesforce-security
authors:
  - Juan Manuel Garrido
why_read: "You will know the three decisions that matter when an MCP server wraps the Salesforce REST API: the user it authenticates as, its API request consumption, and how narrowly each tool is defined. You will also see how to check remaining daily API requests."
interest_score: 7
depth_score: 7
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
held_from: 2026-12-03
figure:
  kind: steps
  caption: The three checks to make on the REST API before exposing Salesforce through MCP
  steps:
    - Choose the integration user the server runs as
    - Measure API calls each tool will consume
    - Narrow each tool to the input it needs
    - Start with read-only tools, add writes later
  icons:
    - person
    - chart
    - code
    - shield
---

An MCP server that talks to Salesforce is usually a thin layer over the same REST API that integrations have used for years. The model calls a tool, and the server turns that call into a GET or POST against the services/data path. MCP standardizes how AI applications discover and use external tools, while the APIs remain the interface that does the work, so the decisions that matter most are made at the API layer.

The first decision is which user the server authenticates as. The server holds an OAuth token for a Salesforce user, and the REST API enforces that user's object permissions, field-level security and sharing. A dedicated integration user with a Permission Set scoped to the objects the tools need is the recommended approach. Running the server with an admin's token gives every tool admin access, whatever its description says.

The second decision is how many API calls the tools will generate. Each tools/call that reaches the REST API counts against the org's API request allocation, measured over a rolling 24 hours and shared with every other integration. An agent that retries or chains several tools can use calls much faster than a nightly sync. The author suggests checking the DailyApiRequests entry in the limits resource, and logging one line per tool call with the tool name to see which tool consumes the allocation.

The third decision is how wide each tool is. A generic run_soql tool that accepts any query is easy to build but hard to control, since anything the integration user can read is one prompt away. A narrow tool, such as one that returns open Cases for a single Account Id, declares what it does and accepts only the input it needs. The server validates the Id format and builds the SOQL itself. The author recommends starting with read-only tools and adding single-record write tools later, noting that Validation Rules, triggers and flows still run on writes.

The article also explains what MCP adds. Without a shared protocol, each AI application needs its own integration with each system. With MCP, a system exposes a server once, and compatible hosts discover the tools through tools/list and call them. The closing question for an architecture meeting is which API the server will call, and as which user.
