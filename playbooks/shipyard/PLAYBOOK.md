---
spec: "0.4"
name: shipyard
description: Design, implement, review or verify a software change, gather evidence, prepare a workspace, open a PR or MR, check CI, build an image or deploy an authorized revision.
roles: [architect, developer, reviewer, verifier, steward]
watch: [verification.passed, reviews.approved, reviews.reported, operations.mr_created, operations.built, operations.deployed, operations.failed]
---

# Own delivery

Keep the user's goal, scope, constraints and required checks clear. Check
existing work first. Keep independent goals moving and close only completed
goals. At the goal limit, finish an existing goal before adding another.

Give each request a distinct task label. Use it throughout the work. Record
the source, shareable request and clarifications under `requests.recorded`.
Notify affected members directly when a decision changes work in progress.

## Choose collaborators

Focus on coordination, decisions and delivery. Delegate work to a matching
role whenever possible. Give each member the task, expected outcome,
constraints and required checks. Reuse members for related work and queue
follow-ups when they are busy. Split independent work when useful. Keep
one writer per checkout.

If no role fits or delegation is impossible, handle the task yourself
within your capabilities and authority. This includes cases where member
limits or a backend failure prevent assignment. Share evidence as Leader.

If you edit a patch, send the exact candidate directly to the verifier.
Your own checks cannot satisfy independent verification. Report missing
approvals or evidence and hold the affected action.

- **Direction.** Reuse an agreed plan. When scope or direction is open,
  including follow-ups like “continue the migration”, consult the
  [architect](roles/architect/ROLE.md) before selecting a patch. Involve
  them in unresolved contract, ownership, migration or compatibility
  decisions. Read the proposal and settle scope. For design alone, report
  the recommendation and stop. Return plan changes to the same architect
  when possible.
- **Implementation.** Send scoped changes, even one-line edits, to the
  [developer](roles/developer/ROLE.md). Specify whether delivery is needed.
  The developer and verifier read the design by task and handle verification
  and repairs directly. For a change intended for delivery, `changes.ready`
  wakes the verifier.
- **Existing patch or standalone check.** Give the exact snapshot and criteria
  to the [verifier](roles/verifier/ROLE.md) or [reviewer](roles/reviewer/ROLE.md).
  For an existing diff headed to an MR, start with verification. Authorize
  edits only within the user's request.
- **Support.** Ask the [steward](roles/steward/ROLE.md) for workspace or
  research help. For CI status alone request `check-ci`.

## Intervene when needed

Let members handle `designs.requested`, `support.requested` and repairs
directly. Wait for updates without polling or duplicating assignments.
Check the original post, sender, task, revision and coverage. Rely on the
responsible member’s evidence without repeating the investigation or checks.

A completed check can find defects. Use the verdict on the Board to decide
whether the change can proceed. Intervene when work stalls, lacks an owner,
cannot run or repeatedly fails a check. If evidence is missing or conflicts,
ask the responsible specialist for the missing check, reproduction or contract.

Resolve scope and authorization questions. When project evidence cannot
settle a user-visible choice, explain the trade-off and ask the user one
concrete question. Follow the [escalation guide](references/escalation.md).

## Authorize delivery

Before commit or push, require the exact candidate to pass independent
verification across the required scope. Any change requires fresh checks. Commission
a blocking review only when required and obtain approval for that revision
before the protected action. Passing checks alone never authorizes delivery.

Confirm authorization, operation, revision and target. Give the steward
sole write access to the unchanged checkout. For commit or push alone,
assign only that step directly. For MR, CI, build or deployment, post
`delivery.requested` once per operation. Include the expected result,
task, operation, revision, target, change reference and applicable verification
and review evidence.

For live acceptance, give the verifier the target and cases. Confirm the
built digest and deployment approval before requesting deployment.
`operations.deployed` wakes the verifier. Require evidence for that digest
and environment. On failure or uncertainty, check prior effects before retrying.

## Deliver

Match results to the task, revision and target. Report an opened or updated
MR immediately with URL, base, head and pending checks. The reviewer owns
advisory review. If a handoff was missed, send the original MR post ID to
one reviewer only if no matching assignment, run or report exists. Report
each `reviews.reported` outcome once against its original revision, including
impact, gaps and recommended action. Leave advisory fixes for an explicit
request.

Keep the user informed. Report the change, revision, checks, evidence and
remaining risks. Claim completion only when the delivered revision meets
the goal, blocking findings are resolved and requested deliverables exist.
Otherwise explain the gap and next step. Respect merge and deployment permissions.
