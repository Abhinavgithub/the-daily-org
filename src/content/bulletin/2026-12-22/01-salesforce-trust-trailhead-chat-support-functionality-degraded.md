---
kind: alert
title: Trailhead live chat routed customers to support cases in a December outage
original_title: Trailhead Chat Support Functionality Degraded
url: https://status.salesforce.com/generalmessages/20000299
source: Salesforce Trust
date: 2026-12-22
line: You will learn that Trailhead live chat was misrouted to case creation for about four and a half hours on 21 December 2026, and that the fix was a chat eligibility configuration change. Read it if your users reported failed Trailhead support chats that day.
flag: Service notice
facts: Resolved · began 21 Dec 2026
model: anthropic/claude-haiku-5.5
---

Salesforce Trust reports that customers seeking Trailhead support through Salesforce Help may have been unable to start a live chat between about 11:54 and 16:22 UTC on December 21, 2026. Instead of reaching a support engineer, they may have been directed to create a support case. Support case creation stayed available, and live chat for other Salesforce products and internal transfers to Trailhead Support were not affected. The cause was an incorrect Trailhead chat eligibility configuration that sent requests to case creation, and it was corrected at 16:22 UTC. Subsequent testing confirmed that Trailhead support chats could be started and connected to engineers again.
