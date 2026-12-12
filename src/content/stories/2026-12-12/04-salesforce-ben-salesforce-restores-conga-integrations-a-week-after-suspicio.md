---
title: Salesforce re-enables Conga Connected Apps after a week-long security shutdown
original_title: Salesforce Restores Conga Integrations a Week After ‘Suspicious Activity’ Shutdown
url: https://www.salesforceben.com/salesforce-restores-conga-integrations-a-week-after-suspicious-activity-shutdown/
source: Salesforce Ben
source_type: community
date: 2026-12-12
section: integration
personas:
  - admin
  - developer
  - architect
tags:
  - conga
  - connected-app
  - credential-store
  - trust-site
  - security-incident
authors:
  - Ross Collie
why_read: You will know that Salesforce disabled Conga connections for suspected suspicious activity, that they were restored on December 3 after Conga's remediation, and that any remaining Conga problems must go to Conga rather than Salesforce Support.
interest_score: 7
depth_score: 4
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: timeline
  caption: Conga connections were disabled, then restored a week later after remediation
  events:
    - when: 26 Nov
      label: Salesforce disables Conga connections
    - when: 3 Dec
      label: Conga Connected Apps re-enabled
also:
  - title: Salesforce Suspends Intellistack’s Connected Apps After New Security Incident
    url: https://www.salesforceben.com/salesforce-suspends-intellistacks-connected-apps-after-new-security-incident/
    source: Salesforce Ben
held_from: 2026-12-09
---

Salesforce has re-enabled connections to Conga apps a week after turning them off over suspected suspicious activity. The Conga Connected App and its associated managed packages had been cut off from customer instances, and the shutdown was reported in late November.

On November 26, Salesforce said it had spotted suspicious activity related to the app credential store and had disabled Conga connections as a security measure. It stated this was not a platform service disruption or a vulnerability in the core Salesforce platform. Salesforce said it would notify affected customers if it found unauthorized access to their data, and that the integrations would stay unavailable until Conga completed its security remediation and showed they could be safely restored.

In a Trust Site post dated December 3, Salesforce said that following Conga's remediation it had re-enabled the Conga Connected Apps and that functionality should now be restored for affected customers. Customers who still experience problems are told to contact Salesforce Support.

However, Salesforce also said that customers with ongoing Conga issues should contact Conga directly, since the problem does not lie within the Salesforce platform and Salesforce Support cannot resolve it.
