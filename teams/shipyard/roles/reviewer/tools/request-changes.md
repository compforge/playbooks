---
name: request-changes
description: Report a blocking defect to the developer.
operation: write
topic: reviews.changes_requested
input:
  type: object
  required: [task, revision, findings, reproduction]
  properties:
    task: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    findings: {type: string, minLength: 1}
    reproduction: {type: string, minLength: 1}
  additionalProperties: false
---

Identify the location, trigger, expected behavior and observed impact.
Use this only for a blocking review of a submitted revision.
