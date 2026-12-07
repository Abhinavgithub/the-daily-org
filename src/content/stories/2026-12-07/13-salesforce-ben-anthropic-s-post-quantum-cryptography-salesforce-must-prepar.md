---
title: "Post-quantum cryptography migration: what Salesforce customers should check now"
original_title: "Anthropic’s Post-Quantum Cryptography: Salesforce Must Prepare"
url: https://www.salesforceben.com/anthropics-post-quantum-cryptography-salesforce-must-prepare/
source: Salesforce Ben
source_type: community
date: 2026-12-07
section: architecture
personas:
  - architect
  - admin
  - developer
tags:
  - post-quantum-cryptography
  - tls-1-3
  - shield-platform-encryption
  - named-credentials
  - harvest-now-decrypt-later
authors:
  - Ross Collie
why_read: You will learn what the recent Anthropic research and US government statement mean for Salesforce security, which parts of encryption Salesforce owns and which are yours, and a practical checklist for PQC readiness.
interest_score: 6
depth_score: 6
novelty_score: 5
utility_score: 6
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: A practical sequence for preparing Salesforce for post-quantum cryptography
  steps:
    - Read Salesforce's PQC document
    - Check TLS version across the org
    - Inventory every connection's encryption
    - Update middleware and integrations
    - Ask vendors about their PQC plans
  icons:
    - doc
    - shield
    - search
    - plug
    - people
held_from: 2026-12-04
---

A recent theoretical attack on the lattice mathematics behind NIST's post-quantum cryptography standards has prompted calls for faster migration. Anthropic published four papers in late November showing that some lattice problems could be solved much faster than previously thought, using an internal Claude model. The Cryptography Incident Review Group reviewed the work and concluded that it falls well short of compromising current standards, but that migration should continue and perhaps accelerate.

The US government followed with a joint statement on December 2 that frontier AI models had shown evidence of solving hard, previously unsolved math problems, with implications for cryptography. OpenAI and several major technology companies, including Amazon, Google and Microsoft, publicly backed the call to accelerate. NIST has set 2030 as the date to deprecate quantum-vulnerable public-key cryptography and 2035 as the cut-off for its use, and it warns of harvest-now-decrypt-later attacks in which stolen encrypted data is kept until it can be decrypted.

The article separates what Salesforce secures from what customers must manage. Salesforce owns inbound TLS and default Hyperforce encryption, and it has encouraged TLS 1.3, the only version that supports post-quantum cryptography. Customers remain responsible for middleware keys, the security of external endpoints reached through Apex callouts and Named Credentials, Connected Apps and ETL tools, and self-managed keys used with Shield Platform Encryption BYOK. Sensitive data in Health Cloud, Financial Services Cloud and Data 360 should be prioritized.

The practical checklist starts with reading Salesforce's latest post-quantum cryptography document, then checking the TLS version across the org. Next, inventory every inbound and outbound connection with its encryption method, including RSA key exchange, and review middleware settings in MuleSoft. Finally, the author advises asking vendors about their PQC plans, choosing the highest security level each system supports, and checking whether regulations such as those for US public-sector work and Government Cloud apply.
