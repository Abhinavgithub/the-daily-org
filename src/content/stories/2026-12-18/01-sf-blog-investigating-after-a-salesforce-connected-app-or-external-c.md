---
title: How to investigate activity after a Connected App or External Client App is suspended
original_title: Investigating After a Salesforce Connected App or External Client App Suspension
url: https://www.salesforce.com/blog/investigating-after-a-salesforce-connected-app-or-external-client-app-suspension/
source: Salesforce Blog
source_type: official
date: 2026-12-18
section: architecture
personas:
  - admin
  - architect
tags:
  - connected-app
  - external-client-app
  - incident-response
  - event-monitoring
  - least-privilege
authors: []
why_read: "You will know the steps to take after a third-party app is suspended in your org: which logs to request and preserve, how to review activity against expected behaviour, and which security controls to tighten before the app is restored."
interest_score: 7
depth_score: 7
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The five recommended actions for investigating a suspended app, in order
  steps:
    - Take initial actions and preserve logs
    - Obtain Salesforce Logs
    - Review Salesforce Logs
    - Perform additional investigation checks
    - Review and strengthen security controls
  icons:
    - warning
    - doc
    - search
    - check
    - shield
image: https://www.salesforce.com/blog/wp-content/themes/salesforce-blog/dist/images/offer-block/offer-illustration-layout-one.png
---

If a third-party app integrated with your Salesforce instance has been suspended, the post explains how to review its activity to decide whether further action is needed. Suspension is usually a preventive measure and does not by itself prove unauthorized access to your data. If Salesforce has contacted you directly about a security concern, follow that guidance first, and start by requesting and preserving the logs you need. Incident Log Self-Service covers a rolling 30-day window, so waiting risks losing historical activity. The app developer should be contacted for relevant dates, investigation guidance and remediation status.

The investigation proceeds in five recommended actions. You take initial actions and set an investigation window, starting from the earliest date of potential concern, which may extend beyond the Incident Log Self-Service period. You then obtain Salesforce logs, using Event Log Files or Real-Time Event Monitoring if you have Event Monitoring. Next you review the logs, beginning with activity tied to the suspended app and comparing it with the app's expected activity. Setup checks for activity and configuration changes can run in parallel while logs are pending, and relevant records should be exported before they expire.

While investigating, review the controls governing third-party app access so you are ready to re-authorize the app with appropriate permissions if it is restored. The advice includes giving each app a dedicated integration user with minimal Permission Sets, removing Modify All Data and View All Data unless required, restricting IP ranges where supported, and requiring admin pre-approval of users. It also covers expiring refresh tokens and sessions after inactivity, revoking unused tokens, rotating secrets, enforcing multi-factor authentication, and removing unused apps and packages. For future investigations, enable extended log retention with Event Monitoring, export Setup Audit Trail and Login History regularly, and keep Security Contact details current.

For help, contact the app developer about the investigation, check the Salesforce Trust site for suspension status, and open a Salesforce Support case for log access or to report an incident. The post stresses that interpreting activity requires knowledge of your users, integrations and expected behaviour, and that it is guidance rather than notice of a specific incident.
