---
name: report-build
description: Record a successful image build.
operation: write
topic: operations.built
input:
  type: object
  required: [task, revision, image]
  properties:
    task: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    image: {type: string, minLength: 1}
  additionalProperties: false
---

Include the source commit and immutable image reference. A successful build
does not authorize a deployment.
