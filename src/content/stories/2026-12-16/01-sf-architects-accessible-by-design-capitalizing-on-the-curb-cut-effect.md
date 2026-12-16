---
title: Designing Salesforce solutions for accessibility under the WCAG principles
original_title: "Accessible by Design: Capitalizing on the Curb-Cut Effect"
url: https://www.salesforce.com/blog/accessibility-by-design-curb-cut-effect/
source: Salesforce Architects
source_type: official
date: 2026-12-16
section: architecture
personas:
  - architect
  - developer
  - admin
tags:
  - accessibility
  - wcag
  - well-architected-framework
  - lightning-design-system
  - curb-cut-effect
authors:
  - Lilith Van Biesen
why_read: You will learn how the four WCAG principles of Perceivable, Operable, Understandable and Robust map to concrete Salesforce design decisions, from heading structure and focus order to error messages and maintenance after releases. The post also explains why accessibility remains your responsibility even though standard components are built to WCAG.
interest_score: 6
depth_score: 6
novelty_score: 3
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: parts
  caption: The four WCAG principles that the architecture guidance is organised around
  whole: WCAG accessibility principles
  parts:
    - Perceivable
    - Operable
    - Understandable
    - Robust
  icons:
    - search
    - gear
    - doc
    - shield
image: https://www.salesforce.com/blog/wp-content/themes/salesforce-blog/dist/images/related-trail-cloud-layout-astro.png
---

The article argues that architects set the tone for accessibility, since teams building from their designs will rarely address it if the architect does not. It draws on the curb-cut effect, where accommodations for a few, such as the ramps in Berkeley, benefit many, and applies that idea to digital features like captions, keyboard support and accessible layouts.

Salesforce builds accessibility into the platform through the Lightning Design System, which is designed to support WCAG. The author stresses that this is a shared responsibility: platform compliance does not carry over to custom work, and the Fairness pillar of the Well-Architected Framework requires correct use of standard components and explicit accessibility work for custom ones. The post then walks through the POUR principles. Under Perceivable, it recommends real heading structure, which Dynamic Forms provides through labeled field sections, and Lightning Base Components or semantic HTML for custom work. Under Operable, it covers logical focus order, meaningful button labels, and tabindex and focus management in custom components and modals.

For Understandable, the article advises plain-language Validation Rules and, in custom components, linking messages to inputs with aria-describedby and announcing dynamic errors through aria-live regions. For Robust, it recommends standard components and modular, reusable custom components to limit rework as WCAG and Salesforce features change. The post ends by promising a second part on processes and governance, and points to Trailhead modules and W3C resources for further study.
