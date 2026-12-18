---
kind: alert
title: Salesforce disables Ferret One Connected App after suspicious activity
original_title: "Security Advisory: Ferret One Connected Applications"
url: https://status.salesforce.com/generalmessages/20000295
source: Salesforce Trust
date: 2026-12-18
line: You will learn that Salesforce has cut off the Ferret One Connected App from customer orgs, why, and that restoration depends on the third-party provider Basic Inc. Read it if your org uses Ferret One or any integration built on it.
flag: Security advisory
facts: Open · began 17 Dec 2026
model: anthropic/claude-haiku-5.5
---

Salesforce has disabled connections from the Ferret One Connected App to customer instances as a precaution. The step was taken after suspicious activity was identified that is associated with the third-party provider Basic Inc. Salesforce states that this was a protective security measure, not a service outage, and that the issue does not stem from any vulnerability in the core Salesforce platform.

The integrations will stay unavailable until Basic Inc. finishes its security remediation and shows that they can be restored safely. Salesforce says it is working with Basic Inc. to restore them as soon as possible. Affected customers should direct questions about Basic Inc. services and remediation to that provider. Salesforce also says it will notify affected customers without undue delay if unauthorized access to customer data is found.

For background on how Salesforce handles Connected App and managed package incidents, the notice points to a Salesforce blog post on Connected App and External Client App suspension.
