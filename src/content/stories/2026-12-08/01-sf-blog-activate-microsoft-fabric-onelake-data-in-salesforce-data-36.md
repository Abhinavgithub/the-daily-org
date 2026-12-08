---
title: Reading Microsoft Fabric OneLake tables in Data 360 without copying the data
original_title: Activate Microsoft Fabric OneLake Data in Salesforce Data 360 with Zero Copy File Federation
url: https://www.salesforce.com/blog/activate-microsoft-fabric-onelake-data-salesforce-data-360-zero-copy/
source: Salesforce Blog
source_type: official
date: 2026-12-08
section: data-cloud
personas:
  - architect
  - admin
  - developer
tags:
  - zero-copy
  - data-360
  - microsoft-fabric-onelake
  - iceberg
  - delta-tables
  - data-federation
authors:
  - Gagan Sarawgi
why_read: You will learn how Data 360 federates Delta tables in Microsoft Fabric OneLake through an Iceberg REST catalog, how to set up the connection and data streams, and the limits to plan around, including the beta Zero Copy Data Sharing into OneLake.
interest_score: 8
depth_score: 7
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How Data 360 reads OneLake tables in place, without copying them
  steps:
    - OneLake exposes Delta tables as Iceberg
    - Data 360 queries the Iceberg REST catalog
    - Catalog points to the Parquet files
    - Data 360 reads files at storage layer
image: https://www.salesforce.com/blog/wp-content/uploads/sites/2/2026/12/image_2a3df8.png?strip=all&#038;quality=95
also:
  - title: "Email Deliverability Across Salesforce: Marketing Cloud, Account Engagement & Sales Cloud Compared"
    url: https://www.salesforce.com/blog/email-deliverability-across-salesforce-marketing-cloud-account-engagement-sales-cloud-compared/
    source: Salesforce Blog
figure_image: /figures/2026-12-08/01-sf-blog-activate-microsoft-fabric-onelake-data-in-salesforce-data-36.png
---

Zero Copy File Federation with Microsoft Fabric OneLake is now generally available. It lets Data 360 read Delta tables in a OneLake lakehouse directly, through an Iceberg-compatible catalog, without copying the data into Data 360 or building and maintaining pipelines. The article presents this as a way to combine CRM records with analytics, finance and operational data so that Salesforce, marketing and Agentforce can all work from the same context.

The mechanism rests on open standards. OneLake presents Delta tables in Apache Iceberg format, and Data 360 connects to the OneLake Iceberg REST catalog, which lists namespaces and tables and points to where each table's metadata and files live. Data 360 then reads the underlying Parquet files at the storage layer and runs queries on its own compute. Partitioning and selective filters reduce the data scanned, and when a Delta table changes, OneLake refreshes the Iceberg metadata so Data 360 sees the latest committed version. Access is granted through an application registered in Microsoft Entra ID, scoped to the workspace or lakehouse.

The article walks through a retailer, Northern Trail Outfitters, that uses the approach to show each customer's last 10 transactions on Salesforce account pages, to give service agents warranty and transaction context, and to trigger marketing emails at spending thresholds. Setup involves registering the application, enabling two Fabric Admin tenant settings, granting Contributor or Read and ReadAll permissions, creating a connection in Data 360 Setup, and creating data streams that produce external data lake objects. Those objects are then mapped to data model objects and resolved into unified profiles.

Limits to note: change data capture is not supported for this connector at launch, and performance depends on table size and layout. Usage is billed as Data 360 data federation by rows accessed. The reverse direction, Zero Copy Data Sharing from Data 360 into OneLake, is in beta under the Salesforce Beta Services Terms and may change before general availability.
