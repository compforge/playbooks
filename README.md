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

[Read the 0.1 draft](spec/agent-teams-spec.md) · [Copy a template](template/briefing/TEAM.md) · [Explore the delivery Team](teams/shipyard/TEAM.md)

## Try the format

With a compatible harness configured to discover `.agents/teams/`, copy
[the entire shipyard directory](teams/shipyard) to
`.agents/teams/shipyard/` in a project. Then ask the team to take on a change.

> Use shipyard to add a date filter to CSV exports. Keep existing
> clients working and prepare a PR.

The Leader can ask a developer to trace the query while a verifier prepares
boundary cases. If the time zone is ambiguous, the Leader asks you. Reply
“Use the account time zone” and the team can continue with that decision.

The [shipyard Team](teams/shipyard/TEAM.md) requires [Board](spec/agent-teams-spec.md#board)
support. Each role declares its channel permissions and subscriptions.
A `changes.ready` post wakes the reviewer and verifier in parallel.
If a midnight record is missing,
the verifier posts `verification.failed` with a reproduction. The developer
receives it directly and publishes a revised patch for both to check.

The Leader chooses members for each request. A simple edit can go straight
to the developer. “Open an MR for this diff” needs only the
[shipper](teams/shipyard/members/shipper.md). For a deployment, the shipper
reports the image and environment so the verifier can check the running change.

For “fix a typo and open an MR”, the developer makes the edit and the shipper
opens the MR. The Leader can start optional review, share the MR link and
move on to your next request. The reviewer sends `reviews.reported` to the
Leader with the original task and revision. Required checks still apply.

[Teamwork](https://github.com/compforge/team-plugins) implements Board for Codex and DSH.
For a Team that needs only assignments and answers, see the
[briefing template](template/briefing/TEAM.md).

## Author a Team

1. Copy [the briefing template](template/briefing) and give the directory and
   its `TEAM.md` the same name.
2. Describe when to choose the Team. Write the Leader's instructions in the
   body, including when to delegate, ask the user and deliver.
3. Add a file under `members/` per role, then list the role IDs in `members`.
   Reference existing Skills on the roles that use them.

The [specification](spec/agent-teams-spec.md) covers file layout, activation,
question routing and checks for implementers. Team-specific practices such as
[when to escalate](teams/shipyard/references/escalation.md) and
[how to verify compatibility](teams/shipyard/references/verifiers/api-compatibility.md)
travel with the Team.
