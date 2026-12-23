# Working on Agent Playbooks

This repository defines a portable format and publishes Playbooks. A Playbook
sets policy for a kind of work. The harness discovers and activates it,
starts Members and routes messages. [Teamwork](https://github.com/compforge/teamwork)
implements coordination for supported hosts. Keep runtime changes there.

## Core principles

- Keep the portable contract small. An author describes what each role
  owns, which messages matter and what to share. Let Members decide the
  next step from the goal, the Board and their own context.
- A role can have zero, one or several Members. A Session carries individual
  context. The Board carries what the Team shares. The harness owns routing,
  scheduling and best-effort Session reuse.
- Main owns the outcome. Members can consult each other directly. Waking
  a Member never grants permission or satisfies an independent check.

## Where to edit

```text
README.md, README.zh-CN.md       Reader introductions and first use
docs/*.md                        Design rationale in Chinese
spec/agent-playbooks-spec*.md    Portable contract and conformance scenarios
template/briefing/               Minimal example using assignments and questions
playbooks/shipyard/              Software delivery policy and working examples
```

Keep the English and Simplified Chinese READMEs in sync on concepts,
examples and links. Keep one Chinese file per design topic under `docs/`.
Use [roles and models](docs/agent-and-playbook.md) for decisions about
division of labor, [context](docs/context.md) for continuity across Sessions
and [collaboration](docs/collaboration.md) for message-driven handoffs.
Label these links as Chinese in the English README.

Keep maintenance guidance here. When changing the
[English spec](spec/agent-playbooks-spec.md) or [Chinese spec](spec/agent-playbooks-spec.zh-CN.md),
match the strength of each requirement, its defaults and its examples in
both languages. Update the affected scenarios in section 3 with observable
outcomes. Keep choices specific to Shipyard, such as who verifies a patch
before commit, in Shipyard.

## Editing a Playbook

Start with the [briefing template](template/briefing) for a new Playbook.
In `PLAYBOOK.md`, describe when to use it and tell the Leader what counts
as done, what to delegate and when to ask the user. Main owns the outcome.
A role defines responsibilities and can have several Members.

- Put specialist instructions and Skill references in `roles/<id>/ROLE.md`.
  Keep reusable checklists in `references/` and link from the instructions
  that use them.
- Describe what the role shares in its instructions. Use optional `watch`
  for exact message topics. Direct messages work without a watch.
- Put decision rules in [authority files](spec/agent-playbooks-spec.md#authority).
  Preserve required notifications, approvals and independent checks when
  changing who handles a task.

## Checking changes

- For each touched example, check YAML headers and nonempty bodies against
  the [file format](spec/agent-playbooks-spec.md#file-format). Match the
  Playbook name to its directory and each declared role to its file.
  Reserve `leader` and `main`. Parse any changed JSON configuration.
- Check the [Board contract](spec/agent-playbooks-spec.md#board).
  Match the topics in role instructions with the intended watches.
  Walk the example from assignment through delivery. Check who wakes,
  who receives a reply and when the Leader needs to intervene.
- Resolve relative links from the referring file and check heading anchors
  in both languages. For [file overrides](spec/agent-playbooks-spec.md#file-overrides),
  check the effective tree, including links between layers. An omitted
  authority file can inherit rules while a blank one clears that level.
- Compare the result with the relevant [conformance scenarios](spec/agent-playbooks-spec.md#3-check-an-implementation).
  Distinguish checks on the files from behavior exercised in a harness.
