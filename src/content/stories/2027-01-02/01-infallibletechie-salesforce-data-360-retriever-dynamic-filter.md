---
title: Filtering a Data 360 Retriever by a rolling 60-day cutoff for Agentforce
original_title: Salesforce Data 360 Retriever Dynamic Filter
url: https://www.infallibletechie.com/2027/01/salesforce-data-360-retriever-dynamic-filter.html
source: InfallibleTechie
source_type: community
date: 2027-01-02
section: agentforce-and-ai
personas:
  - admin
  - developer
  - architect
tags:
  - data-360-retriever
  - dynamic-filter
  - search-index
  - prompt-builder
  - agentforce-employee-agent
authors:
  - Magulan Duraipandian
why_read: You will see how to expose a Closed Date Time field in a Search Index, enable a runtime dynamic filter on a Retriever, and feed it a date calculated by a Template-Triggered Prompt Flow. You will also see how the resulting Prompt Template is wired into an Employee Agent as an action.
interest_score: 7
depth_score: 8
novelty_score: 6
utility_score: 8
model: anthropic/claude-haiku-5.5
figure:
  kind: steps
  caption: How the 60-day cutoff reaches the Retriever, in the order the article builds it
  steps:
    - Data Stream for the Case object
    - Search Index with Closed Date Time for filtering
    - Retriever with dynamic filter
    - Prompt Flow calculates the 60-day cutoff
    - Prompt Template uses the Retriever
    - Employee Agent action runs it on a Case
image: https://www.infallibletechie.com/wp-content/uploads/2027/01/Field-Filter-Salesforce-Data-360-Search-Index-1024x591.png
figure_image: /figures/2027-01-02/01-infallibletechie-salesforce-data-360-retriever-dynamic-filter.png
---

The post walks through building an Agentforce Employee Agent that finds similar Case records closed in the last 60 days. Static retrieval filters are described as a poor fit for support work, because a hardcoded date needs constant upkeep. The author instead proposes a dynamic filter whose value is supplied at runtime by a Flow.

The setup begins in Data 360 with a Data Stream for the standard Case object, followed by mapping key fields such as Case Number, Subject, Description, Source Record Id and Closed Date Time to the Case Data Model Object. A Search Index is then built on that object, and the article stresses that Closed Date Time must be added under Fields for Filtering, because only those fields can be filtered by the Retriever. A Custom Retriever is created in Einstein Studio with a Greater Than or Equal To filter on Closed Date Time, with the Dynamic toggle enabled.

The cutoff is computed in a Template-Triggered Prompt Flow, which uses a formula resource to take today's date minus 60 days and append a midnight timestamp. That value is passed into a Flex or Record Summary Prompt Template, which also contains the Retriever and a prompt that renders each result as a bulleted entry with a clickable Case Number link. The template is then added to the Employee Agent as a generatePromptResponse action, and a subagent routes the request so it runs when the user is on a Case record.

The article closes by reproducing the full Agent configuration, including its instructions, context variables and action definitions.
