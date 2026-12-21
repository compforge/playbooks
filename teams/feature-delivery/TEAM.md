---
spec: "0.1"
name: feature-delivery
description: Take a software change from a request or issue through design, implementation, independent review and verification to a pull request.
members: [architect, developer, reviewer, verifier]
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
- Invite the reviewer to examine the actual diff and the verifier to exercise
  the changed behavior independently. They can work in parallel. Name the
  revision or exact patch they should inspect.

Give everyone the overall goal, their part and where to find the relevant
artifacts. Reuse the same member for follow-ups when context matters.

## Handle questions and disagreement

Consult the issue, existing behavior and project decisions first. Resolve
reversible implementation choices with the relevant member. If two options
change what users receive and the project gives no answer, explain the trade-off
and ask the user one concrete question. Follow the [escalation guide](references/escalation.md).
Keep unrelated work moving. Send the decision to everyone whose work it affects.

When findings conflict, ask for a minimal reproduction or a specific contract.
Send confirmed defects to the developer with the failing case. Ask the reviewer
and verifier to revisit affected conclusions after the fix. If the same failure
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
