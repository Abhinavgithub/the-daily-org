---
title: Why shared Granola notes fail to sync to Salesforce
original_title: Granola Not Syncing to Salesforce? Check the Shared Folder and Note Owner
url: https://dev.to/frederic_dee5da6a9d4fc7fa/granola-not-syncing-to-salesforce-check-the-shared-folder-and-note-owner-16lc
source: dev.to
source_type: community
date: 2026-12-29
section: integration
personas:
  - admin
  - architect
tags:
  - granola
  - salesforce-connector
  - integration-user
  - personal-connection
  - sharing-inheritance
  - salesforce-activities
authors: []
why_read: You will learn how the Granola Salesforce connector picks which account sends a note, why subfolders inherit Sharing Rules, and how notes added before sync was enabled are skipped. You will also learn how to tell a missing Salesforce Event from a failed Note.
interest_score: 6
depth_score: 7
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: Folder sync uses the note owner's Salesforce connection, so the first check is which account is connected
  steps:
    - Note added to shared folder
    - Folder sync checks owner's connection
    - Owner's Salesforce account writes the note
    - Note appears in Salesforce
  icons:
    - doc
    - search
    - plug
    - check
figure_image: /figures/2026-12-29/02-dev-to-granola-not-syncing-to-salesforce-check-the-shared-folder-an.png
---

A shared Granola folder can show one rep's meeting in Salesforce while another's never arrives, even though a manual save of the same note works. The explanation is account selection: a manual save uses the sender's Salesforce connection, while automatic folder sync uses the note owner's. If the owner never connected Salesforce personally, their notes will not sync, so the first check is whether an integration user is connected under Connect and then Salesforce in Granola.

Visibility and sync rules are separate. A subfolder inherits its parent's sharing, so a colleague can read a note in a subfolder even when Salesforce sync is enabled only on the parent. Each folder has its own Salesforce setting, and when a Space and a folder both have settings, the folder's own settings take priority. The article's timeline example shows that notes already in a folder when sync is enabled are skipped, while notes added after activation can sync once the owner connects.

A Salesforce Note and an Event are written independently, so a missing Event does not mean the whole delivery failed. Check the Activity Timeline with All activities, Events included and a wider date range, and remember that sharing permissions still apply. Avoid removing and re-adding a note as a retry, because that can delete the Salesforce records Granola created. The article closes with a practical test: find a note the owner added after activation that nobody saved manually, and check whether it appears once that owner connects.
