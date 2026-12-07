---
title: Salesforce MCP Server exposes org data and skills to external AI agents
original_title: Why Customers Choose Salesforce MCP
url: https://www.salesforce.com/blog/salesforce-mcp/
source: Salesforce Blog
source_type: official
date: 2026-12-07
section: agentforce-and-ai
personas:
  - architect
  - developer
  - admin
tags:
  - salesforce-mcp
  - model-context-protocol
  - agentic-identity
  - skills
  - headless-toolkit
authors:
  - Amanda Lane
why_read: "You will learn what the GA Salesforce MCP Server offers: its five tools, the skills it serves, and how Agent Scopes, Agentic Identity and agentic validation control what external clients can write to your org."
interest_score: 7
depth_score: 5
novelty_score: 6
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: parts
  caption: The five tools the Salesforce MCP Server exposes to external clients
  whole: Salesforce MCP Server
  parts:
    - Discover
    - Describe
    - Dispatch
    - Dispatch Read Only
    - Display
  icons:
    - search
    - doc
    - bolt
    - shield
    - layers
image: https://www.salesforce.com/blog/wp-content/themes/salesforce-blog/dist/images/offer-block/offer-illustration-layout-one.png
held_from: 2026-12-04
---

Salesforce has made its MCP Server generally available, giving external AI clients a route into the org. The server provides five tools: Discover, which runs semantic search across skills and org metadata; Describe, which returns the full text of a skill; Dispatch, which executes changes; Dispatch Read Only, which executes without writes; and Display, which renders Headless Experience Layer widgets. Through it, agents can reach more than 28,000 Salesforce APIs, and Salesforce has authored nearly 1,700 skills to help them use those APIs.

The article presents the Headless Toolkit as a way to separate business logic, Validation Rules and data from the user interface, so agents and plugins can reach the backend from any surface. Admins and builders can create custom skills in Skill Builder, and Discover returns both Salesforce-authored and custom skills a user can access. Skills in a user's My Library are listed directly by the server in clients that support the Skills over MCP specification, and the AI Skills Library offers Salesforce-authored skills as a starting point.

For security, the article says each agent has its own identity under Agent Scopes and Agentic Identity, which can carry fewer permissions than the user it acts for. The server also applies agentic validation on save, checking agent writes against the same rules as UI edits. This is on by default for Custom Objects and most standard objects, while the remaining standard objects are read-only for agents. The article recommends testing first in a Sandbox, where the Salesforce Development Plugin helps enable the server.

The piece is largely promotional, with customer quotes, so the technical detail is thinner than the headline suggests. Its concrete points are the tool names, the agent identity and validation model, and the read-only object restriction.
