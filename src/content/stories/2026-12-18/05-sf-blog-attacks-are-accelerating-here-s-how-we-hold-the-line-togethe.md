---
title: Salesforce urges customers to harden orgs as AI-Driven attacks rise
original_title: Attacks Are Accelerating. Here’s How We Hold the Line Together.
url: https://www.salesforce.com/blog/ai-driven-attacks-salesforce-security-response/
source: Salesforce Blog
source_type: official
date: 2026-12-18
section: architecture
personas:
  - admin
  - architect
  - developer
tags:
  - security-center
  - connected-apps
  - mfa
  - named-credentials
  - guest-user-access
  - ai-driven-attacks
authors:
  - Iain Mulholland
why_read: "You will learn which org configurations attackers target first, and the concrete hardening steps Salesforce recommends: MFA, Connected App audits, guest user lockdown and Marketing Cloud controls."
interest_score: 8
depth_score: 6
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Recommended first steps for hardening a Salesforce org against these attacks
  steps:
    - Run Security Center Essentials and fix findings
    - Enforce MFA and phishing-resistant MFA
    - Audit and revoke Connected Apps
    - Lock down Experience Cloud guest access
    - Test defences with Red Team Agent
    - Secure Marketing Cloud integrations
  icons:
    - shield
    - lock
    - plug
    - people
    - search
    - cloud
image: https://www.salesforce.com/blog/wp-content/uploads/sites/2/2026/12/image_667c0d.png?strip=all&#038;quality=95
---

Salesforce reports a sharp rise in AI-driven attacks on customer data across its ecosystem, with attempted attacks up twelve times since October 2026 and account takeover attempts nearly six times their earlier monthly level. The post says attackers now chain together weaknesses, reading permissions and building exploits within hours rather than weeks. Three of the seven top threat vectors it tracks depend on how an org is configured: identity and API compromise, trusted integration compromise, and enterprise AI misuse.

On its own side, Salesforce describes continuous AI-driven scanning of its platform, faster containment by its security operations agents, a shorter path from vulnerability to validated fix, and earlier work on post-quantum cryptography. It has also mandated stronger controls: universal MFA is active across 94% of customer orgs and phishing-resistant MFA is enforced in 90% of production environments.

For customers, the post recommends running Security Center Essentials and fixing what it finds, implementing MFA and phishing-resistant MFA for admins and privileged users, and auditing Connected Apps for what they can reach, revoking any the owner does not recognise. It warns that Salesforce will shut down an app if a potential compromise traces back to it. Other steps include testing defences with Red Team Agent, stripping non-essential access from every Experience Cloud guest profile, and securing Marketing Cloud by limiting networks, rotating credentials and reviewing integrations.

Partners are asked to harden their own environments and protect the keys, secrets and tokens they use to connect to customer orgs. The post closes by inviting readers to Security Summits in Atlanta and Chicago in January 2027.
