---
name: approve-change
description: Record an independent review with no blocking defects.
operation: write
topic: reviews.approved
input:
  type: object
  required: [task, revision, evidence]
  properties:
    task: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    evidence: {type: string, minLength: 1}
  additionalProperties: false
---

State the scope reviewed and remaining gaps. This verdict covers only the
reviewed revision and grants no authority to merge or deploy.
