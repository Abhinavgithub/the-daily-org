---
title: Hosted MCP servers versus a local MCP Server for Salesforce AI agents
original_title: Safer AI Agents with MCP, Identity, Access, and Tracing
url: https://developer.salesforce.com/blogs/2026/12/safer-ai-agents-with-mcp-identity-access-and-tracing
source: Salesforce Developers Blog
source_type: official
date: 2026-12-23
section: agentforce-and-ai
personas:
  - developer
  - architect
  - admin
tags:
  - mcp
  - agent-identity
  - agent-access
  - agent-tracing
  - hosted-mcp-servers
  - oauth-pkce
authors:
  - Alba Rivas
why_read: You will learn how the same escalation agent differs when built as a local MCP server over the REST API versus a Salesforce Hosted MCP Server, and what Agent Identity, Agent Access and Agent Tracing add on each path. You will also see the roadmap items due for December 2026 to February 2027.
interest_score: 8
depth_score: 8
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Path A and Path B differ mainly in who builds and maintains the tool layer
  left:
    heading: "Path A: local MCP server"
    points:
      - Built and hosted by you
      - Calls the REST API directly
      - Sign-in handled by the CLI
      - Tool changes need code and redeploy
  right:
    heading: "Path B: hosted MCP server"
    points:
      - Runs inside Salesforce
      - Reuses standard tools
      - Salesforce handles sign-in
      - Tools changed in Setup
  icons:
    - code
    - cloud
image: https://d259t2jj6zp7qm.cloudfront.net/images/20261222081201/SingleHeadshot-20-e1797955934868.png?w=1000
figure_image: /figures/2026-12-23/03-sf-developers-safer-ai-agents-with-mcp-identity-access-and-tracing.png
---

The author builds one agent task two ways for a support rep working in Claude Code: escalating an open Case to High priority with a recorded reason. Both paths use OAuth 2.0 with PKCE so every call runs as the signed-in user, rather than through a shared integration user, which would give everyone the same access.

Path A is a local MCP server written in Python that calls the REST API, with an Apex invocable action enforcing the business rule that closed Cases cannot be escalated. Path B registers a custom Hosted MCP Server in Setup, adds the standard soqlQuery tool and the same Apex action, and lets Salesforce run the server and handle sign-in. Both paths are configured with an agent identity, scoped by Agent Access, and traced in Agent Tracing (Beta).

The tests show the platform enforces sharing, object permissions and field-level security on both paths, and traces show the operations running as the user through the registered agent. The difference lies in the tool layer. Path A requires building, hosting, securing and maintaining the server and redeploying code to change tools, while Path B offers reusable standard tools, per-user sign-in and changes through Setup. Path A's traces show REST calls but not the author's own tool names. The article also notes that direct REST calls remain right for deterministic jobs such as ETL and batch loads.

The closing section lists upcoming features, including the Salesforce MCP Server, SSO for agents, UI validation for agent writes, skills over MCP, and tool access control by Profile and Permission Set, with dates from December 2026 to 2027.
