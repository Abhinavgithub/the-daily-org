---
title: Connecting a Node.js service to Salesforce with the OAuth JWT bearer flow
original_title: How to Connect a Node.js Service to Salesforce with the OAuth JWT Bearer Flow
url: https://dev.to/procyon-vignesh/how-to-connect-a-nodejs-service-to-salesforce-with-the-oauth-jwt-bearer-flow-3lgm
source: dev.to
source_type: community
date: 2026-12-21
section: integration
personas:
  - developer
  - architect
tags:
  - oauth-jwt-bearer
  - connected-app
  - node-js
  - rest-api
  - certificate-auth
authors:
  - B Vignesh
why_read: You will learn how to set up a certificate-based Connected App, pre-authorize an integration user, mint a signed JWT in Node.js and exchange it for an access token. The piece also covers the common invalid_grant errors and how to handle the token securely.
interest_score: 6
depth_score: 7
novelty_score: 4
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: The service signs a JWT and exchanges it for an access token before calling the API
  steps:
    - Sign JWT with private key (RS256)
    - POST assertion to /services/oauth2/token
    - Receive access_token and instance_url
    - Call REST API with Bearer token
held_from: 2026-12-18
---

The JWT bearer flow suits backend jobs that must call the Salesforce API without a person logging in. Instead of a password or browser redirect, the service signs a short-lived token with a private key, and Salesforce validates it against a certificate uploaded to the app. The article sets out what is needed: an org where you can create an app, Node.js 18 or later for built-in fetch, and OpenSSL to create a key pair.

The setup has two halves. First, an OpenSSL command produces a private key and a public certificate, the certificate being the one uploaded to Salesforce. Second, in App Manager the author creates a Connected App with OAuth enabled, a required but unused callback URL, digital signatures, and the api scope, optionally with refresh_token and offline_access. The Consumer Key becomes the client_id, and the integration user must be pre-authorized through Permitted Users and assigned a profile or Permission Set. The article notes that newer orgs may steer towards External Client Apps, with the same flow and different screens.

In code, the Node.js example signs a token with the jsonwebtoken library using RS256, with the consumer key as issuer, the username as subject, the login URL as audience and a three-minute expiry. It posts this assertion to the token endpoint with the JWT bearer grant type and receives an access token and instance_url. A second script runs a SOQL query against the REST API, and the author advises using the returned instance_url rather than a hard-coded host.

The article closes with a table of common errors, including invalid_grant when the user has not approved the consumer or the audience is wrong, and certificate or clock mismatches. Its security advice is to keep the private key in a secret manager, rotate the certificate before it expires, cache tokens until near expiry, and grant the integration user the minimum permissions it needs.
