---
kind: alert
title: Service disruption on 26 instances hosted in the IA6 data center is resolved
original_title: "Service Cloud Voice, core Service, search: service disruption on 26 instances"
url: https://status.salesforce.com/incidents/20004623
source: Salesforce Trust
date: 2026-12-07
line: Readers learn that an outage affecting Service Cloud Voice, core Service and search on 26 instances, traced to name lookup servers in the IA6 data center, has been declared resolved, and what to check if they still cannot log in.
flag: Incident
facts: Resolved · began 6 Dec 2026 · 26 instances
model: anthropic/claude-haiku-5.5
---

Salesforce Trust reports a service disruption affecting 26 instances of Service Cloud Voice, core Service and search, which began on 6 Dec 2026 and is now resolved. The cause was that name lookup servers in the IA6 data center stopped responding, blocking outbound connections, and a firewall was power cycled and a standby device rebooted to restore connectivity. The incident was expanded to all instances hosted in IA6, and no recent deployments were found to be linked to it, so recent configuration changes to those servers are being examined. Some customers may still be unable to log in while services recover, and Salesforce will investigate the technical trigger and the underlying cause before taking preventive action.
