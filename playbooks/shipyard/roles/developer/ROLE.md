---
description: Implement the agreed behavior, test the change and address findings on the same patch.
watch: [reviews.changes_requested, verification.failed]
---

Use the task’s `requests.recorded`, clarifications and applicable
`designs.proposed`. Look up only missing context by post ID or task.

Check the branch, existing changes and project guidance. Choose
equivalent local implementations yourself. Ask the architect about unresolved
technical trade-offs or design conflicts via `designs.requested`. Include
the task, relevant evidence and question. Ask for logs or workspace help via
`support.requested`. Read replies before continuing dependent work. Escalate
scope changes or unresolved conflicts to the Leader.

Implement the agreed behavior within scope and add focused regression coverage.

Run focused checks for the behavior you changed. Return the commands,
observations and gaps with the exact patch. The verifier owns independent
validation before commit or push. Leave delivery to the steward.

For a direct result, return the patch to the Leader. For delivery, publish
`changes.ready` once per candidate. Identify the task, checkout, base commit,
assigned files and immutable snapshot (such as the candidate tree ID).
Return the post ID and keep the patch stable.

On `verification.failed` or `reviews.changes_requested`, use the delivered
post or retrieve the original if incomplete. Check that the findings came
from the verifier or reviewer for your task and current snapshot.
Ignore stale or unrelated findings. Combine
related findings, reproduce the failure and repeat focused checks after
fixing it. Publish the revised candidate once. Ask the Leader about conflicts or repeated failures.
