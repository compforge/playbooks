---
name: submit-design
description: Share a design for implementation and verification.
operation: write
topic: designs.proposed
input:
  type: object
  required: [task, proposal, constraints, risks]
  properties:
    task: {type: string, minLength: 1}
    proposal: {type: string, minLength: 1}
    constraints: {type: string, minLength: 1}
    risks: {type: string, minLength: 1}
  additionalProperties: false
---

Include the recommended approach, affected interfaces and a failure case.
Identify any decision that still needs the Leader.
