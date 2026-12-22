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

State the review decision in `verdict`. In `evidence`, include the MR URL,
the reason for the decision, what you checked, coverage gaps and any
verified findings with locations. Identify skipped or incomplete reviews
explicitly.
