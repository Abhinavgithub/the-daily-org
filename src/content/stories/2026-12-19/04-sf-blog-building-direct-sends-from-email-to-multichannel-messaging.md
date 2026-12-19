---
title: How Direct Sends bring transactional messaging to five channels in Marketing Cloud
original_title: Building Direct Sends from Email to Multichannel Messaging
url: https://www.salesforce.com/blog/building-direct-sends-from-email-to-multichannel-messaging/
source: Salesforce Blog
source_type: official
date: 2026-12-19
section: integration
personas:
  - developer
  - architect
tags:
  - direct-send-api
  - marketing-cloud-next
  - transactional-messaging
  - rate-limiting
  - multichannel-messaging
authors:
  - Qingsong Yao
why_read: You will learn how the Direct Send API lets applications trigger personalized messages directly, how responsibility is split between the messaging foundation and channel services, and how the pattern extended from email to SMS, WhatsApp, RCS and Push.
interest_score: 6
depth_score: 6
novelty_score: 6
utility_score: 6
model: anthropic/claude-haiku-5.5
image: https://www.salesforce.com/blog/wp-content/uploads/sites/2/2026/12/image_9f3520.png?strip=all&#038;quality=95
figure:
  kind: timeline
  caption: Direct Send rollout by release, from email first to five channels
  events:
    - when: Summer '26
      label: Email send shipped with preview and bulk
    - when: Winter '27
      label: Single and bulk sends extended to five channels
  icons:
    - mail
    - layers
held_from: 2026-12-16
---

The Direct Send API was built so that application teams, such as checkout, can hand a send decision straight to Marketing Cloud rather than relying on marketing teams. The design started from the application developer's side: the calling application supplies its own recipient identifier and personalization values, so no CDP lookup is needed. The authors describe the High Scale Flow team as owning the shared infrastructure and messaging foundation, with channel service teams building features on top of it.

The API runs on SFAP and calls the existing email delivery service through action-as-a-service support. Requests can go outside Core orchestration limits without a separate asynchronous job. Scale, service-level objectives and tenant isolation were day-one requirements, so rate limiting protects the channel services and send processing keeps one customer's slow work from blocking others.

The model is define once, trigger anywhere: a send definition holds the reusable sender and content, while the application supplies the event, recipient and changing data. Email shipped first in Summer '26, with preview of personalized content, and single and bulk sends. In Winter '27 the same pattern was extended to SMS, WhatsApp, RCS and Push, along with APIs for creating channel send definitions, including In-App event triggers. Channel-specific differences, such as PDF attachments, SMS text overrides, WhatsApp templates and device-ID addressing, remain with the services that understand them.

Customer feedback shaped later work: one request for send-time attributes was shipped within a week, and a Life Sciences need for attachments and calendar emails was released to all customers. The authors plan to expose Direct Sends as actions callable from Salesforce Flow or Apex for CRM customers, and to open the APIs to existing Marketing Cloud Engagement integrations.
