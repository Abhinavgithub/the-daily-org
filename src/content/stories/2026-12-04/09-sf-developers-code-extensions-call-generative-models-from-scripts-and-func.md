---
title: Calling generative models from Data 360 code extension scripts and functions
original_title: "Code Extensions: Call Generative Models from Scripts and Functions"
url: https://developer.salesforce.com/blogs/2026/12/code-extensions-call-generative-models-from-scripts-and-functions
source: Salesforce Developers Blog
source_type: official
date: 2026-12-04
section: data-cloud
personas:
  - developer
  - architect
tags:
  - code-extension
  - data-360
  - generative-model-callouts
  - python
  - search-index-chunking
authors:
  - Deepti Rajagopal
why_read: You will learn how to call org-configured generative models from Data 360 code extension scripts and functions, with worked examples for enriching a DLO and for clause-aware search chunking. You will also see the cost and volume limits to plan around.
interest_score: 7
depth_score: 8
novelty_score: 7
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How a script prepares case text before the model reads it
  steps:
    - Strip HTML and mask contact details
    - Drop near-empty and duplicate cases
    - Call the model once per unique text
    - Write summary and sentiment to a DLO
  icons:
    - code
    - shield
    - robot
    - database
image: https://d259t2jj6zp7qm.cloudfront.net/images/20261203070559/Generic-C-10-e1796310371501.png?w=1000
---

Code Extension lets you run your own Python inside Data 360, and generative model callouts now let those scripts and functions call the models configured in your Salesforce org. The author argues that rules-based code handles predictable work such as cleaning, parsing and filtering, while a model handles judgment, such as summarizing a complaint. Pairing the two means the preparation logic runs next to the data in Data 360, nothing is exported to another system, and the model calls go through the Salesforce LLM Gateway that also serves Salesforce's generative AI features.

The first example is a batch script for support cases. The script strips HTML, masks email addresses and phone numbers, caps text length, drops near-empty cases and removes duplicates before any model call. The llm_gateway_generate_text_col helper then returns a struct per row with status, response, error_code and error_message, so failed rows can be flagged and retried rather than stopping the job. The script writes a summary and a sentiment label back to a new DLO. A single-answer variant, client.llm_gateway_generate_text, is mentioned for one-off prompts.

The second example is a function that replaces default size-based chunking for search indexes. A legal contract is sent to a model that splits it at clause boundaries, marked with a delimiter, and the function turns each section into a chunk. Accessing the model goes through a runtime object the platform passes in, and the author suggests the same approach for call transcripts or manuals. The article closes by stressing that every row or document is a model call, so teams should start with a small sample and check the limits in the developer docs.
