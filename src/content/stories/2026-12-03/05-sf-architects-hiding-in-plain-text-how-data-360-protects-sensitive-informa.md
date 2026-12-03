---
title: Data 360 masks sensitive values in Free Text at query time
original_title: "Hiding in Plain Text: How Data 360 Protects Sensitive Information"
url: https://www.salesforce.com/blog/unstructured-data-masking/
source: Salesforce Architects
source_type: official
date: 2026-12-03
section: data-cloud
personas:
  - architect
  - admin
tags:
  - dynamic-data-masking
  - data-360
  - unstructured-data
  - data-governance
  - agentforce
  - free-text-field
authors:
  - Srikant Subramaniam
why_read: You will learn how Data 360 extends dynamic data masking to indexed documents and free-text fields, how the detection works, and how masking policies behave for different users. It is a practical governance option for teams grounding agents on documents or logging agent conversations.
interest_score: 7
depth_score: 6
novelty_score: 6
utility_score: 7
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: Masking before this change and with Data 360 unstructured masking
  left:
    heading: Before
    points:
      - Whole document hidden from user
      - Whole text field masked, conversation hidden
      - Or sensitive text fully exposed
  right:
    heading: With Data 360
    points:
      - Only sensitive values masked at query time
      - Rest of the text stays readable
      - Stored data left unchanged
  icons:
    - lock
    - shield
image: https://www.salesforce.com/blog/wp-content/themes/salesforce-blog/dist/images/offer-block/offer-illustration-layout-one.png
---

Much of an organization's sensitive information sits in free text such as emails, chat transcripts and documents, where traditional column-level masking cannot reach. Dynamic data masking in Data 360 now covers documents indexed for search and AI grounding, as well as text fields in data tables such as agent conversation logs. Masking hides only the sensitive values at query time, based on the requesting user's permissions, and the rest of the text stays readable.

For documents, you choose which document objects get automatic content tagging, and tags are generated when the search indexes are created according to a confidence threshold. A masking policy then hides every value carrying a selected tag, such as a PII tag. For text fields, you attach the Free Text Field tag to the column, and Data 360 detects sensitive values inside it at query time, after which you write the policy as you normally would.

Detection uses AI-driven reading of surrounding context rather than fixed patterns alone, so it catches sensitive content such as a diagnosis mentioned in passing and avoids flagging harmless text. Custom classifications for regulated content in a given industry are also supported. The article illustrates this with a loan application, where an underwriter sees the full Social Security and driver's license numbers while a loan specialist sees them masked, with the loan terms readable in both cases. A similar example shows an operations manager reviewing agent transcripts with contact details masked, while dashboards and metrics on the same logs remain unaffected.

Masking does not change stored data and applies to agents connected through APIs or MCP as well as to Agentforce, and to data accessed through zero copy.
