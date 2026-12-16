---
kind: alert
title: Salesforce accelerates its move to post-quantum cryptography
original_title: Accelerating Salesforce Crypto-Agile Efforts
url: https://status.salesforce.com/generalmessages/20000292
source: Salesforce Trust
date: 2026-12-16
line: You will learn that Salesforce is bringing forward its post-quantum cryptography transition and which TLS and certificate changes are planned. You will also learn that no customer action is needed yet.
flag: Service notice
facts: Open · began 15 Dec 2026
model: anthropic/claude-haiku-5.5
---

Salesforce is accelerating its planned transition to post-quantum cryptography to protect customers against evolving cryptographic threats. The notice links the move to recent AI-assisted cryptographic research and guidance from U.S. cybersecurity agencies, though it says these developments do not pose an immediate, widespread threat to existing cryptography. No customer action is required at this time.

The planned changes are to support TLS 1.3 with hybrid ML-KEM on every customer-facing traffic path, on outgoing connections from Salesforce to external endpoints, and on other internal high-value assets. Salesforce also plans to deprecate P-256 support for TLS 1.3 and 1.2 connections, and to fully retire certificates backed by P-256 key strength. The approach stays grounded in NIST-standardized algorithms, hybrid methods during the transition, risk-based prioritization and validation before deployment.

Salesforce will announce all changes in advance on its Trust site, including any steps customers must take to keep compatibility and avoid service disruption. Readers who depend on P-256 certificates or TLS 1.2 connections to Salesforce should watch that site for dates.
