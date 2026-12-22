---
title: What agent scopes restrict for claude and ChatGPT in Salesforce, and what they leave open
original_title: "Giving Claude or ChatGPT less Salesforce access than the user: what scopes cover and what they don't"
url: https://dev.to/ilija_filipovic_flatforce/giving-claude-or-chatgpt-less-salesforce-access-than-the-user-what-scopes-cover-and-what-they-dont-2mfe
source: dev.to
source_type: community
date: 2026-12-22
section: agentforce-and-ai
personas:
  - admin
  - architect
  - developer
tags:
  - agent-scopes
  - hosted-mcp-servers
  - headless-toolkit-app
  - ai-access-control
  - named-queries
  - field-level-security
authors:
  - Ilija Filipovic
why_read: You will learn how Hosted MCP Servers inherit user permissions, what the 8 December Agent Scopes can and cannot narrow, and which alternatives exist when a scope does not fit your case.
interest_score: 8
depth_score: 8
novelty_score: 7
utility_score: 9
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Why a user-level permission cannot separate what a person and an assistant can see
  left:
    heading: The user today
    points:
      - Opens a few dozen records a day
      - Permissions describe the user only
      - Hiding a field on a layout is not a block
  right:
    heading: The assistant
    points:
      - Can read ten thousand records in a question
      - Runs with the user's full access
      - Scope narrows objects and fields only
  icons:
    - person
    - robot
---

The author has long been asked whether an AI assistant can be given less access than the user who connects it. Hosted MCP Servers act as the signed-in user, so every tool call runs with that user's object permissions, field-level security and sharing, and is logged under their name. That means an assistant can see no more than the person, but it also means it can read far more than a person would manually open. Profiles, Permission Sets and Sharing Rules describe only the user, and tightening them to keep data from the AI also removes it from the user.

Several common workarounds fail. Hiding fields on page layouts does not affect API access. The read-only MCP server stops writes but reads still follow user access. Limiting who can connect controls entry, not scope. A shared integration user is not supported, because every session belongs to a person.

Agent Identity and Scoped Access reached general availability on 8 December through the Headless Toolkit App. An outside assistant gets its own identity and can be given a scope that narrows the objects and fields it reaches, on top of the user's access. Unscoped, it can do everything the user can. The author lists limitations to check first: ChatGPT cannot be connected through the Headless Toolkit App, each assistant takes one scope, scopes do not restrict Tasks, Events or setup objects, existing connections must be re-registered by hand in each org, and scopes cannot filter records by value. Production registration also requires usage-based billing with Flex Credits, with each action counted against a monthly pool.

For cases a scope cannot cover, the author describes three options: named queries and custom tools that expose only specific operations, an MCP or API gateway that applies policy outside Salesforce, and a policy layer inside the org. He notes that custom Apex tools do not enforce field-level security by themselves. He closes with a checklist: revoke unexplained OAuth connections, enable only needed MCP servers, restrict access with a Permission Set, test what a pilot user can read, start read-only, shorten refresh token lifetime, and review API event logs filtered by the hosted MCP category.
