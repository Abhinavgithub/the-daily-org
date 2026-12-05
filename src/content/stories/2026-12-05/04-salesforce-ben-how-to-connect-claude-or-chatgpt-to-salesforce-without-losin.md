---
title: Connecting Claude or ChatGPT to Salesforce while keeping control of data
original_title: How to Connect Claude or ChatGPT to Salesforce Without Losing Control of Your Data
url: https://www.salesforceben.com/how-to-connect-claude-or-chatgpt-to-salesforce-without-losing-control-of-your-data/
source: Salesforce Ben
source_type: community
date: 2026-12-05
section: agentforce-and-ai
personas:
  - admin
  - architect
tags:
  - mcp
  - claude
  - chatgpt
  - hosted-mcp-servers
  - zapier-mcp
  - permission-sets
authors:
  - Ross Collie
why_read: "You will learn how to connect Claude or ChatGPT to Salesforce through MCP, which edition and API prerequisites apply, and the four governance decisions to make first: read versus write, whose permissions apply, approval for writes, and auditing. The piece also covers Zapier MCP for cross-system tasks."
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Setup steps for connecting an assistant to Salesforce through Zapier MCP
  steps:
    - Create a Zapier MCP server for your AI client
    - Connect Salesforce and choose allowed actions
    - Add Slack, Sheets or calendar the same way
    - Add server URL as connector and approve
    - Test read-only, then write on a sandbox
held_from: 2026-12-03
figure_image: /figures/2026-12-05/04-salesforce-ben-how-to-connect-claude-or-chatgpt-to-salesforce-without-losin.png
---

Assistants such as Claude and ChatGPT can now read and update Salesforce records directly through the Model Context Protocol (MCP), removing the manual copy-and-paste step. The article argues that the governance questions of how much an assistant may do, as whom, and across which systems matter more than the setup itself. It notes that 58% of admins in SF Ben's Admin Survey 2026 reported serious concerns about AI and security.

Salesforce Hosted MCP Servers reached general availability in April 2026 for Enterprise Edition and above, including Developer Edition. Admins activate a server in Setup, create an External Client App for OAuth, and add the server URL as a connector. Each user signs in as themselves, so field-level security and Sharing Rules apply. Standard servers include separate read-only and write-only record tools, and custom servers can expose specific flows or Apex actions.

The article sets out four decisions to make before connecting: start with read-only tools, choose the permissions the assistant runs under (a dedicated integration user with a scoped Permission Set rather than an admin login for shared connections), require approval for every write, and plan how changes will be audited, for example through field history tracking, API usage logs or a filterable dedicated user. It observes that the most valuable requests often span Salesforce and other tools such as Slack, spreadsheets and calendars, which multiplies the connections to govern. The options are a separate MCP server per system, a custom orchestrating server, or a hosted server that manages scopes and approvals together.

For a first project, the article recommends read-only account research, meeting follow-up with approval on each write, or lead intake that searches for existing records first to avoid duplicates. It then describes Zapier MCP as one hosted option, with Salesforce access for editions that include API access, and gives four setup steps. Per-user connections run as each person, while a shared server runs as one connected account, so a dedicated integration user is advised.
