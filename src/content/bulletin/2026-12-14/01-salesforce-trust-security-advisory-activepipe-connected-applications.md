---
kind: alert
title: Salesforce disables the ActivePipe Connected App after OAuth token exposure
original_title: "Security Advisory: ActivePipe Connected Applications"
url: https://status.salesforce.com/generalmessages/20000291
source: Salesforce Trust
date: 2026-12-14
line: You will know that Salesforce has suspended connections from the MoxiWorks ActivePipe Connected App, why it did so, and that the integration stays down until MoxiWorks completes remediation. You will also know who to contact for answers.
flag: Security advisory
facts: Open · began 11 Dec 2026
model: anthropic/claude-haiku-5.5
---

Salesforce has disabled connections from the ActivePipe Connected App, published by MoxiWorks, to Salesforce customers' instances. The step was taken as a precaution after unauthorized access to OAuth tokens associated with that third-party provider was identified. Salesforce states that this is a security measure and not a platform outage or a vulnerability in the core Salesforce platform.

The integrations will remain unavailable until MoxiWorks completes its security remediation and shows that they are safe. Salesforce says it will notify affected customers without undue delay if it finds unauthorized access to their data resulting from this issue. Customers with questions about MoxiWorks services or the remediation work should contact MoxiWorks directly.

Administrators whose orgs use ActivePipe should expect the integration to be unavailable and plan for that, and should review the Salesforce blog post on how Connected App and External Client App suspensions are handled.
