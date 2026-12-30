---
title: Embedding accessibility into governance, architecture reviews and AI use
original_title: "Accessible by Design: Using Governance, Collaboration, and AI to Sustain Inclusivity"
url: https://www.salesforce.com/blog/accessibility-by-design-governance/
source: Salesforce Architects
source_type: official
date: 2026-12-30
section: architecture
personas:
  - architect
  - admin
  - developer
tags:
  - accessibility
  - wcag
  - governance
  - architecture-review
  - ai-review
  - shift-left-testing
authors:
  - Lilith Van Biesen
why_read: You will learn how to make accessibility a repeatable part of Salesforce governance, from standards and pipeline checks to running accessible architecture sessions. You will also see how to review AI-generated output and agent interfaces for accessibility before relying on them.
interest_score: 7
depth_score: 7
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: A sequence of checks that keeps accessibility in place from design through release
  steps:
    - Set standards in conventions and ADRs
    - Check in Definition of Ready and Done
    - Run automated and manual tests in pipeline
    - Train users and run release regression checks
    - Review AI output and agents before use
  icons:
    - doc
    - check
    - test
    - people
    - robot
image: https://www.salesforce.com/blog/wp-content/themes/salesforce-blog/dist/images/offer-block/offer-illustration-layout-one.png
figure_image: /figures/2026-12-30/01-sf-architects-accessible-by-design-using-governance-collaboration-and-ai-t.png
---

The article argues that an accessible design can lose its accessibility over time, through new custom components, seasonal releases or AI-generated output. It says accessibility has to be written into governance so that it is repeated across teams rather than depending on one person. Governance has three jobs in this view: set the standards, check them during delivery, and sustain them after go-live.

The standards it proposes include configuration and development conventions that prefer standard components, meaningful section names, and attributes such as alt text and aria-label. It recommends an accessibility section in Architectural Decision Records, including login and multi-factor authentication, central governance of translations so messages stay clear in every language, and a catalog of reusable components. For checks, it suggests accessibility criteria in the Definition of Ready and Done, automated tools such as sa11y in build pipelines, and hybrid test plans that pair automation with keyboard and screen reader testing. Users with disabilities should take part from discovery onward. After go-live it recommends training that covers accessibility features, a network of accessibility champions, regression checks in a preview sandbox before each seasonal release, and an accessibility conformance report before buying an AgentExchange package.

For architects running sessions, the article recommends sending pre-reads in more than one form, turning on live captions and transcripts, and describing what is shown on screen. It also suggests written, asynchronous feedback with reply-by dates. The same principles apply to ADRs, technical specifications, diagrams with text descriptions, and presentation decks built from the tool's standard layouts.

On AI, the article warns that chatbots and agent channels can trap keyboard focus, and that generated alt text or code can look correct while failing. It recommends treating AI output as untrusted until reviewed, offering agents alongside accessible standard components, keeping humans in charge of high-stakes decisions, and giving agent accessibility review a place in the Center of Excellence.
