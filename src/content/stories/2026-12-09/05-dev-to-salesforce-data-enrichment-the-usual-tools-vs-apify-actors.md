---
title: Enriching Salesforce Leads with pay-per-record Apify Actors in five ways
original_title: "Salesforce data enrichment: the usual tools vs Apify Actors"
url: https://dev.to/kevinhall/salesforce-data-enrichment-the-usual-tools-vs-apify-actors-e52
source: dev.to
source_type: community
date: 2026-12-09
section: data-cloud
personas:
  - admin
  - developer
  - architect
tags:
  - data-enrichment
  - apify-actors
  - salesforce-cli
  - bulk-api-2
  - hosted-mcp-servers
  - flow-http-callout
authors:
  - Kevin Hall
why_read: You will learn how pay-per-record enrichment compares with seat-based tools for CRM cleanup, and how to connect Apify Actors to Salesforce through an import, a CLI script, a Flow, a no-code automation tool or Claude Code. The article also gives three recipes for champion tracking, lookalike accounts and lead routing.
interest_score: 7
depth_score: 8
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Seat-based tools charge per seat and per credit, while Apify charges per record found
  left:
    heading: Seat-based data apps
    points:
      - Charged per seat each month or year
      - Charged again per credit
      - Mobile phone costs five Lusha credits
      - Pricing quoted on request for some vendors
  right:
    heading: Apify Actors
    points:
      - Charged per record found
      - Unmatched rows are free
      - Send only the empty fields once
      - Free plan includes monthly credit
  icons:
    - people
    - money
---

The article argues that many Salesforce orgs fill up with records holding an email and little else, and that Data.com's retirement left no built-in enrichment tool. It compares seat-based data apps such as ZoomInfo, Apollo, Lusha and Cognism with Apify Actors that charge per record found, noting that per-seat and per-credit pricing charges twice during a cleanup, while pay-per-record fits better.

The piece maps common org problems to specific Actors, such as Reverse Email Lookup for titles, Domain to Company for employee counts, and Email to Phone for mobile numbers. It then sets out five integration routes: the Data Import Wizard with exported CSVs, a Salesforce CLI and Python script that writes a Bulk API 2.0 update, a Record-Triggered Flow using an HTTP Callout from an asynchronous path, Zapier, Make or n8n, and Claude Code with the Salesforce Hosted MCP Servers and the Apify MCP server.

The script is designed to fill only empty fields, to replace placeholder company values such as [not provided], and to skip uncertain matches or personal email domains. The three recipes cover finding former champions now at existing accounts, building lookalike accounts from Closed Won seeds, and routing enriched Leads by employee count through Assignment Rules. Each recipe includes sample inputs and a note on cost.
