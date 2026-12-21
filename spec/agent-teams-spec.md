# Agent Teams Specification

**Draft 0.1** · [简体中文](agent-teams-spec.zh-CN.md)

A **Team** is a directory of instructions that an agent harness can discover and
activate for a conversation. One **Leader** owns the user's goal. The Leader
can bring in **Members** with distinct responsibilities and keep working with
them as the goal evolves.

The author decides how the team works. The harness supplies discovery, role
activation and communication. The words **MUST**, **SHOULD** and **MAY** mark
requirements, recommendations and options for compatible implementations.

## 1. Write a Team

A minimal Team has two files. This one prepares a briefing from sources supplied
by the user.

```text
briefing/
├── TEAM.md
└── members/
    └── researcher.md
```

**`TEAM.md`** defines the Leader and lists the available roles.

```markdown
---
name: briefing
description: Prepare a decision brief from supplied sources and check disputed claims.
members: [researcher]
---

Own the recommendation. Ask the researcher to check any claim that could
change it. Resolve questions from the sources before asking the user.
Deliver the recommendation, the supporting evidence and the remaining doubts.
```

**`members/researcher.md`** defines a role that the Leader can call on.

```markdown
---
description: Trace disputed claims to their sources and explain conflicting evidence.
---

Read the original sources. Report the relevant passages and how they affect
the claim. If a missing fact changes the comparison, ask the Leader for it.
```

### File format

Each definition MUST be UTF-8 Markdown with a YAML mapping between lines
containing only `---`, starting on the first line, followed by a nonempty
instruction body. Keys MUST be unique. Strings MUST contain non-whitespace
text. Quote values that YAML would otherwise parse as numbers or booleans.

| Field | Where | Meaning |
| --- | --- | --- |
| `name` | Team, required | Team identifier. Must match the directory name. |
| `description` | Both, required | When to use this Team, or what this Member contributes. |
| `members` | Team, required | Nonempty list of distinct role identifiers. Order has no scheduling meaning. |
| `skills` | Both, optional | List of distinct Skill names available for the role to request. |
| `spec` | Team, optional | Format version as a string. Omission means `"0.1"`. |

Team and role identifiers MUST match `^[a-z0-9]+(-[a-z0-9]+)*$`. The role
`leader` is reserved. Each listed role `id` MUST resolve to
`members/<id>.md` inside the Team directory. The filename supplies its identity.
Unlisted files do not create roles. A Team MAY include supporting material
such as `references/`. Resolve local links relative to the referring file.
A harness MUST reject definition paths that escape the Team directory.

A harness MUST reject malformed definitions and unsupported format versions
before activation, identify the offending file and preserve the current
conversation. It SHOULD warn about unknown fields and MUST NOT rely on them
for portable behavior.

### Skills and execution backends

`TEAM.md` skills belong to the Leader. Each Member has its own references.
A harness MUST resolve a reference by name through the role's Skill catalog
and make the result or its unavailability known to that role. Load Skill
instructions when needed. A role MAY use an equivalent method if its
instructions allow it. If an essential capability is missing, report the
blocker to the Leader. A reference grants no permissions and triggers no
installation.

The harness chooses how to run each role. A local subagent and an external
coding agent can fill the same role. Model names, transports, credentials,
session IDs and workspace bindings belong to the deployment.

## 2. Use a Team

### Discover and activate

1. The harness discovers `<root>/<name>/TEAM.md` under configured roots.
   Project `.agents/teams/` and user `~/.agents/teams/` are suggested roots.
   It MUST expose names and descriptions for selection without putting every
   role's instructions into the conversation. If names collide, identify the
   source and resolve the choice before activation. Never merge definitions.
2. A user can request a Team by name. A harness MAY also select a matching
   Team from the goal. Merely listing or discussing a Team MUST NOT activate it.
3. On activation the harness MUST give the Leader the original request,
   relevant conversation context, the Team body, and each Member's identifier
   and description. The Leader handles the triggering request immediately.
   The current agent MAY assume the role or the harness MAY hand off to a new
   session. The user should see which Team took over.
4. Follow-up messages in that conversation MUST reach the active Leader until
   the user leaves or switches Teams. A different conversation MUST NOT inherit
   this activation. Leaving or switching ends routing to the old Leader. Late
   results MUST stay associated with their original work.

### Work together

The Leader chooses when to involve a Member. The harness MUST let the Leader
start a listed Member with its own instructions, the shared goal, a concrete
assignment and relevant context. It MUST support sending that Member follow-up
work with the context needed to continue. A Member's instructions apply only
to that role.

A Member MUST be able to raise a question or blocker before finishing. The
harness MUST deliver questions, decisions and results to the intended recipient
with enough identity to distinguish the sender and assignment. A Member MAY
reach another Member through the Leader. Direct peer messaging is optional.

The Leader SHOULD resolve questions from available evidence and other Members.
When the user owns a decision, ask a focused question and keep independent work
moving where possible. An answer MUST reach the waiting Member through the Leader
without requiring another instruction to continue. Permission requests remain
subject to the host's authorization rules.

### Keep responsibility for the goal

While the Team is active, a Member result, failure or requested answer MUST
allow the Leader to act again even if its previous turn ended. A harness MUST
surface delivery failures or lost execution context. It MUST NOT present a
fresh session as a successful recovery. Background execution and recovery
after a host restart are optional.

The Leader evaluates progress against the user’s goal and the Team instructions.
It should continue, request a decision, report a concrete blocker, or deliver
the outcome. Ending a turn or a Member assignment alone never establishes
goal completion. The Team defines any review or acceptance process.

## 3. Check an implementation

| Scenario | Observable result |
| --- | --- |
| Ask which Teams can help with a brief. | The catalog is visible. No Team takes over. |
| Ask the briefing Team to compare two proposals. | The Leader starts on that request. The user need not repeat it. |
| A Member asks which budget applies. The user replies “Use the annual budget.” | The Leader routes the answer to that assignment. The Member continues without a second user prompt. |
| The Member finds conflicting totals. | The Leader can send a follow-up to the same Member and receives its revised finding. |
| An unrelated chat or a new Team is active when a late result arrives. | The result stays with the original assignment. |
| A requested Skill is missing. | The affected role sees the missing reference and can report a blocker or use an allowed alternative. |
| A listed role has no definition. | Activation fails with the missing path. The previous conversation remains usable. |

See the [briefing template](../template/briefing/TEAM.md) and
[feature delivery Team](../teams/feature-delivery/TEAM.md) for complete examples.
