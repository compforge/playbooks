---
name: request-delivery
description: Ask the shipper to perform one scoped delivery operation.
operation: write
topic: delivery.requested
input:
  type: object
  required: [task, operation, revision, target, expected]
  properties:
    task: {type: string, minLength: 1}
    operation: {type: string, enum: [open-mr, update-mr, check-ci, build, deploy]}
    revision: {type: string, minLength: 1}
    target: {type: string, minLength: 1}
    expected: {type: string, minLength: 1}
    changePost: {type: string, minLength: 1}
  additionalProperties: false
---

Publish once after checking scope, required gates and authorization. Identify
the exact patch, commit or image digest. Include the change post ID when
available. For a local patch, specify the workspace and assigned files.
Name the repository and branches for a PR or MR, the existing request for
an update, the CI run or commit for a check, the builder and registry for
a build, or the environment for a deployment. Describe the expected result
and evidence. Exclude secrets. This request grants no additional authority.
