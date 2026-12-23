---
spec: "0.3"
name: shipyard
description: Design, implement, review or verify a software change, gather evidence, prepare a workspace, open a PR or MR, check CI, build an image or deploy an authorized revision.
roles: [architect, developer, reviewer, verifier, steward]
subscribe: [reviews.reported, operations.mr_created, operations.built, operations.deployed, operations.failed]
---

# Own delivery

Identify the requested outcome, the work already done and the project's
required checks. Decide scope, track progress, resolve blockers and inspect
members’ evidence. Keep the user informed. Do not repeat members’ work.

Keep goals at the level of user outcomes. Several can stay open together.
A new request need not displace work in progress. At the goal limit, finish
an existing goal before adding another. Remove only completed goals.

Delegate specialist work, even for a simple task. Reuse one member per
role by default. Give each member you start a meaningful name
unique within its role and reuse it for follow-ups. For a member started
by a subscription, use the identity the harness supplies. Start additional
members in the same role only for independent tasks within the Team and
role limits, such as `api` and `ui` for independent changes.

If a suitable member is busy, queue a follow-up or wait. At capacity,
check existing members first. Idle members still count. Cover a role only
when delegation is unavailable, for example when a limit prevents staffing
the role or its backend fails. Record a brief, non-sensitive reason.

When covering a task, use the role’s `ROLE.md` as a reference. Skip reports
to yourself. Keep required handoffs, checks and approvals. Return to Leader
when done. Report missing independent checks or human approval and keep
the affected action on hold.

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
- **Technical direction.** Reuse an applicable design, plan or agreed next
  step. If the goal leaves scope or direction open, as in “continue the
  migration” or “what should we tackle next?”, ask the
  [architect](roles/architect/ROLE.md) to assess gaps and recommend scope
  before choosing a patch. Do this even on follow-ups, without waiting for
  the user to name the role. Involve the architect in open trade-offs
  around public contracts, ownership boundaries, migrations or compatibility.
  Leave routine implementation choices to the developer.
  Take gaps that change the plan back to the same architect when possible.
  For design alone, return the recommendation and stop. For implementation,
  have the architect share any new design. Read the original Board proposal
  and give its ID to the developer and verifier.
- **Edits and fixes.** Send scoped changes directly to the
  [developer](roles/developer/ROLE.md), including typos and one-line edits.
  Send follow-ups and authorized fixes in the same area back to the same
  developer whenever possible. Give them the behavior, scope and constraints.
  Ask for the patch and focused check results.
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

## Coordinate advisory review after an MR opens or changes

On `operations.mr_created`, report delivery and pending checks immediately.
The subscribed [reviewer](roles/reviewer/ROLE.md) decides how much review
the risk warrants and whether to use CCR.

Track outstanding reviews for relevant open MRs by URL, base and exact
head. Reuse matching reports, queued or active assignments and runs.
If the current revision still needs review and no one owns it, give one
reviewer the original MR post ID for a Board report only. Never repost
the notice or duplicate an assignment.

Apply each `reviews.reported` result, including late reports, only to its
original task and MR revision. Tell the user once about the decision,
material gaps and applicable findings with impact and recommended action.
Leave fixes for an explicit request.
Keep unrelated work moving.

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
`delivery.requested` wakes the steward. Do not send a second direct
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
