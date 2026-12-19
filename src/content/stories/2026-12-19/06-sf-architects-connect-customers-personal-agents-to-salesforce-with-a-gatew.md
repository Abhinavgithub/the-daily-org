---
title: Letting customers' Personal agents reach Salesforce through a gateway
original_title: Connect Customers’ Personal Agents to Salesforce With a Gateway
url: https://www.salesforce.com/blog/personal-agent-protocol-gateway/
source: Salesforce Architects
source_type: official
date: 2026-12-19
section: architecture
personas:
  - architect
  - developer
tags:
  - personal-agent-protocol
  - api-gateway
  - external-client-app
  - agentforce
  - oauth
authors:
  - Miriam McCabe
why_read: You will learn how the Poppy protocol works from discovery to disconnect, why a gateway and one External Client App can serve agents you cannot preregister, and how to stamp the agent's identity on the records it creates.
interest_score: 7
depth_score: 8
novelty_score: 8
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Poppy flow from discovery to disconnect, as the article describes it
  steps:
    - Agent fetches poppy.json from your domain
    - Agent opens an unauthenticated session
    - Agent requests scopes such as orders and cases
    - Customer signs in and approves the scopes
    - Authorization server issues the agent tokens
    - Gateway runs calls as the signed-in customer
image: https://www.salesforce.com/blog/wp-content/uploads/sites/2/2026/12/flow.png?strip=all&#038;quality=95
held_from: 2026-12-17
---

The article introduces the Personal Agent Protocol, known as Poppy, an open specification that lets a customer's personal agent act for them with limited, revocable access rather than a shared password. It contrasts this with the older options of blocking agents or letting them log in with a customer's credentials. The Architect Relations team built a proof of concept with a gateway, an Experience Cloud site running an Agentforce Service Agent, an External Client App in a trial org, and a test agent.

The protocol defines four roles: the user, the user's personal agent, the company, and a company agent that answers for the company. The agent fetches a poppy.json discovery file from the company's domain, opens an unauthenticated session, and asks for scopes such as orders and cases. The customer signs in and approves those scopes on the company's page, and the company's authorization server issues tokens. The agent's client_id is a URL pointing to a metadata document with its public keys, so the agent does not need to be registered in advance.

For the company side, the article suggests MuleSoft, where the Poppy-specific verification needs a custom policy built with the Policy Development Kit, since the standard JWT policies do not cover it. The authors' own gateway was a standalone TypeScript application of roughly 1,000 lines, and they recommend rate limiting per client_id, separate capacity for agent traffic, and idempotency keys on writes. Dynamic client registration is ruled out at enterprise scale because it needs an initial access token, creates client secrets and stops at 100 clients.

The design uses a single External Client App. The gateway holds the customer's token server-side and starts the Agent API session with bypassUser set to false, so the agent runs as the customer and Sharing Rules apply. Because Salesforce sees only the customer, the authors pass the agent's client_id and name as external session variables and write them onto the Case through an Apex method, so the origin of each case can be reported and acted on.
