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

Identify the original MR or patch in the task. Include findings, supporting
locations and coverage gaps, or explain why the review could not finish.
