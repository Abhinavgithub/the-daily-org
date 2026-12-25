---
title: Calling the Salesforce API without a browser using Client Credentials
original_title: "Salesforce API sign-in without a browser: client credentials with an External Client App"
url: https://dev.to/mthuku/salesforce-api-sign-in-without-a-browser-client-credentials-with-an-external-client-app-1klh
source: dev.to
source_type: community
date: 2026-12-25
section: integration
personas:
  - developer
  - admin
tags:
  - oauth-2-0
  - client-credentials-flow
  - external-client-app
  - rest-api
  - my-domain
authors:
  - Thuku
why_read: You will learn how to set up an External Client App with the client credentials flow, get a token from your My Domain, and avoid the two gotchas that stop a first API call from working.
interest_score: 6
depth_score: 7
novelty_score: 5
utility_score: 8
model: anthropic/claude-haiku-5.5
---

Backend integrations such as nightly syncs, webhook handlers and data exports have no user to approve a browser prompt, so the OAuth 2.0 client credentials flow suits them. The author tested the steps on a Winter '27 (API v68.0) Developer Edition org, noting that External Client Apps have replaced Connected Apps for new orgs and that the setup screens have moved.

The setup has three parts. The External Client App is created in External Client App Manager with OAuth enabled, the api scope and the Client Credentials Flow ticked, and the secret kept out of source control. On the Policies tab a Run As user must then be chosen, ideally a dedicated integration user with minimal access, because every call runs with that user's permissions. The consumer key and secret are then copied from the OAuth Settings, after a verification code emailed by Salesforce is entered.

A token is requested by posting the key and secret to the My Domain URL rather than login.Salesforce.com. The response contains an access token and instance URL but no refresh token, so a new token is requested when the session expires, two hours by default. The article gives a table mapping the common errors, such as invalid_client_id, invalid_client and a missing Run As user, to their usual causes.

Two pitfalls are highlighted. A bare percent sign in a SOQL LIKE filter produces an HTML 400 page, so it must be written as %25. Deleted records return 404 NOT_FOUND in v68.0 rather than ENTITY_IS_DELETED, so code supporting several API versions should check for both. The author also sells a Postman collection of 44 requests, and points to Salesforce's free collection on GitHub for broader coverage.
