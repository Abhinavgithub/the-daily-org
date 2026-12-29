---
kind: alert
title: Salesforce disables Stacksync Connected App after unauthorized access at provider
original_title: "Security Advisory: Stacksync Connected Applications"
url: https://status.salesforce.com/generalmessages/20000304
source: Salesforce Trust
date: 2026-12-29
line: You will learn that Salesforce has suspended connections from the Stacksync Connected App across customer orgs, that the cause lies at the third-party provider rather than the core platform, and that affected integrations stay down until Stacksync completes remediation. Anyone running Stacksync should check its status and contact the vendor.
flag: Security advisory
facts: Open · began 28 Dec 2026
model: anthropic/claude-haiku-5.5
---

Salesforce has disabled connections from its customers' instances to the Stacksync Connected App as a precaution, after identifying unauthorized access to an environment operated by the third-party provider, Stacksync. The notice says this was a security measure to protect customers, not a platform outage, and that no vulnerability in the core Salesforce platform was involved. Customers with questions about Stacksync services or the remediation effort should contact Stacksync directly. Affected integrations will stay unavailable until Stacksync completes its security remediation and shows they can be restored safely, and Salesforce says it will notify affected customers without undue delay if unauthorized access to their data is confirmed.
