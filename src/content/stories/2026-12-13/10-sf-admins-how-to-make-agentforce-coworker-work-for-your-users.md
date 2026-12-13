---
title: Rolling out Agentforce Coworker by testing five questions users already ask
original_title: How to Make Agentforce Coworker Work for Your Users
url: https://admin.salesforce.com/blog/2026/how-to-make-agentforce-coworker-work-for-your-users
source: Salesforce Admins Blog
source_type: official
date: 2026-12-13
section: agentforce-and-ai
personas:
  - admin
tags:
  - agentforce-coworker
  - global-search
  - agent-actions
  - permissions
  - rollout
authors: []
why_read: "You will learn a simple rollout method for Agentforce Coworker: pick real user questions, check Coworker's answers against the org, and enable Agent Actions so it can create or update records. The piece also warns that Coworker only returns data each user can see."
interest_score: 6
depth_score: 5
novelty_score: 5
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Suggested rollout sequence for Agentforce Coworker
  steps:
    - Collect five questions one department asks
    - Test each answer against the org
    - Check records, currency and source links
    - Share the tested questions with users
    - Ask users to try their own questions
held_from: 2026-12-10
---

The author argues that the best way to introduce Agentforce Coworker to existing Salesforce users is to start with familiar work rather than a broad AI presentation. Coworker is an AI teammate available from Global Search that answers natural-language questions about data already in Salesforce and supports follow-up questions. The suggested approach is to collect five questions one department already asks, such as account ownership, open opportunities, case status, recent account activity and new leads in a region.

The author tested five such questions in a demo org and reports that Coworker answered all of them, though results depend on the data and permissions in each org. Before sharing prompts, admins should find the answer manually, ask Coworker the same question, and check whether the records are correct, the information is current and the source links can be followed. Coworker only answers from what each user has permission to see, so results can differ between people.

In a second test, the author found that Coworker suggested follow-up tasks on an account but could not create them because Agent Actions was switched off. Agent Actions is a setup toggle that lets Coworker create and update records rather than only read them. Even when enabled, Coworker respects user permissions and asks for confirmation before changing records.

For rollout, the author recommends sharing the tested questions with the people who ask them daily, encouraging users to verify answers through source links, and then asking them to try their own questions. Admins should also track what users ask next, since those requests show where Coworker could help more.
