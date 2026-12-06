---
title: Launching the Native Change Owner Panel from an LWC via an Aura Host
original_title: Opening Salesforce's native Change Owner panel from an LWC, on desktop and mobile
url: https://dev.to/universaldatagrid/opening-salesforces-native-change-owner-panel-from-an-lwc-on-desktop-and-mobile-m3e
source: dev.to
source_type: community
date: 2026-12-06
section: lwc-and-ui
personas:
  - developer
  - admin
tags:
  - lwc
  - aura-interop
  - change-owner
  - force-showpanel
  - lightning-message-service
  - mobile
authors:
  - Kevin Antonioli
why_read: You will learn how to open Salesforce's native Change Owner panel from a Lightning Web Component using an Aura host and force:showPanel, how to detect a missing host and fall back to a custom modal, and what the approach costs in maintenance and mobile behaviour.
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Messages passed between the LWC and the Aura host to open the panel
  steps:
    - LWC publishes launch request
    - Aura host sends ack and opens panel
    - Host times out and LWC falls back
figure_image: /figures/2026-12-06/03-dev-to-opening-salesforce-s-native-change-owner-panel-from-an-lwc-o.png
---

The author argues that Change Owner is the best way to reassign records in Salesforce, but no LWC API opens it. Obvious workarounds fail: sforce.one.changeOwner is Salesforce1-era, the Quick Action URL does a full page navigation, and record forms render Owner read-only. The native panel can be reached through force:showPanel, but that event is INTERNAL, so the descriptor has to be built by string concatenation at runtime to get past the compiler.

The design uses a Lightning Message Channel with four message types: hostReady, launch, ack and fallback. An Aura component placed on the same page announces itself on render, listens for launch requests, opens the panel, and reports back. A sourceId filters traffic so that several grids on one page do not interfere. The LWC waits for an acknowledgement under a timeout; if none arrives it marks the host absent and shows its own SLDS modal, which uses a polymorphic record picker to support queues.

The code also covers record name resolution through force:recordData, a launchId guard that makes each launch idempotent, and a DOM probe that checks whether the panel actually rendered. On mobile the panel takes over the screen as the native canvas, so no custom modal logic is needed when the host is present. Caveats include the lack of any success callback, the need to probe isPolymorphic before adding queues, FLS requirements for the name field, a 400ms timing guess that can race on slow connections, and a dependency on internal platform markup that may change without notice. The approach works only in Lightning Experience, not Experience Cloud or Classic.
