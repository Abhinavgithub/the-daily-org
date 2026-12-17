---
title: "Salesforce's 2026 Platform year: Headless access, MCP and Agent Identity"
original_title: "The Year Salesforce Went Headless: 2026’s Biggest Platform Innovations"
url: https://www.salesforce.com/blog/salesforce-platform-2026-product-recap/
source: Salesforce Blog
source_type: official
date: 2026-12-17
section: releases
personas:
  - developer
  - admin
  - architect
tags:
  - headless-toolkit
  - salesforce-mcp
  - agent-identity
  - multi-framework
  - aiforce
  - platform-roadmap
authors:
  - Gabby Isaguirre
  - Mike Melone
why_read: You will learn the main platform changes Salesforce shipped in 2026, including the Headless Toolkit, Salesforce MCP, Multi-Framework and Agent Identity, and which of them are generally available. The piece is a year-end recap, so it names features and their status rather than explaining how to build with them.
interest_score: 7
depth_score: 4
novelty_score: 6
utility_score: 5
model: anthropic/claude-haiku-5.5
image: https://www.salesforce.com/blog/wp-content/themes/salesforce-blog/dist/images/cta-block/emoji-cluster/emoji-cluster-image-theme-one-medium.webp
figure:
  kind: compare
  caption: The platform shifted from a person and browser model to a shared foundation for people and AI agents
  left:
    heading: Salesforce before 2026
    points:
      - Built around a person
      - Accessed through a browser
      - Organised around page layouts
      - Used for over 27 years
  right:
    heading: Salesforce in 2026
    points:
      - Shared foundation for humans and agents
      - Capabilities available via API, MCP or CLI
      - Agents get their own identity and scope
      - Governed by Salesforce Guardian
  icons:
    - person
    - cloud
---

Salesforce describes 2026 as the year the platform became a shared foundation for people and AI agents. The recap starts with the Headless Toolkit, which makes platform capabilities available through API, MCP or CLI, and with AIforce, the composable interface layer built on it. It notes that the Headless Experience Layer became generally available at World Tour New York, and that Multi-Framework, which lets React and Angular components embed in Lightning, Experience Cloud and Salesforce Mobile, went GA in Summer '26 after a beta at TDX.

Salesforce MCP is now generally available. It has five tools (Discover, Describe, Dispatch, Dispatch Read Only and Display) and gives agents one entry point to 28,000+ Salesforce APIs and nearly 1,700 Salesforce-authored skills. The article also lists partner integrations with Claude, ChatGPT, Microsoft Copilot, AWS Quick, Gemini and Grok, and new AIforce Ecosystem partners including Legora, Lovable, Gamma, Replit and Vercel.

For building, the article covers Agentforce Vibes, which went GA at Dreamforce 2025, and Builder Central, a no-code AI workspace where admins and business users describe what they need in plain language. Quick Pages is in beta, and Setup with Agentforce has been generally available since May. On governance, it covers Agent Identity, which gives each agent its own identity and permission scope, and Agent Memory, which is built on Data 360. It also covers Salesforce Guardian items such as Security Center Essentials, Security Mesh, MCP Risk Scores and Platform Encryption extended to Salesforce Archive and Backup.

The piece closes with a preview of Spring '27 and TDX 2027. Much of it is a catalogue of announcements with little technical detail, so readers who need specifics will have to follow the linked resources.
