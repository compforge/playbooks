[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Teams

**Delegate a goal, not a sequence of prompts.**

Team Spec helps an agent keep working toward a goal until the job is done.
We measure progress by how often you still have to step in just to keep
the work moving. You should expect to supply missing information and make
important decisions. How often do you also have to say “go on”, relay a
result or remind the agent to check its work?

Our current approach is to divide the work among agents when it helps.
One agent stays responsible for the outcome, even when it handles the
whole task itself.

> Agent Skills help you capture and reuse professional expertise.
> Agent Teams help you capture and reuse the ways your team works together.

**The Team Spec gives you a structured way to capture organizational knowledge.**
In software delivery, a Skill can teach an agent how to review a patch.
[Shipyard](teams/shipyard/TEAM.md) defines which changes need independent
review, who acts on findings, when to involve a human decision-maker and
what evidence shows a change is ready to ship. You can refine these
practices after each delivery and reuse them across projects.

Agent Teams provides a declarative, event-driven model for collaboration
among agents.

- **Team** defines roles, rules for collaboration and decision authority
  in a single directory.
- **Leader** is the agent you’re already talking to. It takes responsibility
  for the goal and delivery, brings in Members as needed, makes decisions
  within its authority and consults you when a decision is yours to make.
- A **Role** defines responsibilities, Skills, tools and execution settings.
- A **Member** takes on a Role for one Team activation. Each Member has a
  stable identity, even when a standalone agent or subagent changes Sessions.
- A **Session** can hold conversation history and working context. The
  harness should try to keep each Member's context separate and reuse its
  Session on wakeup when available.
- A **Board** lets the Leader and Members share context. Teams that use
  a Board get a fresh one on each activation.
- **Harness** starts Members and delivers messages.
  Each Member can use the Skills and built-in tools its harness provides.

For example, `roles: [architect, developer]` declares two roles. The Leader
normally reuses one Member per role. If the API and UI changes can proceed
independently, it can bring in two developers named `api` and `ui`. The
Leader gives each Member it starts a meaningful name and uses the same
name for follow-ups, even if the Session changes.

[Read the 0.3 draft](spec/agent-teams-spec.md) · [Copy a template](template/briefing/TEAM.md) · [Explore the delivery Team](teams/shipyard/TEAM.md)

[Shipyard’s `config.json`](teams/shipyard/config.json) beside `TEAM.md` sets
`{"maxMembers": 10}` for all roles combined, excluding the Leader. Add
`{"maxMembers": 1}` to `roles/architect/config.json` to allow at most one
architect among those ten. Both [limits](spec/agent-teams-spec.md#counting-members)
apply per activation. Limiting headcount helps control costs without
setting a cap on token usage or spending.

The Leader decides [when to cover a role](spec/agent-teams-spec.md#leader-coverage)
as work arises. Covering a small edit leaves later changes open to delegation.
A limit of `0` disables new Members in that scope.
Self-checks cannot satisfy independent review.

[Role configuration](spec/agent-teams-spec.md#role-configuration) also lets
you select an execution profile and model.

## What’s on the Board?

Everyone in the activation can read the [Board](spec/agent-teams-spec.md#board).
The draft defines three zones.
Think of a group chat with a member list, group announcements and messages.

1. **Members** is the roster maintained by the harness. It shows each Member’s
   role, join time and most recent wakeup time, if any.
2. **Goals** lists open goals in creation order. The activation goal is
   the first entry. Only the Leader can add a goal or remove a finished
   one. Each entry contains just `text` and `createdAt`, the time recorded
   by the harness. Several goals can coexist. The Leader and Members judge
   their relevance from context. A newer goal never replaces an older one.
   The default limit is five open goals.
3. **Messages** preserves original posts and identifies the author as the
   Leader or a specific Member and their role. Each role publishes through
   its declared tools. New posts wake subscribers to the topic.

Reading the roster leaves wakeup times unchanged. Updates to Members or
Goals alone do not wake subscribers.

Future zones could include **Docs** for shared documents and **Pins** for
links to original posts. Check which zones your harness supports.

## Try the format

With a compatible harness configured to discover `.agents/teams/`, copy
[the entire shipyard directory](teams/shipyard) to
`.agents/teams/shipyard/` in a project. Then ask the team to take on a change.

> Use shipyard to add a date filter to CSV exports. Keep existing
> clients working and prepare a PR.

The Leader can ask a developer to trace the query while a verifier prepares
boundary cases. If the time zone is ambiguous, the Leader asks you. Reply
“Use the account time zone” and the Leader [records your clarification](teams/shipyard/tools/record-request.md).
The verifier can check your exact wording when testing the midnight boundary.

The [steward](teams/shipyard/roles/steward/ROLE.md) can gather issue
history or prepare the workspace. If CI fails while the developer traces
the query, the steward finds the failed run, exact commit and relevant
log excerpt. The Leader passes these to the developer, who diagnoses the
failure and decides how to fix it.

For a change headed for delivery, the developer uses
[`submit-change`](teams/shipyard/roles/developer/tools/submit-change.md).
Only the [verifier](teams/shipyard/roles/verifier/ROLE.md) wakes.
If a midnight record is missing, the developer receives a reproduction
and submits the fix for verification. For an existing patch, the Leader
can assign verification directly.

Before commit or push the verifier runs fast checks on the exact candidate,
including all required project checks for that step. For an authorized MR,
the Leader sends [`request-delivery`](teams/shipyard/tools/request-delivery.md)
with the evidence. Only the steward wakes. It confirms the patch still matches
the report and opens or updates the MR.

The MR post wakes the [reviewer](teams/shipyard/roles/reviewer/ROLE.md).
The Leader shares the MR link without waiting for the
[advisory report](teams/shipyard/roles/reviewer/tools/report-review.md).
Only the Leader wakes on that report. Required review gates still apply.

These examples use the 0.3 draft. Check your harness for support for
`ROLE.md` and generated tools before installing. See
[Teamwork](https://github.com/compforge/team-plugins) for harness integrations.
For a Team that needs only assignments and answers, see the
[briefing template](template/briefing/TEAM.md).

## Author a Team

1. Copy [the briefing template](template/briefing) and give the directory and
   its `TEAM.md` the same name.
2. Describe when to choose the Team. Write the Leader's instructions in the
   body, including when to delegate, ask the user and deliver.
3. Write `roles/<id>/ROLE.md` for each member role. List the role IDs
   in `roles`. Reference existing Skills on the roles that use them.
4. For [Board messages](spec/agent-teams-spec.md#board), declare a write tool
   and its schema in `tools/<name>.md` beside the role definition. List
   wakeup topics under `subscribe` in `TEAM.md` or `ROLE.md`.
5. Optionally add [authority rules](spec/agent-teams-spec.md#authority) in
   `authority/act.md`, `inform.md` and `consult.md`. Leave a file blank or
   omit it to supply no rules for that level.

The [specification](spec/agent-teams-spec.md) covers file layout, activation,
question routing and checks for implementers. Team-specific practices such as
[when to escalate](teams/shipyard/references/escalation.md) and
[how to verify compatibility](teams/shipyard/references/verifiers/api-compatibility.md)
travel with the Team.
