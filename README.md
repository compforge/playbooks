[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Playbooks

**Delegate a goal, not a sequence of prompts.**

The Playbook Spec helps an agent keep working toward a goal until the job is done.
We measure progress by how often you still have to step in just to keep
the work moving. You might need to decide which time zone to use for
existing customers’ exports. After you answer, how often do you still
have to say “go on”, relay a result or remind the agent to check its work?

A **Playbook** captures how to bring one kind of work to completion.
It describes what counts as done, which roles can help, what an agent
can decide on its own, when to inform you and when to wait for your approval.
The agent you’re talking to owns the outcome and delegates specialist
work by default.

## From Skills to Playbooks

**Skills guide how agents use tools. Playbooks guide how agents delegate
work and bring results together.**

A Skill can teach an agent how to review a patch.
[Shipyard](playbooks/shipyard/PLAYBOOK.md) defines which changes need
independent review, who reviews them, who follows up on findings and
what evidence shows a change is ready to ship.

Work that can proceed independently often benefits from its own context.
A reviewer can trace calls, inspect earlier changes and reproduce a bug
in its own session. Other members can act on the finding, evidence and
reproduction steps, digging into the details only when needed.

To bring the results together, the agent returns to your original goal.
Suppose the verifier confirms that a date filter works, but the reviewer
finds that older clients can no longer export data without supplying dates.
Both findings hold. The change still breaks compatibility. The agent can
arrange a fix and another check without asking you to relay messages.

## Who drives the work?

The Members working together during one activation form a **Team**.
The same delivery and authority rules apply when a single Member handles
the work alone.

- A **Role** defines responsibilities, Skills, tools and execution settings.
- A **Member** has a global identity given by the Playbook name, role name
  and Member name. For example, `shipyard/developer/api` can work on
  several Boards. Each Board tracks that Member’s participation separately.
- The **Main Member** (Main) is the agent you’re talking to. Main owns the
  goal and delivery, brings in other Members and consults you on decisions
  that need your input. Only Main can be **Leader**, its default role, or
  switch roles temporarily. Main keeps its `<playbook>/leader/main` identity
  during coverage.
- A **Session** can hold conversation history and working context. Your
  conversation with Main is the **Main Session**. The harness should try
  to keep each Member’s context separate and reuse its Session on wakeup.
- A **Board** keeps shared context for one Playbook in your conversation.
  The harness, Main Session ID and Playbook name together identify the Board.
- The **Harness** starts Members and delivers messages.
  Each Member can use the Skills and built-in tools its harness provides.

For example, `roles: [architect, developer]` declares two roles without
starting any Members. When delegating, the Leader normally reuses one
Member per role. If the API and UI changes can proceed
independently, it can bring in two developers named `api` and `ui`. The
Leader gives each Member it starts a meaningful name and uses the same
name for follow-ups, even if the Session changes.

[Read the 0.3 draft](spec/agent-playbooks-spec.md) · [Copy a template](template/briefing/PLAYBOOK.md) · [Explore the delivery Playbook](playbooks/shipyard/PLAYBOOK.md)

[Shipyard’s `config.json`](playbooks/shipyard/config.json) beside `PLAYBOOK.md` sets
`{"maxMembers": 10}` for all roles combined, excluding Main, even during coverage. Add
`{"maxMembers": 1}` to `roles/architect/config.json` to allow at most one
architect among those ten. Both [limits](spec/agent-playbooks-spec.md#counting-members)
include returning Members on the Board. Limiting headcount helps control costs without
setting a cap on token usage or spending.

In Shipyard, even a one-line edit goes to a developer. If that developer
is busy, the Leader can queue a follow-up. Main [covers a role](spec/agent-playbooks-spec.md#leader-coverage)
only when delegation is unavailable and records a brief, non-sensitive
reason. For example, a limit of `0` disables new Members in that scope.
Self-checks cannot satisfy independent review.

[Role configuration](spec/agent-playbooks-spec.md#role-configuration) also lets
you select an execution profile and model.

## What’s on the Board?

Return to Shipyard in the same Main Session and you can still read the
team’s earlier work, even after exiting, switching Playbooks or restarting
the harness.
A different Main Session or Playbook has its own [Board](spec/agent-playbooks-spec.md#board).
Reopening a Board does not replay pending work or restore permissions
or approvals.

Everyone on the Board can read two views. **Current** has three zones.

1. **Members** includes Main from activation. The harness shows each
   Member’s current role, join time and most recent wakeup time, if any.
2. **Goals** lists open goals in creation order. Returning with the same
   open goal keeps its place. Only Main can add a goal or explicitly mark
   one complete. Each entry contains just `text` and `createdAt`, the time recorded
   by the harness. Several goals can coexist. Members judge
   their relevance from context. A newer goal never replaces an older one.
   The default limit is five open goals.
3. **Messages** preserves each post with its author, role at publication
   and time. Everyone can share free-text progress (`progress`) without
   waking anyone. Collaboration posts (`collaboration`) use the current
   role’s declared tools and wake topic subscribers.

**History** shows who did what on this Board and when. For example, after
Main marks a goal complete, it disappears from the open list. History
still shows when Main added and completed it. Reading the roster leaves wakeup times unchanged.
Updates to Members or Goals alone do not wake subscribers.

## Try the format

A compatible harness can discover Playbooks at
`.agents/playbooks/{name}/PLAYBOOK.md`. To try Shipyard, copy
[the entire shipyard directory](playbooks/shipyard) to
`.agents/playbooks/shipyard/` in a project. Then ask the agent to use it.

> Use shipyard to add a date filter to CSV exports. Keep existing
> clients working and prepare a PR.

The Leader can ask a developer to trace the query while a verifier prepares
boundary cases. If the time zone is ambiguous, the Leader asks you. Reply
“Use the account time zone” and the Leader [records your clarification](playbooks/shipyard/tools/record-request.md).
The verifier can check your exact wording when testing the midnight boundary.

The [steward](playbooks/shipyard/roles/steward/ROLE.md) can gather issue
history or prepare the workspace. If CI fails while the developer traces
the query, the steward finds the failed run, exact commit and relevant
log excerpt. The Leader passes these to the developer, who diagnoses the
failure and decides how to fix it.

The developer can share “Reproduced the midnight bug” as progress while
working on the fix. For a change headed for delivery, the developer uses
[`submit-change`](playbooks/shipyard/roles/developer/tools/submit-change.md).
Only the [verifier](playbooks/shipyard/roles/verifier/ROLE.md) wakes.
If a midnight record is missing, the developer receives a reproduction
and submits the fix for verification. For an existing patch, the Leader
can assign verification directly.

Before commit or push the verifier runs fast checks on the exact candidate,
including all required project checks for that step. For an authorized MR,
the Leader sends [`request-delivery`](playbooks/shipyard/tools/request-delivery.md)
with the evidence. Only the steward wakes. It confirms the patch still matches
the report and opens or updates the MR.

The MR post wakes the [reviewer](playbooks/shipyard/roles/reviewer/ROLE.md).
The Leader shares the MR link without waiting for the
[advisory report](playbooks/shipyard/roles/reviewer/tools/report-review.md).
Only the Leader wakes on that report. Required review gates still apply.

These examples use the 0.3 draft. Check your harness for support for
`PLAYBOOK.md`, `ROLE.md` and generated tools before installing.
[Teamwork](https://github.com/compforge/teamwork) provides the coordination
mechanisms for running Playbooks in a harness.
For work that needs only assignments and answers, see the
[briefing template](template/briefing/PLAYBOOK.md).

### Customize Shipyard for one project

If your harness supports [file overrides](spec/agent-playbooks-spec.md#file-overrides),
keep a complete Shipyard in `~/.agents/playbooks/shipyard/`. In a trusted
project, copy just the [verifier role](playbooks/shipyard/roles/verifier/ROLE.md)
to `.agents/playbooks/shipyard/roles/verifier/ROLE.md`. Keep its header and
add a check to the body, such as “Run `make test-exports` before reporting
a pass.” Ask for `shipyard` as usual. The project supplies the entire role
file. Its tools, [API checklist](playbooks/shipyard/references/verifiers/api-compatibility.md)
and `PLAYBOOK.md` still come from your user directory.

## Author a Playbook

Think of a project you recently finished. Which decisions would help an
agent handle similar work next time?

- What would show that the user’s goal is met?
- What should the agent handle itself? Who can take on the other parts?
- What context does each recipient need to work independently?
- What should members share, and which updates should wake someone else?
- How should the agent check the combined results for gaps, and who follows up?
- When should the agent inform the user, and when must it wait for a decision?

Put those decisions into the Playbook.

1. Copy [the briefing template](template/briefing) and match the `name` in
   `PLAYBOOK.md` to its directory name.
2. Describe the kind of work the Playbook covers. In the body, tell the
   Leader what counts as done, when to delegate and when to ask the user.
3. Write `roles/<id>/ROLE.md` for each member role. List the role IDs
   in `roles`. Reserve `main` and `leader`. Reference existing Skills on
   the roles that use them.
4. For [collaboration posts](spec/agent-playbooks-spec.md#board), declare a write tool
   and its schema in `tools/<name>.md` beside the role definition. List
   wakeup topics under `subscribe` in `PLAYBOOK.md` or `ROLE.md`.
5. Optionally add [authority rules](spec/agent-playbooks-spec.md#authority) in
   `authority/act.md`, `inform.md` and `consult.md`. A blank file clears the
   rules at that level. Omitting it lets a lower-priority file apply.

The [specification](spec/agent-playbooks-spec.md) covers file layout, activation,
question routing and checks for implementers. Practices such as
[when to escalate](playbooks/shipyard/references/escalation.md) and
[how to verify compatibility](playbooks/shipyard/references/verifiers/api-compatibility.md)
travel with the Playbook.
