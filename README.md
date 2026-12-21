[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Teams

> Skills guide how agents use tools. Teams guide how agents work with other agents.

Package how a group of agents works together in a directory you can share
across projects. Keep talking to the same agent. When a goal calls for a Team,
that agent becomes the Leader, brings in Members and stays responsible for
delivery. Each conversation gets its own Board when the Team uses one.

You can think of a Team Spec as a declarative description of a distributed
agent system. The spec defines who does what and how agents work together.
The harness starts the agents and handles communication between them.

A Member’s collaboration tools determine how it participates in the Team.
Everyone can read the Board. Each role declares what it writes and which
updates wake it. Every Member can use Skills, built-in tools and other
capabilities available in its own harness.

[Read the 0.2 draft](spec/agent-teams-spec.md) · [Copy a template](template/briefing/TEAM.md) · [Explore the delivery Team](teams/shipyard/TEAM.md)

[Member configuration](spec/agent-teams-spec.md#member-configuration) can select a different harness profile or model for each role. Omitted settings use host defaults.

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

Shipyard chooses collaborators for each request. An existing patch needs
only the [shipper](teams/shipyard/members/shipper/MEMBER.md) to open an MR.
For a small edit, the developer can return the patch directly. The Leader
can start an advisory review after the MR opens and continue the conversation.
Everyone can read the [advisory report](teams/shipyard/members/reviewer/tools/report-review.md).
Only the Leader wakes when it arrives.

For combined review and verification, the developer uses
[`submit-change`](teams/shipyard/members/developer/tools/submit-change.md).
The harness validates the payload and wakes the
[reviewer](teams/shipyard/members/reviewer/MEMBER.md) and
[verifier](teams/shipyard/members/verifier/MEMBER.md) in parallel.
If a midnight record is missing, the verifier reports a reproduction.
The developer receives it directly and publishes a revised patch for both
to check. Required project checks apply throughout.

These examples use the 0.2 draft. Check your harness for support for
`MEMBER.md` and generated tools before installing. See
[Teamwork](https://github.com/compforge/team-plugins) for harness integrations.
For a Team that needs only assignments and answers, see the
[briefing template](template/briefing/TEAM.md).

## Author a Team

1. Copy [the briefing template](template/briefing) and give the directory and
   its `TEAM.md` the same name.
2. Describe when to choose the Team. Write the Leader's instructions in the
   body, including when to delegate, ask the user and deliver.
3. Write `members/<id>/MEMBER.md` for each role and list the IDs in `members`.
   Reference existing Skills on the roles that use them.
4. For [shared context](spec/agent-teams-spec.md#board), declare a write tool
   and its schema in `tools/<name>.md` beside the role definition. List
   wakeup topics under `subscribe` in `TEAM.md` or `MEMBER.md`.
5. Optionally add [authority rules](spec/agent-teams-spec.md#authority) in
   `authority/act.md`, `inform.md` and `consult.md`. Leave a file blank or
   omit it to supply no rules for that level.

The [specification](spec/agent-teams-spec.md) covers file layout, activation,
question routing and checks for implementers. Team-specific practices such as
[when to escalate](teams/shipyard/references/escalation.md) and
[how to verify compatibility](teams/shipyard/references/verifiers/api-compatibility.md)
travel with the Team.
