---
kind: alert
title: Salesforce disables Dock Connected App after OAuth token exposure
original_title: "Security Advisory: Dock Connected Applications"
url: https://status.salesforce.com/generalmessages/20000282
source: Salesforce Trust
date: 2026-12-03
line: You will learn that Salesforce has cut off Dock's connection to customer orgs after unauthorized access to OAuth tokens, and that restoration depends on Dock's remediation. You will also know what Salesforce says about customer data exposure and where to direct questions.
flag: Security advisory
facts: Open · began 2 Dec 2026
model: anthropic/claude-haiku-5.5
---

Salesforce has disabled connections to customer instances from the Dock Connected App as a precaution, after being told that OAuth tokens tied to the third-party provider had been accessed without authorization. Salesforce states that this was a security measure and not a platform outage, and that the core Salesforce platform has no vulnerability involved. Affected customers who have questions about Dock services or the ongoing remediation should contact Dock directly. Salesforce and Dock are working to restore the affected integrations safely, but they will stay unavailable until Dock completes its security remediation and shows that they can be restored safely. Salesforce says it will notify affected customers without undue delay if it finds that the issue led to unauthorized access to their data.
