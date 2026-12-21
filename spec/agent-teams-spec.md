# Agent Teams Specification

**Draft 0.2** · [简体中文](agent-teams-spec.zh-CN.md)

A **Team** is a directory of instructions that an agent harness can discover and
activate for a conversation. One **Leader** owns the user's goal. The Leader
can bring in **Members** with distinct responsibilities and keep working with
them as the goal evolves. A Team can also use a [Board](#board) to share
work and wake Members when relevant messages arrive.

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
    └── researcher/
        └── MEMBER.md
```

**`TEAM.md`** describes when to use the Team and lists the available Members.
Its body guides the agent in the current conversation as **Leader**. The role
is implicit. Authors do not declare a separate Leader or list one in `members`.

```markdown
---
spec: "0.2"
name: briefing
description: Prepare a decision brief from supplied sources and check disputed claims.
members: [researcher]
---

Own the recommendation. Ask the researcher to check any claim that could
change it. Resolve questions from the sources before asking the user.
Deliver the recommendation, the supporting evidence and the remaining doubts.
```

**`members/researcher/MEMBER.md`** defines a role that the Leader can call on.

```markdown
---
description: Trace disputed claims to their sources and explain conflicting evidence.
---

Read the original sources. Report the relevant passages and how they affect
the claim. If a missing fact changes the comparison, ask the Leader for it.
```

### File format

`TEAM.md`, `members/<id>/MEMBER.md` and collaboration tool definitions MUST
use UTF-8 Markdown. Each starts with a YAML mapping between lines containing
only `---`, followed by a nonempty instruction body. Keys MUST be unique.
String fields MUST contain non-whitespace text. Quote values that YAML
would otherwise parse as numbers or booleans.

The following fields apply to `TEAM.md` and `MEMBER.md`.

| Field | Where | Meaning |
| --- | --- | --- |
| `name` | Team, required | Team identifier. Must match the directory name. |
| `description` | Both, required | When to use this Team, or what this Member contributes. |
| `members` | Team, required | Nonempty list of distinct available roles. Listing a role does not start it. Order has no scheduling meaning. |
| `subscribe` | Both, optional | Distinct, exact Board topics that wake this role. Defaults to `[]`. |
| `skills` | Both, optional | List of distinct Skill names available for the role to request. |
| `spec` | Team, optional | Format version as a string. Omission means `"0.2"`. |

Team and role identifiers MUST match `^[a-z0-9]+(-[a-z0-9]+)*$`. The role
`leader` is reserved. Each listed role `id` MUST resolve to
`members/<id>/MEMBER.md` inside the Team directory. The directory name supplies its identity.
Unlisted files do not create roles. A Team MAY include supporting material
such as `references/`. Resolve local links relative to the referring file.
A harness MUST reject definition paths that escape the Team directory.

A harness MUST reject malformed definitions and unsupported format versions
before activation, identify the offending file and preserve the current
conversation. It SHOULD warn about unknown fields and MUST NOT rely on them
for portable behavior.

### Authority

A Team MAY add an `authority/` directory beside `TEAM.md`. Each file contains
plain UTF-8 Markdown rules. The filename sets the level. No YAML header or
registration in `TEAM.md` is required.

| Level | File | When a rule applies |
| --- | --- | --- |
| L1 | [`authority/act.md`](../teams/shipyard/authority/act.md) | Act within the assigned scope without a separate notice or approval request. |
| L2 | [`authority/inform.md`](../teams/shipyard/authority/inform.md) | Notify the named people or roles at the specified point. Continue without waiting for a reply. |
| L3 | [`authority/consult.md`](../teams/shipyard/authority/consult.md) | Obtain explicit human approval for the action and target before proceeding. Keep independent work moving. |

Describe the action, who takes it and when the rule applies. For L2, name
the recipients and what to report. For L3, Members go through the Leader.
Silence and Board messages cannot authorize an action. Approval covers only
the agreed scope. A change in target requires a decision for the new target.

The harness MUST make applicable rules available to the Leader and Members
before they act, including when a Board event starts a Member. If rules overlap,
the highest level governs whether to wait. Keep any required notifications.
Host permissions and required checks still apply at every level.

The directory and each file are optional. Missing, empty or whitespace-only
files contribute no rules. If no rule matches, the harness decides how to
proceed under its own policies. There is no default level.

To change a decision's level, move its rule to the corresponding file.
For example, a team can move a staging deployment from `consult.md` to
`inform.md`, then to `act.md` as its rollout process matures.

### Board

**Read broadly, write selectively, wake selectively.**

A Board holds shared context for one Team activation in one conversation.
Every member can access the shared context. Each member decides what to
read, declares what it contributes, and subscribes to what requires its
attention. The same rules apply to the Leader.

#### Read original posts on demand

For a Team using a Board, the harness MUST let every role list topics and
post history, search across topics and retrieve full posts by ID, for
example through `board_list`, `board_search` and `board_read`. This includes
earlier posts in the activation, even for a role with no tools or
subscriptions of its own. The harness SHOULD load content on demand and
avoid injecting every update into every session. Reading MUST NOT create
a subscription, wake a role or confer write access.

Teams SHOULD preserve original evidence or source references suitable for
all participants. Private sessions stay private. Access to a post grants
no access to external resources it references. This excerpt shows part of
[shipyard](../teams/shipyard/TEAM.md).

```text
shipyard/
├── TEAM.md
├── tools/record-request.md
└── members/
    ├── developer/
    │   ├── MEMBER.md
    │   └── tools/submit-change.md
    └── reviewer/
        ├── MEMBER.md
        └── tools/report-review.md
```

The harness MUST discover and generate write tools for the Leader from
`tools/*.md` at the Team root and for each listed Member from its own
`members/<id>/tools/*.md`. An absent or empty directory grants no writes.
A Team using only assignments and answers can omit all tools and
subscriptions and run without a Board.

#### Writers define the data contract

The [developer’s tool](../teams/shipyard/members/developer/tools/submit-change.md)
defines what to share for each revision.

```markdown
---
name: submit-change
description: Share a candidate for independent verification.
operation: write
topic: changes.ready
input:
  type: object
  required: [task, base, revision, summary, evidence]
  properties:
    task: {type: string, minLength: 1}
    base: {type: string, minLength: 1}
    revision: {type: string, minLength: 1}
    summary: {type: string, minLength: 1}
    evidence: {type: string, minLength: 1}
  additionalProperties: false
---

Publish once per immutable revision. Include the agreed behavior in the
summary and the checks run, observed results and gaps in the evidence.
```

| Field | Meaning |
| --- | --- |
| `name` | Filename without `.md`. Uses the role identifier syntax and is unique within the role. |
| `description` | Helps the role select the tool. |
| `operation` | Always `write`. |
| `topic` | Exact `channel.event`. Both parts MUST match `^[a-z][a-z0-9_-]*$`. |
| `input` | JSON Schema (2020-12) for the payload. The root type MUST be `object`. References stay within this schema. |

All fields are required. The body explains when to publish and what
evidence to include. Each topic MUST have exactly one write tool and MAY
have zero subscribers. The harness MUST reject legacy role-level `board`
fields, unknown tool fields, invalid schemas, duplicate writers and
subscriptions without a writer. Tool files MUST NOT declare executable
implementations. The harness MUST never execute their bodies as scripts.

#### Roles choose which posts wake them

Declare `subscribe` in the Leader’s `TEAM.md` or a Member’s `MEMBER.md`
header. For example, the [reviewer](../teams/shipyard/members/reviewer/MEMBER.md)
uses this subscription.

```yaml
subscribe: [operations.mr_created]
```

Subscriptions determine only which new posts wake the role. An omitted or
empty list means no Board wakeups. The reviewer can look up the request
and design at any time. Only `operations.mr_created` wakes it. Everyone can read
an advisory `reviews.reported` post, though only the Leader subscribes.

### Skills and execution backends

Team collaboration tools cover only reads and writes to shared context.
Every Member can use general capabilities permitted by its own harness.
For example, a reviewer can inspect a diff using the harness’s built-in tools
and publish findings through a Board tool. The `skills` list names relevant
Skills without restricting access to other Skills the harness makes available.

`TEAM.md` skills belong to the Leader. Each Member has its own references.
A harness MUST resolve a reference by name through the role's Skill catalog
and make the result or its unavailability known to that role. Load Skill
instructions when needed. A role MAY use an equivalent method if its
instructions allow it. If an essential capability is missing, report the
blocker to the Leader. A reference grants no permissions and triggers no
installation.

The harness typically starts a Member as a native subagent when work arrives.
It MAY use another backend, such as an external coding agent, if it preserves
the same role, communication and continuation guarantees.

### Member configuration

A Team MAY include `members/<id>/config.json` next to `MEMBER.md`. For example,
a [steward](../teams/shipyard/members/steward/MEMBER.md) handling routine support and delivery
could use a quicker model on a specific local adapter.

```json
{
  "profile": "delivery",
  "model": "fast-model"
}
```

The file is a UTF-8 JSON object. Both fields are optional nonempty strings.
`profile` selects a host-defined execution profile. The host can bind profiles
to different harnesses or versions. `native` selects the host's native subagent.
`model` selects a model on the resolved backend. Only the host can define
commands, credentials, transports, permissions and workspace bindings.
A Team MUST NOT supply them through this file.

Resolve each field independently at activation, using the host's explicit
override for this Member, then the file, then the host default. An absent
file and `{}` have the same effect. Reject invalid configuration, unknown
fields and unavailable profiles before taking over. If a backend only detects
an unavailable model at launch, report the blocker to the Leader. Never
silently substitute a model or profile. Keep the binding for follow-ups,
answers and subscription wakeups throughout this activation.

## 2. Use a Team

### Discover and activate

1. The harness discovers `<root>/<name>/TEAM.md` under configured roots.
   Project `.agents/teams/` and user `~/.agents/teams/` are suggested roots.
   It MUST expose names and descriptions for selection without putting every
   role's instructions into the conversation. If names collide, identify the
   source and resolve the choice before activation. Never merge definitions.
2. Ordinary requests can stay with the current agent. A user can request a Team
   by name, or the harness MAY match a goal to a Team's `description`. Merely
   listing or discussing a Team MUST NOT activate it or create a Board.
3. On activation the current agent SHOULD assume the Leader role. The harness
   MUST preserve the user's conversation and give the Leader the original
   request, relevant context, Team body and each Member's identifier and
   description. The Leader handles the triggering request immediately.
   The user should see which Team took over.
4. Follow-up messages in that conversation MUST reach the active Leader until
   the user leaves or switches Teams. A different conversation MUST NOT inherit
   this activation. Leaving or switching ends routing to the old Leader. Late
   results MUST stay associated with their original work.

### Work together

The Leader can assign work directly. A Board subscription can also start a
Member. In either case the harness MUST provide that Member's instructions,
the shared goal and the context needed to act. For direct work, include the
Leader's assignment. For a subscription, include the triggering message
reference so the Member can read it and follow its role instructions.
The harness MUST support sending follow-up work to the same Member with the
context needed to continue. A Member's instructions apply only to that role.

A Member MUST be able to raise a question or blocker before finishing. The
harness MUST deliver questions, decisions and results to the intended recipient
with enough identity to distinguish the sender and assignment. A Member MAY
reach another Member through the Leader. Direct peer messaging is optional.

The Leader SHOULD resolve questions from available evidence and other Members.
When the user owns a decision, ask a focused question and keep independent work
moving where possible. An answer MUST reach the waiting Member through the Leader
without requiring another instruction to continue. Permission requests remain
subject to the host's authorization rules.

### Bind tools and deliver Board events

1. **Check capabilities.** Before activation the harness MUST validate all
   roles and check that it can supply the declared operations and wakeups.
   If it cannot, it MUST identify the role and missing capability, reject
   activation and preserve the conversation. It MUST NOT silently substitute
   Leader forwarding. A failure discovered when starting an external Member
   MUST be reported to the Leader.
2. **Bind tools.** The harness MUST bind general reads to the current
   activation and supply each role only its own declared write tools,
   descriptions and instructions. Bind the writer and topic outside caller
   control. Check the activation on every operation, including listing,
   search and retrieval by ID. Native tools, MCP or equivalent adapters
   can provide these capabilities.
3. **Publish and read.** The harness MUST validate writes against `input`
   before appending a post to the bound topic. Return a unique ID within
   the activation. Each post contains its ID, author role, topic and full
   original payload. Make the post readable before waking subscribers.
   Rejected writes MUST neither persist nor trigger wakeups. Board posts
   cannot grant approval for actions.
4. **Wake subscribers.** Subscriptions take effect at activation, even for
   roles that have never run. A new post wakes only exact topic subscribers,
   excluding its author. The harness MUST start or resume these roles, or
   queue the notice if busy, without requiring a Leader turn. Deliver each
   post at most once per recipient with the author, topic and a retrievable
   reference. Batching MUST preserve each reference. Report delivery failures
   to the Leader. Assignments and answers can still wake roles independently.
5. **Isolate activations.** Ending an activation MUST revoke bindings and
   stop pending notifications. A new activation MUST NOT inherit messages,
   permissions or subscriptions. Concurrent conversations MUST have independent
   Boards even for the same Team and project. Posts in one stay inaccessible
   to the other and cannot cause wakeups there.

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
| Only the steward selects a model. The host overrides only its profile. | The steward uses that model on the selected profile. Other Members inherit host defaults. |
| A Member supplies a command or an unknown profile. | Activation fails and the original conversation continues. |
| Two conversations activate shipyard in the same project. | Each has its own Board. A revision in one is invisible to the other and only wakes its own subscribers. |
| Ask which Teams can help with a brief. | The catalog is visible. No Team takes over. |
| Ask the briefing Team to compare two proposals. | The Leader starts on that request. The user need not repeat it. |
| The `authority/` directory is absent, the files are blank or no rule matches. | The harness applies its own policy without assigning a Team level. |
| A rule for publishing a report moves from `consult.md` to `inform.md`. | The specified recipient is notified. The Team no longer requires a reply before proceeding. |
| A Board event triggers an action covered by both `act.md` and `consult.md`. | The action waits for human approval. Other work continues. |
| A Member asks which budget applies. The user replies “Use the annual budget.” | The Leader routes the answer to that assignment. The Member continues without a second user prompt. |
| The Member finds conflicting totals. | The Leader can send a follow-up to the same Member and receives its revised finding. |
| An unrelated chat or a new Team is active when a late result arrives. | The result stays with the original assignment. |
| A requested Skill is missing. | The affected role sees the missing reference and can report a blocker or use an allowed alternative. |
| A listed role has no definition. | Activation fails with the missing path. The previous conversation remains usable. |
| A Member with no writers or subscriptions receives an assignment. | It can list, search and retrieve earlier posts in this activation. Reading causes no subscriptions or wakeups. |
| Two tools write the same topic or a subscription has no writer. | Activation fails with the topic and affected files. |
| The developer submits a change without `revision`. | The write fails without storing a post or waking anyone. |
| The reviewer checks an earlier clarification. | It can search by task and read the original post without having been woken when it was published. |
| Advisory review publishes `reviews.reported`. | Only the Leader receives the notice. The developer can inspect the report without interrupting its current task. |
| The harness cannot wake subscribers. | It can run briefing but rejects shipyard before taking over. |
| A developer posts `changes.ready` in shipyard. | Only the verifier wakes. The reviewer can still read the post. |
| The developer tries to publish `verification.passed`. | Publication fails and nobody wakes. |
| The steward reports an updated MR while the reviewer is busy. | The Leader receives the notice and the reviewer receives the new reference after its current work. |

See the [briefing template](../template/briefing/TEAM.md) and
[shipyard Team](../teams/shipyard/TEAM.md) for complete examples.
