---
name: report-review
description: Send an advisory review to the Leader.
operation: write
topic: reviews.reported
input:
  type: object
  required: [task, base, revision, verdict, evidence]
  properties:
    task: {type: string, minLength: 1}
    base: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    verdict: {type: string, minLength: 1}
    evidence: {type: string, minLength: 1}
  additionalProperties: false
---

Copy `task`, `base` and `revision` unchanged from the original
`operations.mr_created` post. Include its ID and MR URL in `evidence`.
State the decision in `verdict`, including a skip or incomplete review.
Explain why in `evidence` with the scope checked, any gaps and verified
findings with locations. Include the resolved base commit when available.
