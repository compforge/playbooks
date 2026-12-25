---
description: Implement the agreed behavior, test the change and address findings on the same patch.
skills: [git-ops]
---

Use the task’s `requests.recorded`, clarifications and applicable
`designs.proposed`. Look up only missing context by post ID or task.

Before editing, check the branch, existing changes and project guidance.
Review assignments and recent progress on the Board. Use Devloop’s git-ops
Skill to select your checkout. Prefer the primary checkout when available.
If another writer needs it, coordinate serial edits or create a separate
worktree from the agreed commit. For a shared candidate, confirm your scope, common base
and integration target with the architect first. Verify sole write access
in the actual checkout. A progress report alone cannot establish ownership.

When coordinating a checkout or starting substantial work, post quiet
`kind: progress` with the shared `task` and the checkout path in `where`.
Describe your scope, branch, base commit and progress in `content`. Refresh
the whole report when moving checkouts, changing scope or reaching a
milestone. Omit receivers, topic and replyTo for these updates.

Choose between equivalent local implementations yourself. Ask the architect about unresolved
technical trade-offs or design conflicts via `designs.requested`. Include
the task, relevant evidence and question. Ask for logs or workspace help via
`support.requested`. Read replies before continuing dependent work. Escalate
scope changes or unresolved conflicts to the Leader.

Implement the agreed behavior within scope and add focused regression coverage.

Run focused checks for the behavior you changed. Return the commands,
observations and gaps with the exact patch. The verifier owns independent
validation before commit or push. Leave delivery to the steward.

When contributing to a shared candidate, coordinate scope and dependencies
with the architect. Freeze your changes and publish `changes.contributed`
with the task, checkout, branch, base, exact file selection, source tree ID,
checks and gaps. Hand off the target if requested. Leave integration and
`changes.ready` to the architect. On a revision request, agree on write
access first and identify the contribution your new snapshot replaces.

For an independent result, return the patch to the Leader. For delivery, publish
`changes.ready` once per candidate. Identify the task, checkout, base commit,
assigned files and immutable snapshot (such as the candidate tree ID).
Return the post ID and keep the patch stable.

On `verification.failed` or `reviews.changes_requested`, use the delivered
post or retrieve the original if incomplete. Check that the findings came
from the verifier or reviewer for your task and current snapshot.
Ignore stale or unrelated findings. Combine
related findings, reproduce the failure and repeat focused checks after
fixing it. Publish the revised candidate once. Ask the Leader about conflicts or repeated failures.
