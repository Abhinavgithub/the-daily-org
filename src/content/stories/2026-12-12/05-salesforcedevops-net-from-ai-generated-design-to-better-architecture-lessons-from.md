---
title: How architect review turned an AI-Generated Data 360 design into a better one
original_title: "From AI-Generated Design to Better Architecture: Lessons From MeshMesh Maestro"
url: https://salesforcedevops.net/index.php/2026/12/08/meshmesh-maestro-architects-ai-implementation-agents-part-2/
source: SalesforceDevOps.net
source_type: community
date: 2026-12-12
section: agentforce-and-ai
personas:
  - architect
  - developer
tags:
  - data-360
  - batch-transforms
  - ai-implementation-agents
  - design-review
  - meshmesh-maestro
authors:
  - Mehmet Gökmen Orun
why_read: You will see how an experienced architect challenged an AI agent's Data 360 batch transform design, which questions exposed weak assumptions, and why the agent's own self-assessment needed checking. The reader learns a practical review method for working with implementation agents.
interest_score: 6
depth_score: 6
novelty_score: 5
utility_score: 5
model: anthropic/claude-haiku-5.5
figure:
  kind: compare
  caption: The author's review changed the agent's design between the first build and the rebuilt version
  left:
    heading: Interim implementation
    points:
      - Generic transform names
      - Repeated filters
      - Null checks only for contact points
  right:
    heading: Rebuilt design
    points:
      - Descriptive transform names
      - Redundant processing reduced
      - Placeholder values treated separately
  icons:
    - code
    - check
image: https://salesforcedevops.net/wp-content/uploads/2026/12/image-4.png
held_from: 2026-12-09
---

The author continues a three-part series on using AI implementation agents, here MeshMesh Maestro, to build Data 360 batch transforms. After an initial plan, he moved to iterative development: he fixed a load issue in the editor, then reviewed the transforms and found repeated filters, generic names and extra maintenance complexity.

He pushed on design quality. He pointed out that a value being present does not make it suitable for identity resolution, since empty strings, placeholder emails and shared phone numbers need different handling. He asked for descriptive transform names and for reasons behind choices such as surrogate foreign keys inside a transform rather than in the source stream, so the reasoning could feed future recipes.

The agent then re-scored its work across correctness, completeness, clarity and cost-effectiveness, and revised its earlier scores downward. The author treats these as qualitative self-assessments, not measurements. He notes that open decisions remained, including mappings, Lead treatment, consent and identity rules, and that the rebuilt transforms had not yet been run against data.

He argues that an architect's main contribution is knowing which questions to ask, such as what assumptions the data rests on, what happens to non-conforming records and how the solution will be verified. He also suggests turning repeated findings into reusable rules, documentation or validation steps, so that agents cannot proceed without the required evidence.
