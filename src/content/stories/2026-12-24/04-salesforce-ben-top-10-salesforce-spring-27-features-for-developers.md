---
title: Ten Spring '27 features developers can use now and what to watch for
original_title: Top 10 Salesforce Spring ’27 Features for Developers
url: https://www.salesforceben.com/top-10-salesforce-spring-27-features-for-developers/
source: Salesforce Ben
source_type: community
date: 2026-12-24
section: releases
personas:
  - developer
tags:
  - spring-27
  - apex
  - runrelevanttests
  - elastic-limits
  - platform-events
  - tooling-api
authors:
  - Tom M
why_read: You will learn which Spring '27 developer features are generally available and which are still in beta or preview, along with the CLI flags, annotations and API changes that make them work. You will also see the caveats, such as how tools carry over between MCP servers and the limits on elastic async jobs.
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: none
image: https://s.w.org/images/core/emoji/17.0.2/72x72/2122.png
---

Spring '27 brings a number of new tools and features for developers, though the article stresses that some are in beta or preview and should not be used in production without checking Salesforce's guidance. Among the changes, RunRelevantTests is now generally available, so deployments can run only the tests tied to what changed. The CLI option --test-level RunRelevantTests works with sf project deploy start, and the same behaviour is available through the Metadata API, the deployRequest REST resource and change sets. The @IsTest(critical=true) and @IsTest(testFor='ApexClass:ClassName') annotations give finer control and need API version 66.0 or later.

The release also fixes how the "Compile only invalid" command handles IsValid. Apex that previously failed but now compiles has its IsValid flag set to true automatically. Other changes cover a new @AfterClass method for cleaning up shared data after integration tests, which is in Developer Preview. Developers can add tools from standard and other custom MCP servers to a custom server, though tools from other custom servers keep using the source API after that server changes. Extended standard servers need usage-based billing with Flex Credits in production. Flow versions can be pruned in bulk through the UI or the sf flow version commands, and every deletion is recorded in the Setup Audit Trail.

For ISVs on first-generation packaging, 2GP versions can now be created before the irreversible move, allowing testing first. Vue apps can run on the platform alongside React, using the vueinternalapp and vueexternalapp templates. Anonymous Apex can be sent by POST to the Tooling API executeAnonymous endpoint using the anonymousBody field from API version 69.0, which the article recommends over GET. Platform Events can be processed in larger batches across parallel queues. Elastic limits for asynchronous jobs are now generally available, letting extra jobs queue past the rolling 24-hour limit and run throttled, up to the lower of the standard limit or 2 million jobs.
