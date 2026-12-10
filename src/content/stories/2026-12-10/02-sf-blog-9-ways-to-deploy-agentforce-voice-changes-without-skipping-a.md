---
title: Deploying Agentforce Voice changes without dropping live calls
original_title: 9 Ways to Deploy Agentforce Voice Changes Without Skipping a Beat
url: https://www.salesforce.com/blog/live-voice-agent-deploy-tips/
source: Salesforce Blog
source_type: official
date: 2026-12-10
section: agentforce-and-ai
personas:
  - developer
  - admin
  - architect
tags:
  - agentforce-voice
  - agent-deployment
  - backward-compatibility
  - apex-actions
  - rollback
authors:
  - Keathon Keane
why_read: You will learn how live calls behave when a voice agent version is activated or rolled back, why shared Apex and Flow changes go live immediately, and how to add required inputs safely. You will also get a sequence of nine practices for promoting and rolling back voice agent versions.
interest_score: 8
depth_score: 8
novelty_score: 7
utility_score: 9
model: anthropic/claude-haiku-5.5
image: https://www.salesforce.com/blog/wp-content/uploads/sites/2/2026/12/image_f8912d.png?strip=all&#038;quality=95
figure:
  kind: timeline
  caption: A breaking required input fails in old versions from deploy, so it must wait for old calls to end
  events:
    - when: At deploy
      label: Required input makes action fail in old versions
    - when: After activation
      label: New version takes new sessions
    - when: Old calls end
      label: Safe to make the input required
  icons:
    - warning
    - rocket
    - check
---

Teams running Agentforce Voice agents around the clock need to know what happens to a live call when a new version is activated or rolled back. Salesforce tested this with two callers: one monitoring for errors and gaps, and one mimicking a caller mid-conversation during a change. In the tests, calls stayed on the agent version they started with, with no errors, stalls or drops.

The article stresses that agent versions share the same Apex classes and flows, and changes to those go live immediately for all versions and for calls in progress. A breaking change, such as a new required input on an Apex action, makes that action fail in every version that does not send the input, starting at deploy rather than activation. The advice is to keep every change backward compatible, deploying Apex and Flows before the new agent version and making new inputs optional first.

The nine practices cover the full promotion path. They include giving the run-as user access to new Apex classes, promoting only the new version's files and letting the platform build the planner, activating as a separate final step, and validating each call site in preview before activation. They also cover checking which version answers new sessions after activation, keeping and rehearsing a rollback, waiting for old-version calls to end before making a breaking change, and activating during off-peak hours while monitoring for failed sessions.

Several findings come from limited test setups, and the article notes it did not cover every release tool or Flow activation setup. Teams should rehearse their own promotion and rollback in a Sandbox before relying on the steps.
