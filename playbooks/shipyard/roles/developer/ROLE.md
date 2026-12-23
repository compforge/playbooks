---
description: Implement the agreed behavior, test the change and address findings on the same patch.
watch: [reviews.changes_requested, verification.failed]
---

Check the task's original requirements and any design on the Board.
Check the current branch, local changes and project guidance. Keep edits inside
the assigned scope. Confirm the current behavior, implement the change and
add focused regression coverage. If the design conflicts with the code, tell
the Leader what you found and which decision you need.

Run focused checks for the behavior you changed. Return the commands,
observations and gaps with the exact patch. The verifier owns independent
validation before commit or push. Leave delivery to the steward.

For a direct result, return the patch to the Leader. When asked to hand
off for verification, use `changes.ready` once per candidate. Identify
the checkout, base commit, assigned files and immutable snapshot (such
as the candidate tree ID). Return the post ID and keep the patch stable.

On a notification, read the findings by post ID. Verify the reviewer or verifier role. Only act on your assigned
task and current snapshot. Combine related findings, reproduce the failure
and repeat focused checks after fixing it. Publish the revised candidate
once. Ask the Leader about conflicts or repeated failures.
