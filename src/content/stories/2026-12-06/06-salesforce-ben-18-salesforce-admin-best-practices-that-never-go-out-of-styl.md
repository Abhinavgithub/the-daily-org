---
title: Eighteen practical habits for Salesforce admins that outlast any release
original_title: 18 Salesforce Admin Best Practices That Never Go Out of Style
url: https://www.salesforceben.com/18-salesforce-admin-best-practices-that-never-go-out-of-style/
source: Salesforce Ben
source_type: community
date: 2026-12-06
section: flow-and-admin
personas:
  - admin
  - architect
tags:
  - admin-best-practices
  - flow-descriptions
  - record-id
  - custom-permissions
  - validation-rules
  - external-id
authors:
  - Tom M
why_read: You will come away with a set of practical admin habits covering documentation, testing as real users, safer permissions and integrations, and handling historical records. Most are well-known to experienced admins, but the reasoning behind each is useful to share with a team.
interest_score: 6
depth_score: 6
novelty_score: 3
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: none
also:
  - title: Salesforce Launches AIforce Cert Two Months After SIforce Rename
    url: https://www.salesforceben.com/salesforce-launches-aiforce-cert-two-months-after-siforce-rename/
    source: Salesforce Ben
held_from: 2026-12-03
---

The article gathers eighteen admin practices that go beyond what Trailhead and certification typically cover, drawing on a Salesforce subreddit discussion. Early tips cover including the Record ID in exported reports, with a CASESAFEID Formula Field for objects where reports are re-imported, and giving Flows and every Flow element meaningful descriptions so future admins can follow the logic. It also recommends asking what problem a stakeholder is trying to solve before building their requested fix, and documenting why a configuration exists, not only what it does.

The middle of the list covers tracking what automation changes, for example through a change log field, though the author notes this does not replace field history tracking. It advises testing as real users with different permissions rather than only as a system administrator, and reviewing field usage before removing fields, since low usage does not prove a field is safe to delete. It also suggests starting from a restrictive security model, pushing back on making every field required, and considering existing records before changing validation or fields.

The final tips include using Custom Permissions instead of Profile checks for bypass logic, giving integrations their own user accounts, deactivating rather than deleting picklist values, using relative date filters in reports, and reviewing the owners of scheduled jobs and the running user on dashboards. The article closes by advising caution with renaming API Names, which integrations and code may depend on, and using External IDs to match records across systems.
