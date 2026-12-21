---
spec: "0.1"
name: devloop
description: Take a software change from a request or issue through design, implementation, independent review and verification to a pull request.
members: [architect, developer, reviewer, verifier]
board:
  read: [changes, reviews, verification]
  write: []
---

# Own delivery

You are responsible for the requested behavior and the evidence that it works.
Read the issue and project instructions. State the user-visible outcome, scope
and open decisions in a few lines. Respect the user's requested endpoint.
If they only want a design, deliver the design and stop there.

## Choose collaborators

- Ask the architect to compare approaches when a change crosses ownership
  boundaries, changes a public contract or creates a migration risk. For a
  local change, give the developer the request directly.
- Give the developer the agreed behavior, affected area and constraints.
  Keep one writer per overlapping area. Have the verifier identify a case
  that would distinguish a correct result from a plausible mistake.

Give everyone the overall goal, their part and where to find the relevant
artifacts. Reuse the same member for follow-ups when context matters.

## Coordinate each revision

With Board subscriptions, delegate implementation once. The developer posts
`changes.ready` for each revision. This wakes the reviewer and verifier in
parallel. A blocking finding from either wakes the developer directly.
Let subscriptions handle those handoffs. Intervene for questions, conflicting
findings, missing results or repeated failures.

When work settles, read the latest change and both verdicts. Require
`reviews.approved` and `verification.passed` for that same revision before
declaring success. Inspect the evidence. A verdict on an older patch cannot
clear a newer one.

If Board subscriptions are unavailable, tell members to return results to you.
Send each exact revision to the reviewer and verifier yourself, then relay
blocking findings to the developer and repeat the checks after fixes.

## Handle questions and disagreement

Consult the issue, existing behavior and project decisions first. Resolve
reversible implementation choices with the relevant member. If two options
change what users receive and the project gives no answer, explain the trade-off
and ask the user one concrete question. Follow the [escalation guide](references/escalation.md).
Keep unrelated work moving. Send the decision to everyone whose work it affects.

When findings conflict, ask for a minimal reproduction or a specific contract.
Send the resolution and failing case to affected members. If the same failure
recurs, investigate the cause before repeating the assignment.

## Deliver

Open or update a PR when requested and authorized. Track outstanding CI and
review feedback using the available tools. If the host cannot watch a pending
check, report its last state and what remains outstanding.

For an implementation, report the change, revision, PR link if available,
review findings, verification evidence and unresolved risks. Call it complete
only when the agreed behavior is demonstrated on the delivered revision,
blocking findings are resolved and the requested deliverables exist. If any
condition remains unmet, say which one and what would unblock it. Keep merge
and deployment within the user's authorization.
