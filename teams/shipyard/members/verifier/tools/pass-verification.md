---
name: pass-verification
description: Record evidence that required cases passed.
operation: write
topic: verification.passed
input:
  type: object
  required: [task, revision, evidence]
  properties:
    task: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    evidence: {type: string, minLength: 1}
  additionalProperties: false
---

Include cases, expected and observed behavior and reproducible commands.
Identify the environment and image digest for deployed checks.
