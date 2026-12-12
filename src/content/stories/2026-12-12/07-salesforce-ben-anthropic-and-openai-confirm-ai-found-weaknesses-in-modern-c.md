---
title: Anthropic and OpenAI report AI-Found cryptography weaknesses and accelerate PQC
original_title: Anthropic and OpenAI Confirm AI Found Weaknesses in Modern Cryptography
url: https://www.salesforceben.com/anthropic-and-openai-confirm-ai-found-weaknesses-in-modern-cryptography/
source: Salesforce Ben
source_type: community
date: 2026-12-12
section: architecture
personas:
  - architect
  - admin
tags:
  - post-quantum-cryptography
  - shared-responsibility-model
  - hyperforce-encryption
  - tls
  - nist-pqc-standards
authors:
  - Tom M
why_read: You will learn what Anthropic and OpenAI have confirmed about AI-discovered weaknesses in current cryptography, and why the piece concludes that Salesforce admins should speed up post-quantum migration for integrations they manage. The article itself admits it offers little technical detail.
interest_score: 6
depth_score: 4
novelty_score: 6
utility_score: 5
model: anthropic/claude-haiku-5.5
held_from: 2026-12-09
figure:
  kind: timeline
  caption: Key dates in the PQC migration push, from the warning to the earlier target
  events:
    - when: 2 December
      label: CISA and US agencies warn about AI and crypto
    - when: 5 December
      label: Anthropic and OpenAI confirm AI-found weaknesses
    - when: "2027"
      label: Both labs move their PQC migration forward
    - when: "2030"
      label: NIST recommends post-quantum cryptography
    - when: "2035"
      label: NIST deadline for post-quantum cryptography
  icons:
    - warning
    - shield
    - rocket
    - clock
    - check
---

Anthropic and OpenAI have jointly confirmed, in identical statements posted on December 5th, that their unreleased models each found long-standing weaknesses in the mathematics underpinning commonly used cryptography. Both labs reported the findings to the US government. The companies say there is no immediate public threat and that NIST's post-quantum standards are not affected. The findings are separate from Anthropic's lattice cryptography papers released the previous week.

The article places this within a run of related events: unverified rumours that RSA-2048 may have been cracked, Anthropic's lattice papers, and a December 2nd warning from CISA and other US agencies that frontier AI models could solve hard cryptographic math problems. That warning called for a faster move to post-quantum cryptography. Both labs have now brought forward the PQC migration of their own systems to 2027, three years ahead of NIST's 2030 recommendation and its 2035 deadline.

For Salesforce professionals, the author argues the point is shared responsibility. Salesforce owns default Hyperforce encryption and inbound TLS, but admins must take their own steps for the parts of the platform and integrations they control. The article calls for continuing, and where possible accelerating, PQC migration rather than panicking.

The author notes the main gap in the statement: it does not say which cryptography is affected, how, or when further information will be released. The author cautions that the lack of detail does not mean a reader is unaffected, and that it is not a reason to panic. The closing view is that AI-driven breakthroughs against traditional cryptography should be expected, and that the right response is to take stock and plan.
