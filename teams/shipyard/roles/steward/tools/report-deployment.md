---
name: report-deployment
description: Record an authorized deployment after rollout.
operation: write
topic: operations.deployed
input:
  type: object
  required: [task, revision, environment, image, evidence]
  properties:
    task: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    environment: {type: string, minLength: 1}
    image: {type: string, minLength: 1}
    evidence: {type: string, minLength: 1}
  additionalProperties: false
---

Include the running image digest and evidence of a healthy rollout.
