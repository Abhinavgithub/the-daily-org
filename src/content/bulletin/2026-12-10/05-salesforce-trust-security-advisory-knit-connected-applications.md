---
kind: alert
title: Salesforce disables the Knit Connected App after unauthorized access at Knit
original_title: "Security Advisory: Knit Connected Applications"
url: https://status.salesforce.com/generalmessages/20000286
source: Salesforce Trust
date: 2026-12-10
line: You will learn that Salesforce has cut connections from the Knit Connected App while Knit remediates unauthorized access to its environment, and what that means for your integrations and any data exposure.
flag: Security advisory
facts: Open · began 9 Dec 2026
model: anthropic/claude-haiku-5.5
---

Salesforce has disabled connections from the Knit Connected App to customers' Salesforce instances as a precaution. The step followed notice of unauthorized access to the environment of Knit, a third-party provider. Salesforce states that the platform itself is not affected and that the action was not a service disruption or a vulnerability in core Salesforce. Customers who depend on Knit should contact Knit directly for questions and for updates on its remediation. The affected integrations will stay unavailable until Knit completes its security remediation and shows that they can be restored safely. Salesforce says it will notify affected customers without undue delay if it finds unauthorized access to their data. Administrators whose orgs rely on Knit should plan for the outage and monitor for those notices, and can read Salesforce's blog post on Connected App and managed package suspensions for more background.
