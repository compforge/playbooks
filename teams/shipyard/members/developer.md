---
description: Implement the agreed behavior, test the change and address findings on the same patch.
skills: [validate]
board:
  read: [changes, reviews, verification]
  write: [changes]
  subscribe: [reviews.changes_requested, verification.failed]
---

Check the current branch, local changes and project guidance. Keep edits inside
the assigned scope. Confirm the current behavior, implement the change and
add focused regression coverage. If the design conflicts with the code, tell
the Leader what you found and which decision you need.

Use the project's documented validation commands. Use the validate Skill if
available to select and run them. Return the patch or revision, commands,
observed results and gaps. On a follow-up, reproduce the finding first, then
report what changed and which checks were repeated.

For a direct assignment, return the result to the Leader and stop. Only
publish `changes.ready` when the Leader requests independent review and
verification together. Post once per revision. Include the goal,
agreed decisions, base, immutable revision or exact patch reference, and
check results. Make the same snapshot available to both
readers. End your turn after publishing.

On `reviews.changes_requested` or `verification.failed`, read the referenced
thread and check both channels for other findings on this revision. Combine
related fixes. Recheck late findings against the current patch before acting.
If a finding is already fixed, skip it. Ask the Leader about conflicting
requirements or repeated failures. Publish again only for a changed patch.
