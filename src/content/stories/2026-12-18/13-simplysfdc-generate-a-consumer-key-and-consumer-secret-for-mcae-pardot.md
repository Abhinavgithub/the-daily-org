---
title: Creating an External Client App for the Account Engagement API
original_title: Generate a Consumer Key and Consumer Secret for MCAE/Pardot API
url: https://www.simplysfdc.com/2026/12/generate-consumer-key-and-consumer.html
source: SimplySfdc
source_type: community
date: 2026-12-18
section: integration
personas:
  - admin
  - architect
  - developer
tags:
  - external-client-app
  - pardot-api
  - oauth
  - consumer-key
  - account-engagement
authors:
  - Unknown
why_read: You will know how to create an External Client App with the pardot_api scope, where to find the Consumer Key and Secret, and what else an Account Engagement API integration needs. The piece is brief and only covers setup, not the token flow itself.
interest_score: 6
depth_score: 5
novelty_score: 4
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The main steps to create the External Client App and get the API credentials
  steps:
    - Create External Client App in Setup
    - Enable OAuth and add pardot_api scope
    - Wait 10 to 15 minutes for readiness
    - Copy Consumer Key and Consumer Secret
    - Gather Business Unit ID and access token
image: https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhouSCQR814SYMIAxm2SZ0AhyphenhyphenlmkcLMbykskmfueadwmhpZQvkXVsiRuFn5Ov_ychaaBkn7Ag_tZiibjbiIPzt9QUeAJBZjeCiGDYVdGtJRgyp4YReYbLf0nSQtDhP8wM0h4qpzRTOzwAxqi_CvT61xcZgbHfuxiyNRmkwqVUkUY3DoGmN_beF018Hc7Vk/w1200-h630-p-k-no-nu/image.png
held_from: 2026-12-15
---

Salesforce now recommends External Client Apps over traditional Connected Apps for this kind of integration. The article walks through creating one in Setup through External Client App Manager, giving it a name, a contact email and a Local distribution state.

Next it covers OAuth settings. The author enables OAuth, enters a callback URL such as and adds the Manage Pardot services (pardot_api) scope together with the refresh token and offline access scope. Salesforce notes that the app can take 10 to 15 minutes to become ready for authentication after it is created.

The Consumer Key and Consumer Secret are found under Settings, OAuth Settings, App Settings, through the Consumer Key and Secret button. The article advises keeping the secret out of emails and out of scripts stored in source control.

Finally, it lists the other values the Account Engagement API needs: the Consumer Key as the OAuth Client ID, the Consumer Secret as the OAuth Client Secret, an access token obtained through Salesforce OAuth, and a Business Unit ID beginning with 0Uv, found under Business Unit Setup. The authenticating user must have Account Engagement access and SSO enabled.
