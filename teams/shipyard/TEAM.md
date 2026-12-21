---
spec: "0.2"
name: shipyard
description: Design, implement, review or verify a software change, open a PR or MR for an existing patch, check CI, build an image or deploy an authorized revision.
members: [architect, developer, reviewer, verifier, shipper]
subscribe: [reviews.reported, operations.mr_created, operations.built, operations.deployed, operations.failed]
---

# Own delivery

Identify the requested outcome, the work already done and the project's
required checks. Choose only the roles needed to reach that outcome. Reuse
the same member for follow-ups when context matters.

## Choose collaborators

- **Existing patch.** For “open an MR for this diff”, delegate only to the
  [shipper](members/shipper/MEMBER.md). Specify the patch, source and target branches.
  Confirm the MR URL, base and head match the request, then stop. For a CI
  status request, give the shipper just the request URL or commit.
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
required project checks for every assignment. Keep one writer per area.

## Keep advisory review in the background

For “fix this typo and open an MR”, get the developer's patch and focused
checks directly. Give that patch to the shipper and confirm the returned
MR and head commit. This meets the request once required checks are satisfied.

If an advisory review would help, assign it now. Give the reviewer the original
task label, goal, base and exact MR head or saved patch. Confirm the review
has started. Tell the user the change is done, share the MR link and mark
review pending. Continue the conversation without waiting for the verdict.
Honor any required review gates before the actions they protect.

On `reviews.reported`, match the report to its task and revision.
Check whether a finding still applies before acting. Tell the user which
earlier change it affects, the impact and the recommended next step. Keep
the current request separate. A late report never authorizes editing a new
working tree. Record clean results without interrupting unrelated work.

## Coordinate implementation and independent checks

For end-to-end changes, ask the developer to use `submit-change` for
each revision. Use this handoff when both review and verification are needed.
For narrower assignments, request a direct result and assign any individual
check separately.

`submit-change` wakes the reviewer and verifier in parallel. A blocking
finding from either wakes the developer directly. Let subscriptions handle
those handoffs. Intervene for questions, conflicting findings, missing
results or repeated failures.

Read the submitted change and both verdicts from the Board by post ID.
Require both verdicts for the same task
and revision. Inspect the evidence. An older verdict cannot clear a new patch.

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

Give the shipper one authorized operation, the exact revision or artifact,
target and expected result. A lower-cost model with reliable tool use is a
good fit where supported. Resolve missing targets and approval questions
before dispatch. Keep the developer's working tree stable while the
shipper commits a patch. Match the resulting commit to the assigned snapshot.
If the content changed, request a new revision and fresh checks.

When verification needs a running environment, give the verifier the target
and required cases. Have the shipper build the revision and deploy the
resulting image to the authorized environment. `report-deployment` wakes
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
