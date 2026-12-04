---
kind: alert
title: Salesforce disables Ressl.ai Connected Apps after OAuth token access
original_title: "Security Advisory: Ressl.ai Connected Applications"
url: https://status.salesforce.com/generalmessages/20000283
source: Salesforce Trust
date: 2026-12-04
line: You will know that Salesforce has cut off the Ressl AI and Ressl Connector App connections after unauthorized access to their OAuth tokens, and what to do if your org uses them.
flag: Security advisory
facts: Open · began 3 Dec 2026
model: anthropic/claude-haiku-5.5
---

Salesforce has disabled connections from the Ressl AI and Ressl Connector App Connected Apps to customer instances as a precaution. The step followed the identification of unauthorized access to OAuth tokens associated with the third-party provider, and Salesforce says the core platform was not at fault. Affected integrations will stay unavailable until Ressl completes its security remediation and shows they can be restored safely, and Salesforce will notify customers without undue delay if any unauthorized access to customer data is found. Customers with questions about Ressl.ai services or the remediation should contact Ressl.ai directly, and Salesforce's blog post on Connected App suspensions describes how it responds to such incidents.
