---
name: submit-change
description: Share a candidate for independent verification.
operation: write
topic: changes.ready
input:
  type: object
  required: [task, base, revision, summary, evidence]
  properties:
    task: {type: string, minLength: 1}
    base: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    summary: {type: string, minLength: 1}
    evidence: {type: string, minLength: 1}
  additionalProperties: false
---

Publish once per immutable revision. Include the agreed behavior in the
summary and the checks run, observed results and gaps in the evidence.
