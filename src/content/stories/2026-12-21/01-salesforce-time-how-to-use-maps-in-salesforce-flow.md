---
title: Using maps to look up Records in flow without loops
original_title: How to Use Maps in Salesforce Flow
url: https://salesforcetime.com/2026/12/20/how-to-use-maps-in-salesforce-flow/
source: Salesforce Time
source_type: community
date: 2026-12-21
section: flow-and-admin
personas:
  - admin
  - developer
tags:
  - flow-builder
  - get-records
  - maps
  - spring-27
  - assignment-element
  - record-types
authors:
  - Yumi Ibrahimzade
why_read: You will learn how the Spring '27 map option on Get Records lets a flow pull a record by key, with the record type lookup as a worked example, and which limits apply. It is a practical change for anyone building Record-Triggered or Autolaunched Flows.
interest_score: 7
depth_score: 6
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How a flow uses a map from Get Records to set each Work Order's record type
  steps:
    - Get Records stores record types as a map
    - Loop through the Case records
    - Use Case Type as the key
    - Assignment sets the record type ID
image: https://salesforcetime.com/wp-content/uploads/2026/12/image-43.png
figure_image: /figures/2026-12-21/01-salesforce-time-how-to-use-maps-in-salesforce-flow.png
---

Flow has long lacked the maps that Apex developers take for granted, forcing builders into loops, Collection Filter elements or workarounds. From the Spring '27 release, the Get Records element can store its results as a map keyed by text instead of a plain list. With unique keys, a field of a specific record can be read directly by its key in Action, Subflow, Assignment and Decision elements. Non-unique keys let each key hold a collection of records.

The worked example creates a Work Order for each Case and sets its record type from the Case Type. A single Get Records call retrieves the Work Order record types and stores their names and IDs as a map. A Loop then walks the Case records, and an Assignment element reads the matching ID by using the Case Type as the key. The debug logs confirm that each Work Order gets the right record type ID.

The post lists several constraints. The Get Records element must be set to return multiple records, and fields must be stored either automatically or chosen explicitly. The Map output type cannot be combined with Hierarchical Data Structure, which is in Beta. Keys must be text, and the Allow Multiple Values per Key option should be cleared when only one record per key is wanted. Screen Flows do not yet support the feature, while Record-Triggered, Schedule-Triggered, Platform Event-Triggered and Autolaunched Flows do. The author notes that Flow's maps are still less capable than Apex maps.
