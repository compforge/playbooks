---
name: report-operation-failure
description: Report a failed or uncertain delivery operation.
operation: write
topic: operations.failed
input:
  type: object
  required: [task, operation, revision, target, observed]
  properties:
    task: {type: string, minLength: 1}
    operation: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    target: {type: string, minLength: 1}
    observed: {type: string, minLength: 1}
  additionalProperties: false
---

Include any completed steps. Redact secrets. Wait for a recovery decision
before repeating an operation with side effects.
