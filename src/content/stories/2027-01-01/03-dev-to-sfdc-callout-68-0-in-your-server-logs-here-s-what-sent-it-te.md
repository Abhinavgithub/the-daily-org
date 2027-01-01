---
title: What sends the SFDC-Callout/68.0 User-Agent, and how Apex callouts behave in tests
original_title: SFDC-Callout/68.0 in your server logs? Here's what sent it, tested
url: https://dev.to/samarth_ahuja_e461f83d0db/sfdc-callout680-in-your-server-logs-heres-what-sent-it-tested-33d3
source: dev.to
source_type: community
date: 2027-01-01
section: integration
personas:
  - developer
  - architect
tags:
  - apex-callouts
  - user-agent
  - sfdc-stack-depth
  - queueable
  - named-credentials
authors:
  - Samarth Ahuja
why_read: You will learn what produces the SFDC-Callout User-Agent string and why it changes with each release, why a missing Content-Type turns a JSON body into a form post, and how Sfdc_stack_depth blocks chained callouts so that a Queueable is needed in place of @future. The timeout behaviour is covered too.
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: none
---

When a web server log, firewall or API gateway shows SFDC-Callout/68.0, the request came from Apex in a Salesforce org making an HTTP callout. The author sent callouts from a Winter '27 Scratch Org and a Spring '27 pre-release org to public echo services, and called an Apex REST service of their own. The version in the string is the release the org runs, not the API version of the class: classes saved at 62.0 through 68.0 all sent 68.0, while a Spring '27 org sent 69.0. The string changes with each release, so an allow rule for one exact version will break on upgrade weekends, and it cannot be trusted as proof of origin.

The default headers include a browser-style Accept value, so an API that chooses its format from Accept may answer with HTML. No org Id, user or credentials are sent unless the code adds them. The most important trap is a POST with a JSON body and no Content-Type, which Salesforce sends as application/x-www-form-urlencoded; the fix is to set application/json explicitly on every callout that has a body. Calling setHeader on User-Agent replaces the default, which helps partners tell integrations apart.

Sfdc_stack_depth is added to every callout, and when a request carrying it reaches Apex in a Salesforce org, further callouts fail with "Callout loop not allowed", even when the value is 0. The author found that an @future callout fails the same way, while a Queueable implementing Database.AllowsCallouts works, so the service should answer first and forward from a Queueable. Default timeouts are 10 seconds, and the maximum setTimeout value is 120000 ms. A read timeout does not mean the other side did nothing, so retries must be safe to repeat.
