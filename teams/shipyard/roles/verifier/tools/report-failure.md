---
name: report-failure
description: Report a confirmed defect to the developer.
operation: write
topic: verification.failed
input:
  type: object
  required: [task, revision, reproduction, expected, observed]
  properties:
    task: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    reproduction: {type: string, minLength: 1}
    expected: {type: string, minLength: 1}
    observed: {type: string, minLength: 1}
  additionalProperties: false
---

Give the smallest failing case. For deployed checks, include the environment
and running digest with the observations.
