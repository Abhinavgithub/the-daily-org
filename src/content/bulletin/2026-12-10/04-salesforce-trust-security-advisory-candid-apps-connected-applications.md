---
kind: alert
title: Salesforce suspends CANDID Apps connected application after suspicious activity
original_title: "Security Advisory: Candid Apps Connected Applications"
url: https://status.salesforce.com/generalmessages/20000287
source: Salesforce Trust
date: 2026-12-10
line: You will learn that Salesforce has disabled connections from the CANDID Apps connected application as a precaution, and that restoration depends on CANDID finishing its security remediation. You will also know to direct service questions to CANDID and to watch for any notice of unauthorized data access.
flag: Security advisory
facts: Open · began 9 Dec 2026
model: anthropic/claude-haiku-5.5
---

Salesforce has disabled connections from the CANDID Apps connected application to Salesforce customers' instances as a precaution. The step followed the identification of suspicious activity associated with the third-party provider. Salesforce states that this was a security measure, not a platform outage, and that no vulnerability in the core Salesforce platform was involved.

Customers who use CANDID's services should contact CANDID directly for questions about those services and about its remediation work. Salesforce and CANDID are working together to restore the affected integrations safely and as soon as possible. The integrations will stay unavailable until CANDID completes the necessary security remediation and shows that they can be restored safely.

If Salesforce finds that any customer data was accessed without authorization because of this issue, it says it will notify affected customers without undue delay. Admins whose orgs rely on this integration should expect it to be unavailable until then, and can read Salesforce's blog post on how it responds to Connected App and Managed Package incidents for background.
