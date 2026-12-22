---
name: report-mr
description: Report the opened or updated PR or MR.
operation: write
topic: operations.mr_created
input:
  type: object
  required: [task, url, base, revision, patch]
  properties:
    task: {type: string, minLength: 1}
    url: {type: string, minLength: 1}
    base: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    patch: {type: string, minLength: 1}
  additionalProperties: false
---

Identify the base branch, exact head commit and source patch after confirming
the remote request.
