---
title: Six checks before connecting ChatGPT to Salesforce through the new plugin
original_title: "ChatGPTforce is here: six checks before you connect ChatGPT to Salesforce"
url: https://dev.to/geekmidst/chatgptforce-is-here-six-checks-before-you-connect-chatgpt-to-salesforce-3p0g
source: dev.to
source_type: community
date: 2026-12-16
section: agentforce-and-ai
personas:
  - admin
  - architect
tags:
  - chatgptforce
  - salesforce-in-chatgpt
  - mcp-server
  - oauth-scopes
  - field-level-security
  - permission-sets
authors:
  - GeekMidst
why_read: You will know what ChatGPTforce exposes, why existing permissions become the main control, and six concrete checks to run before a pilot. It also flags that pricing and edition requirements are not yet stated.
interest_score: 7
depth_score: 5
novelty_score: 7
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Six checks to run before switching on the ChatGPTforce plugin
  steps:
    - Decide who gets it
    - Review what users can see
    - Scope the connection
    - Keep approvals in Salesforce
    - Turn on monitoring
    - Check consent before sharing ads
---

On 2 December 2026, Salesforce and OpenAI announced ChatGPTforce, which lets people work with Salesforce data from inside ChatGPT. The announcement lists an enhanced Salesforce in ChatGPT plugin connecting through Salesforce's MCP server, a Tableau plugin, and a MuleSoft MCP Bridge, all described as available now. Salesforce says the plugin respects existing permissions and approvals, which makes your current permission model the real control: anything a user can see or change in Salesforce is reachable from a chat window.

The announcement also covers Data 360 and Marketing Cloud ad capabilities that share conversion signals with OpenAI's ads platform, both available now. OpenAI Dots, agents that keep working between conversations, have no date given, and Voice in Slackbot is slated for early 2027 in eligible workspaces.

The article sets out six checks before switching it on. Decide who gets access, starting with a small pilot group, noting that access also depends on each person's OpenAI plan and workspace. Review what those users can see and edit, and remove broad View All Data and Modify All grants and over-wide Permission Sets before the pilot. Scope the connection by limiting OAuth scopes and IP and session policies as you would for any external client. Keep approvals in Salesforce, leaving discounts, stage moves and other sign-off changes behind approval processes and Validation Rules.

The last two checks are to turn on monitoring through Setup Audit Trail, Login History and, if available, Event Monitoring, and to confirm consent records and the privacy notice cover sending conversion data to a new ad platform. The author warns against treating the plugin as a reporting shortcut for sensitive data, and advises restricting such fields with Field-Level Security first. The announcement does not state pricing or edition requirements, so check your contract and OpenAI plan before planning a rollout.
