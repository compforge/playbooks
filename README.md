[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Teams

> Skills guide how agents use tools. Teams guide how agents work with other agents.

Package how a group of agents works together in a directory you can share
across projects. A user delegates a goal to one Leader. The Leader decides
who to involve, handles follow-up questions and stays responsible for delivery.

You can think of a Team Spec as a declarative description of a distributed
agent system. The spec defines who does what and how agents work together.
The harness starts the agents and handles communication between them.

[Read the 0.1 draft](spec/agent-teams-spec.md) · [Copy a template](template/briefing/TEAM.md) · [Explore the delivery Team](teams/feature-delivery/TEAM.md)

## Try the format

With a compatible harness configured to discover `.agents/teams/`, copy
[the entire feature-delivery directory](teams/feature-delivery) to
`.agents/teams/feature-delivery/` in a project. Then ask the team to take on a change.

> Use feature-delivery to add a date filter to CSV exports. Keep existing
> clients working and prepare a PR.

The Leader can ask a developer to trace the query while a verifier prepares
boundary cases. If the time zone is ambiguous, the Leader asks you. Reply
“Use the account time zone” and the team can continue with that decision.

This repository contains the format and examples. Running a Team requires
harness support. [TeamKit](https://github.com/compforge/teamkit) is the
companion project for integrations. The examples are usable as plain Markdown
for design and review before an integration is available.

## Author a Team

1. Copy [the briefing template](template/briefing) and give the directory and
   its `TEAM.md` the same name.
2. Describe when to choose the Team. Write the Leader's instructions in the
   body, including when to delegate, ask the user and deliver.
3. Add a file under `members/` per role, then list the role IDs in `members`.
   Reference existing Skills on the roles that use them.

The [specification](spec/agent-teams-spec.md) covers file layout, activation,
question routing and checks for implementers. Team-specific practices such as
[when to escalate](teams/feature-delivery/references/escalation.md) and
[how to verify compatibility](teams/feature-delivery/references/verifiers/api-compatibility.md)
travel with the Team.
