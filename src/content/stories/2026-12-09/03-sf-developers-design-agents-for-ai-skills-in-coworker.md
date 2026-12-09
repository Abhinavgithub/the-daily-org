---
title: Designing Agentforce agents that AI Skills in Coworker can call
original_title: Design Agents for AI Skills in Coworker
url: https://developer.salesforce.com/blogs/2026/12/design-agents-for-ai-skills-in-coworker
source: Salesforce Developers Blog
source_type: official
date: 2026-12-09
section: agentforce-and-ai
personas:
  - developer
  - architect
tags:
  - ai-skills
  - agentforce-coworker
  - agent-script
  - agent-delegation
  - permission-set
authors:
  - Mohith Shrivastava
why_read: You will learn how to build Agentforce agents that a Coworker skill can hand work to, how to write descriptions that trigger that handoff, and how to publish a skill or let users copy it. The post also covers access, timeouts and confirmation settings.
interest_score: 8
depth_score: 8
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How Coworker hands a request to your agents through a skill
  steps:
    - User asks Coworker a request
    - Coworker loads the matching skill
    - Skill calls agents in parallel
    - Coworker combines the answers
  icons:
    - person
    - flow
    - robot
    - layers
image: https://d259t2jj6zp7qm.cloudfront.net/images/20261208002220/SingleHeadshot-18-e1796718163588.png?w=1000
figure_image: /figures/2026-12-09/03-sf-developers-design-agents-for-ai-skills-in-coworker.png
---

AI Skills in Agentforce Coworker are now generally available, and business users can build them in plain language. A skill cannot call Apex, Flow or Prompt Templates directly, so deterministic logic has to live in Agentforce agents that the skill hands off to. Coworker decides when to hand off based on the match between the user's intent and each agent's description, so imprecise descriptions can cause the agent to be skipped.

Developers build the agents, and the skill can come from the developer or from the business user. A published skill is shared with users, who add it to My Skills, and it gives everyone the same behaviour. When users build their own, they can copy a published skill and change it, while the scoring logic and record queries stay in the agents. Access is split across two Permission Sets: AI Skill User for those who create, share and run skills, and AI Skill Manager for admins who govern them.

The worked example has a Customer Success Manager preparing for a sponsor call, with two agents owned by two teams: Renewal Desk scores renewal risk with Apex and creates a save plan with a Flow, and Escalation Desk lists escalated Cases and assigns an executive owner. The skill's Steps section names each agent exactly as it appears under Tools, and Coworker calls both in parallel and combines the answers into one brief.

For the agents, the post recommends one job per agent, precise descriptions that say what the agent does and needs, and answers that lead with the key facts, since Coworker rewrites them. Actions must return within 90 seconds. Set require_user_confirmation on any action that changes data, and tell the agent how to report failures instead of inventing content. Grant agent access in a Permission Set so it deploys with the project. Publishing works through Agentforce Studio: create the skill, add agents as tools, save and publish, then share it. Renaming an agent breaks every user-built skill that calls it, so keep names stable.
