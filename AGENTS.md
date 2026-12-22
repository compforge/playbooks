# Working on Agent Playbooks

This repository defines a portable format and publishes Playbooks. A Playbook
sets policy for a kind of work. The harness discovers and activates it,
starts Members and routes messages. [Teamwork](https://github.com/compforge/teamwork)
implements coordination for supported hosts. Keep runtime changes there.

## Where to edit

```text
README.md, README.zh-CN.md       Reader introductions and first use
spec/agent-playbooks-spec*.md    Portable contract and conformance scenarios
template/briefing/               Minimal example using assignments and questions
playbooks/shipyard/              Software delivery policy and working examples
```

Keep the English and Simplified Chinese READMEs in sync on concepts,
examples and links. Keep maintenance guidance here. When changing the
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
- For a collaboration post, define the writer and payload in `tools/<name>.md`
  beside the publishing role’s definition. Trace the topic to each receiver’s
  `subscribe` list. Progress updates need no writer and wake nobody.
- Put decision rules in [authority files](spec/agent-playbooks-spec.md#authority).
  Preserve required notifications, approvals and independent checks when
  changing who handles a task.

## Checking changes

- For each touched example, check YAML headers and nonempty bodies against
  the [file format](spec/agent-playbooks-spec.md#file-format). Match the
  Playbook name to its directory and each declared role to its file.
  Reserve `leader` and `main`. Parse any changed JSON configuration.
- Check [tool definitions](spec/agent-playbooks-spec.md#writers-define-the-data-contract)
  against their filenames and input schemas. Each topic has one writer.
  Every subscription needs a writer, but a writer may have no subscribers.
  Walk the example from assignment through delivery and check who wakes.
- Resolve relative links from the referring file and check heading anchors
  in both languages. For [file overrides](spec/agent-playbooks-spec.md#file-overrides),
  check the effective tree, including links between layers. An omitted
  authority file can inherit rules while a blank one clears that level.
- Compare the result with the relevant [conformance scenarios](spec/agent-playbooks-spec.md#3-check-an-implementation).
  Distinguish checks on the files from behavior exercised in a harness.
