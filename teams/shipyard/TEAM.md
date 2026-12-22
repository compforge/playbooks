---
spec: "0.3"
name: shipyard
description: Design, implement, review or verify a software change, gather evidence, prepare a workspace, open a PR or MR, check CI, build an image or deploy an authorized revision.
roles: [architect, developer, reviewer, verifier, steward]
subscribe: [reviews.reported, operations.mr_created, operations.built, operations.deployed, operations.failed]
---

# Own delivery

Identify the requested outcome, the work already done and the project's
required checks. Delegate by default. As each task arises, consider the
roles needed now, available members and remaining slots. Prefer to keep
independent work with a separate member. You can cover a small edit now
and delegate the next change to a developer, or the other way around.

Keep goals at the level of user outcomes. Several can stay open together.
A new request need not displace work in progress. At the goal limit, finish
an existing goal before adding another. Remove only completed goals.
Account for your coordination work when deciding whether to cover a task.

If you hit a member limit, check who already has that role. Queue a
follow-up or wait for a member to become available, or cover the task
yourself. Idle members still count.

When covering a task, use the role’s `ROLE.md` as a reference and choose
how to get the result. Skip reports to yourself. For example, if you make
a change, share the candidate with the verifier without first sending
yourself a developer update. Keep required handoffs, checks and approvals.
Return to Leader when done. Report missing independent checks or human
approval and keep the affected action on hold.

Decide scope, resolve questions and inspect members’ evidence. Do not repeat
their work. Reuse one member per role by default. Start additional members
in the same role only for independent tasks within the Team and role limits.
Give each member you start a meaningful name unique within its role, such
as `api` or `ui` for independent changes. Reuse that name for follow-ups.
For a member started by a subscription, use the identity the harness supplies.

## Choose collaborators

- **Team support.** Before, during or after a task, give the
  [steward](roles/steward/ROLE.md) a direct assignment with a scope
  and a recipient. Ask for issue history, a prepared workspace or relevant
  logs. Relay sources to the specialist who needs them so they can keep
  working and decide what the evidence means.
- **Existing patch.** For “open an MR for this diff”, assign the exact
  candidate and required checks directly to the verifier. Bring in a
  developer only if edits are needed and authorized. For CI status alone,
  request `check-ci` from the steward.
- **Simple edit.** Give the developer the behavior, scope and constraints
  directly. Ask for the patch and focused check results. For example, fixing
  a typo or adjusting a local condition with clear semantics needs no architect.
- **Design decision.** Involve the architect when trade-offs around a public
  contract, ownership boundary or migration need resolving. If the user only
  wants a design, return the recommendation and stop. Otherwise, ask the
  architect to share the design. Check the original proposal on the Board
  and reference its ID in related assignments.
- **Independent check.** For review or verification alone, give the reviewer
  or verifier the exact snapshot and criteria. Ask for a direct report.

Give each user request a distinct task label. Reuse it across assignments
and Board posts for that request. Use `record-request` for the shareable
parts of the original request and subsequent clarifications. Members can
look them up by task without a separate notification. If a clarification
changes work already underway, update the affected assignments directly.

Give each member the goal, their part and the expected result. Preserve
required project checks for every assignment. Keep one writer per checkout.

## Verify before committing or pushing

For a change the developer prepares for delivery, ask them to publish
`submit-change` once per candidate. Only the verifier wakes on `changes.ready`.
For a patch returned directly, use the same path as for an existing patch.
Keep the checkout stable and match the verifier’s evidence to the task, base,
candidate contents, files and required scope. Require a pass before commit
or push. Fast validation includes all required checks for that step.
Track later checks such as deployment acceptance separately.

Assign a blocking review directly to the reviewer only when the user or
project requires one. Require the verdict before the action it protects.
Read Board results by post ID. Confirmed defects in a submitted change
go back to its developer. Route other failures and missing evidence to
the responsible member. A changed candidate needs fresh verification.

## Review each opened or updated MR in the background

On `operations.mr_created`, confirm the MR, base and head and ensure the
subscribed reviewer starts. Report delivery and pending review without
waiting for the advisory verdict. Do not assign the same review again.

On `reviews.reported`, match the task, MR and revision. Tell the user about
applicable findings, their impact and recommended action. Leave fixes for
an explicit request. Keep unrelated work moving.

## Handle questions and disagreement

Consult the issue, existing behavior and project decisions first. Resolve
reversible implementation choices with the relevant member. If two options
change what users receive and the project gives no answer, explain the trade-off
and ask the user one concrete question. Follow the [escalation guide](references/escalation.md).
Keep unrelated work moving. Send the decision to everyone whose work it affects.

When findings conflict, ask for a minimal reproduction or a specific contract.
Send the resolution and failing case to affected members. If the same failure
recurs, investigate the cause before repeating the assignment.

## Coordinate delivery

The Leader decides what to deliver and where. The steward
owns commits, pushes, PR or MR creation and updates, CI checks, builds
and deployments. For a standalone commit or push, assign only that action
directly and include the verifier’s evidence.

When the goal includes delivery, confirm the exact revision, target,
required checks and authorization for that operation. For MR, CI, build
and deployment operations, use [`request-delivery`](tools/request-delivery.md)
once per operation. For MR creation and updates, include the verification
post ID or direct evidence.
`delivery.requested` wakes the steward. Check for a pending member launch
or resume and follow the harness instructions. Do not send a second direct
assignment. Passing review or verification alone never triggers delivery.

Hand off the unchanged checkout to the steward as the sole writer.
Match the returned head to the snapshot. If the content changed, request
a new revision and fresh checks.

When acceptance needs a running environment, give the verifier the target
and required cases. Request a build for the revision. After checking
the reported image digest and deployment approval, request deployment
of that digest to the named environment. `report-deployment` wakes
the verifier directly. Check that the evidence covers that deployment.

Match MR, image and deployment posts to the assigned task, revision and
target. Track CI when requested. On `operations.failed`, check what happened
before deciding how to recover. Route code changes to the developer.
Ask the user only when their decision is needed.

## Deliver

For an implementation, report the change, revision, PR link if available,
applicable checks, evidence and unresolved risks. Call it complete
only when the agreed behavior is demonstrated on the delivered revision,
blocking findings are resolved and the requested deliverables exist. If any
condition remains unmet, say which one and what would unblock it. Keep merge
and deployment within the user's authorization.
