# Agent Playbooks Specification

**Draft 0.3** · [简体中文](agent-playbooks-spec.zh-CN.md)

A **Playbook** provides reusable guidance for bringing one kind of work to
completion. It defines what counts as done, which roles can help, who can
make decisions and when to involve a human. Authors keep this guidance in
a directory tree. The harness discovers Playbooks, activates a Playbook for
a conversation, starts Members and delivers messages.

The agent talking directly to the user is the **Main Member** (Main).
The **Main Session** is the conversation between the user and the Leader.
It carries the user’s intent for a delivery as they clarify requirements,
request fixes or pursue several goals at once. Main owns the outcome.

The Members working together in one Main Session under one Playbook form
a **Team**. The same Team can continue across activations. Each activation
sets the lifetime of tool bindings and message routing.

**Delegation is the default. Coverage is a fallback.** The Leader
coordinates the work and assigns specialist tasks to Members as needed.
Roles can remain unfilled. Authority and independence requirements always apply.

The words **MUST**, **SHOULD** and **MAY** mark requirements,
recommendations and options for compatible implementations.

### Role, Member and Session

- A **Role** defines responsibilities, Skill references, collaboration tools
  and execution settings. **Leader** is implicit. The Playbook declares each
  additional role once.
- A **Member** MUST hold one role at a time in a Team. Leader is Main’s
  default role and is exclusive to Main. Main MAY switch roles to
  [cover work temporarily](#leader-coverage). All other Members MUST keep
  their original role. A harness MAY run multiple Members
  in the same declared role within the [Team and role limits](#counting-members).
- A **Session** can hold conversation history and working context.
  Members may have their own Sessions for work on the Team.

The harness MUST identify a Member globally by Playbook name, role name
and Member name. Main MUST keep the identity `<playbook>/leader/main`
even during coverage. The same Member can participate in several Teams.
Each [Board](#board) tracks participation independently. A shared identity
grants no access to another Board.

Identity persists across changes of backend or Session. Where supported,
the harness SHOULD keep each Member’s context separate and preserve it
across wakeups. Neither isolation nor continuity is required for activation,
including for remote agents.

For example, `roles: [architect, developer]` declares two roles. If the
work splits into independent tasks, two architects and four developers
can share a Board with Main. The Leader can address
all six individually without requiring six more Sessions.

## 1. Write a Playbook

A minimal Playbook has two files. This one prepares a briefing from
sources supplied by the user.

```text
briefing/
├── PLAYBOOK.md
└── roles/
    └── researcher/
        └── ROLE.md
```

**`PLAYBOOK.md`** describes when to use the Playbook and lists the available roles.
Its body guides the agent in the current conversation as **Leader**. The role
is implicit. Authors MUST NOT define `roles/leader/ROLE.md` or list `leader` in `roles`.

```markdown
---
spec: "0.3"
name: briefing
description: Prepare a decision brief from supplied sources and check disputed claims.
roles: [researcher]
---

Own the recommendation. Ask the researcher to check any claim that could
change it. Resolve questions from the sources before asking the user.
Deliver the recommendation, the supporting evidence and the remaining doubts.
```

**`roles/researcher/ROLE.md`** defines a role that the Leader can call on.

```markdown
---
description: Trace disputed claims to their sources and explain conflicting evidence.
---

Read the original sources. Report the relevant passages and how they affect
the claim. If a missing fact changes the comparison, ask the Leader for it.
```

### File format

`PLAYBOOK.md`, `roles/<id>/ROLE.md` and collaboration tool definitions MUST
use UTF-8 Markdown. Each starts with a YAML mapping between lines containing
only `---`, followed by a nonempty instruction body. Keys MUST be unique.
String fields MUST contain non-whitespace text. Quote values that YAML
would otherwise parse as numbers or booleans.

The following fields apply to `PLAYBOOK.md` and `ROLE.md`.

| Field | Where | Meaning |
| --- | --- | --- |
| `name` | Playbook, required | Playbook identifier. Must match the directory name. |
| `description` | Both, required | When to use this Playbook, or what the role contributes. |
| `roles` | Playbook, required | Nonempty list of distinct role IDs. The list sets neither Member counts nor scheduling order. Listing a role starts no Members. |
| `subscribe` | Both, optional | Distinct, exact Board topics that wake this role. Defaults to `[]`. |
| `skills` | Both, optional | List of distinct Skill names available for the role to request. |
| `spec` | Playbook, optional | The only supported value is the string `"0.3"`. This is also the default. |

Playbook and role identifiers MUST match `^[a-z0-9]+(-[a-z0-9]+)*$`. The role
names `main` and `leader` are reserved. Each listed role `id` MUST resolve to
`roles/<id>/ROLE.md` inside the Playbook directory. The directory name supplies its identity.
Unlisted files do not create roles. A Playbook MAY include supporting material
such as `references/` or `scripts/`. For example, `ROLE.md` can link to
`../../scripts/compare.py` to compare a baseline with a candidate.
Bundling a script does not define a Board tool or cause the harness to run
it during discovery or activation. Resolve local links relative to the referring file.
A harness MUST reject definition paths that escape the Playbook directory.

A harness MUST reject malformed definitions and unsupported format versions
before activation, identify the offending file and preserve the current
conversation. It SHOULD warn about unknown fields and MUST NOT rely on them
for portable behavior.

### Authority

A Playbook MAY add an `authority/` directory beside `PLAYBOOK.md`. Each file contains
plain UTF-8 Markdown rules. The filename sets the level. No YAML header or
registration in `PLAYBOOK.md` is required.

| Level | File | When a rule applies |
| --- | --- | --- |
| L1 | [`authority/act.md`](../playbooks/shipyard/authority/act.md) | Act within the assigned scope without a separate notice or approval request. |
| L2 | [`authority/inform.md`](../playbooks/shipyard/authority/inform.md) | Notify the named people or roles at the specified point. Continue without waiting for a reply. |
| L3 | [`authority/consult.md`](../playbooks/shipyard/authority/consult.md) | Obtain explicit human approval for the action and target before proceeding. Keep independent work moving. |

Describe the action, who takes it and when the rule applies. For L2, name
the recipients and what to report. For L3, Main seeks human approval
on behalf of the Team, including while covering another role.
Silence and Board messages cannot authorize an action. Approval covers only
the agreed scope. A change in target requires a decision for the new target.

The harness MUST make applicable rules available to all Members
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

**Everyone can read and share progress. Roles control collaboration posts and subscriptions.**

A **Board** is optional. When enabled, it holds shared context for one
combination of harness, Main Session ID and Playbook name. The harness MUST
reopen the same Board on later activations with that combination, including
after exit, a switch to another Playbook and back, or a harness restart.
Changing any one of the three selects a separate Board. Activations control
who can act on a Board and when.

The harness MUST preserve two logical views across activations and let
every Member on the Board read both. Presentation and storage are up to
the harness.

#### Current

**Current** presents the Board’s state in three zones.

1. **Members** lists all Members, including Main from activation. The harness
   MUST maintain one entry per Member with their identity, current role, join
   time and most recent wakeup time, if any. Main keeps the same entry
   when switching roles. Reopening the Board preserves join and wakeup times.
2. **Goals** lists open goals in creation order. Each entry contains just
   `text` and `createdAt`, the time recorded by the harness. Only Main can
   add goals or explicitly complete one by its text and creation time.
   Completion removes that entry from Goals. Several goals can coexist.
   Members judge their relevance from context. A newer goal never replaces
   an older one.
3. **Messages** preserves two kinds of original posts.
   - **`progress`** is a free-text update. The harness MUST let every Member,
     including Main, share progress without a declared tool. Progress MUST
     NOT trigger subscriptions or wake anyone.
   - **`collaboration`** is a post published through a write tool declared
     for the author's current role. Only these posts can wake topic subscribers.

The first goal comes from the initial activation. On reentry, if the
activation goal matches the text of an open goal, the harness MUST reuse
that entry without changing its timestamp or position. Otherwise it MUST
apply the [goal limit](#playbook-configuration) to the new entry. At capacity,
the harness MUST keep the Board accessible so Main can complete existing work.

#### History

**History** records Member operations on this Board in order, including
joins, wakeups, role changes, adding and completing goals, publishing
messages, listing, searching and reading. Each record MUST identify the
Member and their role, when the operation took place, what they did
and which zone it affected. Include references to entries where applicable.
For example, the creation and completion of a goal remain traceable after
it leaves Goals.
Search text need not be retained.

Reading either view MUST NOT change Current, create a subscription, wake
anyone or confer write access. Only new collaboration posts trigger topic
wakeups. The harness SHOULD load content on demand and avoid injecting
every update into every Session.

#### Read original posts on demand

The harness MUST let every Member list topics, browse and search both
kinds of messages and retrieve full posts by ID. This includes earlier
posts on this Board from before the Member joined or from a previous
activation, even if the reader's role has no tools or subscriptions.

Teams SHOULD preserve original evidence or source references suitable for
all participants. The Board MUST NOT automatically expose private
conversation history. Access to a post grants no access to external resources
it references. This excerpt shows part of
[shipyard](../playbooks/shipyard/PLAYBOOK.md).

```text
shipyard/
├── PLAYBOOK.md
├── tools/record-request.md
└── roles/
    ├── developer/
    │   ├── ROLE.md
    │   └── tools/submit-change.md
    └── reviewer/
        ├── ROLE.md
        └── tools/report-review.md
```

The harness MUST discover and generate write tools for the Leader from
`tools/*.md` at the Playbook root and for each listed role from its
`roles/<id>/tools/*.md`. An absent or empty directory grants no
collaboration writers. A Playbook using only assignments and answers can omit all
tools and subscriptions and run without a Board.

#### Writers define the data contract

The [developer’s tool](../playbooks/shipyard/roles/developer/tools/submit-change.md)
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

Declare `subscribe` in the Leader’s `PLAYBOOK.md` or a role’s `ROLE.md`
header. For example, the [reviewer](../playbooks/shipyard/roles/reviewer/ROLE.md)
uses this subscription.

```yaml
subscribe: [operations.mr_created]
```

Subscriptions determine which new collaboration posts wake the role. An omitted or
empty list means no Board wakeups. The reviewer can look up the request
and design at any time. Only `operations.mr_created` wakes it. Everyone can read
an advisory `reviews.reported` post, though only the Leader subscribes.

### Skills and execution backends

Every Member can use general capabilities permitted by its own harness.
For example, a reviewer can inspect a diff using the harness’s built-in tools
and publish findings through a Board tool. The `skills` list names relevant
Skills without restricting access to other Skills the harness makes available.

`PLAYBOOK.md` skills belong to the Leader. Each member role declares its own references.
A harness MUST resolve a reference by name through the role's Skill catalog
and make the result or its unavailability known to that role. Load Skill
instructions when needed. A role MAY use an equivalent method if its
instructions allow it. If an essential capability is missing, report the
blocker to the Leader. A reference grants no permissions and triggers no
installation.

The harness MAY use a standalone agent, a native subagent or any other backend.
All backends, including remote agents, MUST meet the same requirements for
roles, communication and task routing.

### Playbook configuration

Place the optional `config.json` beside `PLAYBOOK.md`, as in
[Shipyard](../playbooks/shipyard/config.json).

```json
{"maxMembers": 10, "maxGoals": 5}
```

The file MUST be a UTF-8 JSON object with only these optional fields.
Defaults apply when the file or a field is absent.

| Field | Limit | Default |
| --- | --- | --- |
| `maxMembers` | Nonnegative safe integer. Counts Members across all roles, excluding Main. | No Team limit. Role limits still apply. |
| `maxGoals` | Positive safe integer. Counts all open goals, including the activation goal while open. | 5 |

At capacity the harness MUST reject a new goal, identify the limit and
leave every existing entry intact. The Leader should finish existing work
before taking on more. Removing a completed entry frees one place.
Neither action wakes subscribers.

### Role configuration

A Playbook MAY set a Member limit and execution defaults for each role in
`roles/<id>/config.json` beside `ROLE.md`. For example, to have a single
researcher handle all checks in a briefing, add `roles/researcher/config.json`.

```json
{"maxMembers": 1}
```

The file MUST be a UTF-8 JSON object. All fields are optional. An absent file
and `{}` have the same effect.

| Field | Meaning |
| --- | --- |
| `maxMembers` | Nonnegative safe integer (0 through 9007199254740991). Limits Members in this role, excluding Main. If omitted, any Team limit still applies. |
| `harness` | Nonempty string naming the harness that runs Members in this role. The host resolves the name. `native` or the current host's name selects its native subagents. |
| `model` | Nonempty string selecting a model on the resolved backend. |

Before activation, the harness MUST reject invalid Playbook or role configuration
and unknown fields. For roles that can start Members, it MUST also reject
unavailable harnesses. Only the host can define
commands, credentials, transports, permissions and workspace bindings.
A Playbook MUST NOT supply them through either file.

#### Counting Members

For every direct assignment and subscription wakeup, the harness MUST
enforce both applicable limits. Main MUST NOT count toward either limit,
even during coverage. Each other Member counts once toward the Team total
and once toward its role. Counts are per Board, independent of concurrency.
Returning Members MUST count on reentry, even before their first new
assignment. Without a Board, counts apply to the current activation.

- Declaring a role, subscription or limit MUST NOT start a Member or
  reserve a place. The first assignment to a Member MUST count immediately,
  even when the work is queued. Idle and faulted Members still count.
- Follow-ups, answers, recovery and Session changes MUST preserve the
  Member's identity. At capacity, posts requiring no new Members MUST still
  reach eligible recipients, queuing notices for busy Members.
- If a direct assignment would exceed a positive limit, the harness MUST reject
  it before queuing or starting work. It MUST tell the Leader which Team or
  role limit blocked the assignment and MUST NOT redirect it.

#### Leader coverage

Main MAY temporarily cover a declared role only when delegation is
unavailable. For example, no suitable Member can take the task and a
Team or role limit prevents starting one, or an execution backend fails
and leaves the role without a working Member. Task simplicity alone never
justifies coverage. If a suitable Member is busy, queue a follow-up or
wait for that Member.

A limit of `0` prevents creating additional Members in that scope. The harness MUST
validate configuration syntax, skip backend availability checks for these
roles and reject Member creation.

Main switches roles in the original conversation without creating a
Member or reserving a place. When taking on a declared role, Main MUST
record a brief, non-sensitive reason why delegation is unavailable.
Use `ROLE.md` and its Skill references as guidance. Main can choose
a different approach and skip steps such as reporting back to itself.
Publish what others need to act, verify or continue the work, including
any handoffs required by the Playbook. Main returns to Leader when the
task ends. No reason is required for that return.

The harness MUST make the role guidance available and enable only the
current role’s collaboration writers. Returning to Leader restores the
Leader’s tools. Coverage MUST NOT change other Members’ assignments or
bind future work to Main.

Authority rules, host permissions and independence requirements still apply.
Main MUST report any unmet requirement. It MUST NOT present a
self-check as independent verification or approve on a human’s behalf.

#### Execution defaults

The host MAY override only `harness` and `model`. Resolve each independently
at activation, using the host's explicit override for this role, then the
file. Members of a role share execution settings and keep distinct identities.
By default they inherit Main's harness and model. If the selected harness
differs from Main's and the model is unspecified, use the selected harness's
default model. For example, a
[steward](../playbooks/shipyard/roles/steward/ROLE.md) could use the following
defaults for routine delivery work.

```json
{
  "harness": "codex",
  "model": "fast-model"
}
```

If a backend only detects an unavailable model at launch, report the blocker
to the Leader. Never silently substitute a model or harness. The harness
MUST keep each Member's harness and model bindings for follow-ups, answers
and subscription wakeups throughout this activation, even if the Session changes.

## 2. Use a Playbook

### File overrides

A harness MAY support file overrides across configured roots. When enabled,
it MUST treat trusted `<root>/<name>/` directories with the same name as
layers of one Playbook. Search project roots from nearest to farthest,
then the user root. For example, a Git-aware harness can look for
`.agents/playbooks/` from the working directory up to the nearest directory
containing a `.git` file or directory, inclusive. Outside Git it can check
just the working directory before `~/.agents/playbooks/`.

- For each relative path, the first file wins in full. A layer MAY omit
  `PLAYBOOK.md`. The effective tree MUST contain it. The format defines no
  `extends` field. Text and JSON fields never merge. A blank authority file
  clears that level. Tool directories contribute all distinct file paths.
  All rules about absent files and defaults apply to the effective tree.
- Resolve local links relative to the referring file's logical path, then
  search all layers in the same order. A user role can read a project
  reference and vice versa. A Playbook directory may itself be a symlink.
  The harness MUST reject paths that escape their layer's resolved directory,
  including through internal symlinks.
- Apply all format and cross-reference checks to the effective tree alone,
  including role declarations, writers and subscriptions. An invalid winning
  file MUST block activation even if a lower layer has a valid copy.
  When reporting provenance, identify the layer and relative path without
  disclosing private filesystem paths or file contents.

### Discover and activate

1. The harness discovers `<name>/PLAYBOOK.md` under configured roots.
   It MUST list each name once with its effective description, without putting
   every role's instructions into the conversation. Discovery and activation
   MUST use the same priority order. The name alone selects the Playbook.
   Without file overrides, use one directory per Playbook.
2. Ordinary requests can stay with the current agent. A user can request a Playbook
   by name, or the harness MAY match a goal to a Playbook's `description`. Merely
   listing or discussing a Playbook MUST NOT activate it or create a Board.
3. On activation the current agent MUST join as Main in the Leader role.
   The harness MUST preserve the user's conversation and give Main the original
   request, relevant context, `PLAYBOOK.md` body and each listed role's identifier and
   description. The Leader handles the triggering request immediately.
   The user should see which Playbook is active.
4. Follow-up messages in that conversation MUST reach Main even during
   coverage, until the user leaves or switches Playbooks. A different conversation
   MUST NOT inherit this activation. Leaving or switching ends routing to the
   previous Team. Late results MUST stay associated with their original work.

### Work together

The Leader coordinates the work directly. For work that belongs to a
declared role, the Leader MUST delegate to a suitable Member whenever
possible, even for a simple task. [Coverage](#leader-coverage) is the
fallback when delegation is unavailable.

The Leader SHOULD reuse one Member per role by default and send related
follow-ups to the same Member. It MAY bring in
additional Members in that role only for independent work within the
Team and role limits. For each Member it starts, the Leader MUST choose
a stable, meaningful name and reuse it for follow-ups. Names MUST be
unique within the role. Within Shipyard, `developer@api` can address
`shipyard/developer/api` and `main` can address `shipyard/leader/main`.
When the Member name defaults to the role name, the local address
`developer` identifies `shipyard/developer/developer`. These addresses
resolve within the active Board.

For example, when comparing ten companies' financial reports, the Leader
can assign one researcher per company if capacity permits. It can name
them after the companies, such as `cedar` and `willow`. A question about
Cedar's revenue goes back to `cedar`, even if its Session has ended.

If a Board subscription starts the first Member in a role, the harness
MUST supply a stable identity the Leader can address for follow-ups.
When a declared role already has an assigned Member, a subscription
wakeup MUST use an existing recipient without creating another Member.
The harness determines how to address Members and select among multiple
eligible subscribers.

For direct assignments and subscription wakeups, the harness MUST provide
the role's instructions, the shared goal and the context needed to act.
Include the Leader's assignment or a reference to the triggering post.
Role instructions apply only while performing that role.

Within the same Main Session and Playbook, the harness MUST route a
follow-up to the same Member, even after an interruption or reactivation.
Session reuse is best effort. On each subsequent wakeup, the harness
SHOULD resume that Member’s original Session for this Main Session and
Playbook when possible. If the Member’s harness cannot resume a Session
by ID or cannot find it, it MAY start a new Session for the same Member.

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
2. **Bind tools.** The harness MUST bind reads and progress reports to the
   current activation and supply each role only its own declared collaboration
   tools, descriptions and instructions. The harness determines the author
   and current role from the binding and the collaboration topic from the tool.
   Check the activation on every operation, including listing,
   search and retrieval by ID. Native tools, MCP or equivalent adapters
   can provide these capabilities.
3. **Publish and read.** For both kinds of post, the harness MUST return a
   unique ID within the Board and preserve the full original content.
   Each post MUST include its ID, kind and publication time recorded by
   the harness. Posts and references MUST identify the specific Member
   and their role at publication, even after a role switch. Collaboration
   posts MUST include the bound topic. The harness MUST validate the
   payload against `input` before appending a collaboration post.
   Make the post readable before waking subscribers. Rejected writes MUST
   neither persist nor trigger wakeups. Board posts cannot grant approval
   for actions.
4. **Wake subscribers.** Role subscriptions take effect at activation,
   even before a Member joins a declared role. A new collaboration post wakes
   only exact topic subscribers, excluding the author in the publishing role.
   The harness MUST start or resume recipients, or queue the notice if busy,
   without requiring a Leader turn. Deliver each post at most once per recipient with the
   author, topic and a retrievable reference. Batching MUST preserve each
   reference. Report delivery failures to the Leader. Assignments and
   answers can still wake roles independently.
   Respect [Member limits](#counting-members). Keep existing recipients.
   For a role without an assigned Member, notify Main if Main is covering
   it or its limit is zero. If the remaining new subscribers cannot all
   fit, refer them together to Main without allocating
   scarce places by role order. Identify the affected roles and the limit in quota notices.
   A notice MUST NOT switch Main’s role.
5. **End routing.** Ending an activation MUST revoke its bindings and stop
   pending notifications. On reentry the harness MUST bind tools and
   subscriptions anew, with Main as Leader. Reopening Current and History
   MUST NOT replay assignments, questions or notifications, wake restored
   Members or restore permissions or approvals. Reads, writes and wakeups
   MUST stay within the active Board, even for the same Member on two Boards.

### Keep responsibility for the goal

While the Team is active, a Member result, failure or requested answer MUST
allow Main to act again even if its previous turn ended. A harness MUST
report delivery failures and any loss of execution context or history to
Main. Starting a new Session MUST NOT be reported as resuming the
original Session, even if the history carries over. Background execution
and recovery of execution context after a restart are optional.
A harness using a Board MUST still preserve Current and History.

Main maintains the user's goals and gives each Member the goal, constraints
and context needed to act. Main tracks progress, addresses blockers,
coordinates dependencies and resolves disagreements. It communicates
decisions to the Team and reports progress and results to the user.
Main brings the results together and checks the evidence against the
user's goals and the Playbook's acceptance criteria. It decides whether to
continue, request a decision, report a concrete blocker or deliver the outcome.
Ending a turn or a Member assignment alone never establishes
goal completion. The Playbook defines any review or acceptance process.

## 3. Check an implementation

| Scenario | Observable result |
| --- | --- |
| File overrides enabled. Only the user supplies Shipyard's `PLAYBOOK.md`. Two project roots supply `roles/verifier/ROLE.md`. | Shipyard appears once. Activation by name uses the nearer role and the user's tools. |
| File overrides enabled. A user role links to a project checklist. A project role links to a user checklist. | Both links resolve through the effective tree, including from a symlinked Playbook directory. An internal symlink outside its layer is rejected. |
| File overrides enabled. The project replaces a role's `config.json` with `{}` and leaves `authority/inform.md` blank. | The user's limit for that role and inform rules are cleared. Other authority files still apply. |
| File overrides enabled. A project tool replaces a malformed user tool at the same path. Another user tool has a different path. | Both effective tools load. A duplicate topic or a subscription left without a writer blocks activation. |
| File overrides enabled. A project `config.json` is malformed and the user copy is valid. | Activation fails and identifies the project file. The user copy is ignored. |
| A role links to a script in `scripts/`. | During discovery and activation, the harness does not run the script or register it as a Board tool. |
| A Playbook declares `main` or `leader` in `roles`. | Activation fails with the reserved role name. |
| A harness supporting multiple Members per role starts two architects and four developers without `maxMembers`. | All six are individually addressable. With a Board, the roster includes all six and Main. Separate Sessions are optional. |
| A role declares `maxMembers: 10` and a subscription. | On a new Board only Main is present, as Leader. A sequence of related assignments reuses one named Member. |
| Shipyard needs a one-line edit and can start a developer. | The Leader assigns the edit to a developer and stays in the Leader role. |
| The Team is full and the developer responsible for a fix is busy. | The Leader queues the follow-up for that developer or waits for them. Main does not cover the fix. |
| The only available backend fails at launch and Main covers the role. | Main records a brief, non-sensitive reason for coverage and returns to Leader without needing another reason. |
| The Leader splits independent company reports between researchers named `cedar` and `willow`. | A follow-up for `cedar` reaches only that researcher, even after a Session change. |
| A subscription is the first work for a role. | The harness supplies a Member identity. The Leader can address it directly and subsequent notices create no extra Member. |
| The Playbook or a role sets `maxMembers` to `-1`, `1.5`, `"1"` or `9007199254740992`. | Activation fails with the offending configuration path. |
| The Playbook's `config.json` contains `harness`, `model` or another unsupported field. | Activation fails with the Playbook configuration path. |
| A role has `maxMembers: 0` and an unavailable harness. | Activation succeeds. A direct request for a Member fails with guidance for the Leader to cover the role. No backend starts. |
| The Playbook sets `maxMembers: 0`. Main publishes as a developer to a topic both developer and verifier subscribe to. | The post names Main as developer. Main receives a notice for the verifier only. No role switch occurs. |
| The Playbook sets `maxMembers: 0`. Independent verification is required for a change Main made. | Main starts no other Members, reports that independent verification is missing and keeps the dependent action on hold. |
| Only the reviewer sets `maxMembers: 0`. A steward posts an MR notice. | The Leader receives a notice naming the reviewer role. Only the steward counts toward the Team limit. |
| The Playbook allows two Members besides Main and the architect role allows one. | One architect joins. A second architect is rejected. A developer can still join. The Team limit then blocks a reviewer. |
| Main covers the reviewer during a backend outage and returns to Leader. The backend recovers and a slot is available. | The next review notice starts a reviewer. If that Member later becomes unavailable, temporary coverage leaves its subscription intact. |
| One place remains. A post would wake an existing Member and start two others. | The existing Member receives the post. The Leader receives both missing roles in one notice and can decide how to use the remaining place. |
| With `maxMembers: 1` on the Playbook or role, the first Member's work is queued. The Leader requests a second Member while the first is queued, idle or faulted. | Each attempt reports the applicable limit. No extra work is queued, started or redirected. The original Member can still receive follow-ups after recovery in a new Session. |
| With `maxMembers: 1` on the Playbook or role, a subscription triggers the first assignment. On another new Board a direct assignment comes first. | In both orders, subscription notices reach the same Member on that Board. A direct request for a different Member fails. |
| A role sets `maxMembers: 2`. The host overrides its harness. | Two distinct Members can receive work on that harness. A third is rejected. Other roles have independent counts. |
| The user reopens the same Playbook in the same Main Session and clarifies a requirement. The second of two architects handled it and its Session can be resumed. | Only the second architect receives the follow-up and SHOULD continue in its original Session. |
| The Member’s harness cannot resume a Session by ID, or the original Session is missing. | The same Member receives the follow-up. A new Session is allowed. The harness does not report a new Session as a resumption of the original. |
| A remote agent supports neither separate contexts nor persistent Sessions. All required capabilities are available. | Activation succeeds and follow-ups reach the intended Member. |
| A Member loses execution context or history. | The harness reports the loss to the Leader. |
| A Member starts a new Session with the previous history intact. | The harness does not claim that the original Session resumed or that history was lost. |
| Two developers join without execution defaults. Main resumes the conversation and delegates new work to one developer. | Both inherit Main's harness and model. Only the addressed developer wakes. That developer SHOULD continue in the original Session if available. |
| Only the steward role selects a model. The host overrides only its harness. | Each steward uses that model on the selected harness. Other roles inherit Main's settings. |
| A role selects `"harness": "codex"` and the host can start Codex. | Codex uses a native subagent. A different host runs that role through its configured Codex integration. Main stays on the original host. |
| A role supplies `profile` or an empty `harness`. | Activation fails and identifies the role configuration. |
| A role that can start Members supplies a command or an unknown harness. | Activation fails and the original conversation continues. |
| Two architects join at different times. A developer reads Members. | The roster distinguishes both architects and shows each join time and last wakeup, if any. Reading leaves wakeup times unchanged. |
| Main covers the developer role, posts progress and returns to Leader. | The same roster entry shows each role in turn. A later reader sees Main, developer and the original time on the progress report. No subscriber wakes. |
| Two developers publish to the same topic. | A reader can tell which developer wrote each post, both from the original and from its reference. |
| Five goals are open under the default limit. The Leader attempts a sixth. | All five remain unchanged. Completing the second frees one place. Appending now preserves the other four entries and their timestamps. |
| While preparing a release, the Leader adds a compatibility check. | A Member joining later sees both goals in order, each with its own text and creation time. Adding a goal wakes nobody. |
| Exit Shipyard, switch away and back, or restart the harness. Reactivate in the original Main Session. | The same Board retains its roster, open goals, original post IDs and History. Main returns as Leader. Old bindings fail. No assignments, questions or notices replay. No Members wake automatically. No permissions or approvals are restored. |
| Change only the harness, Main Session ID or Playbook name. | Each combination has a separate Board. A post on one is invisible to the others and cannot wake their subscribers. |
| Two Main Sessions each assign `developer@api` in Shipyard. Both developer Sessions are resumable. | Both address `shipyard/developer/api`. Each wakeup SHOULD resume the developer Session for that Main Session. Membership, wakeup times, History and limits are independent on each Board. |
| In Shipyard, Main covers a developer and posts as that role. A reviewer lists, searches and reads the post. | History identifies `shipyard/leader/main` in the developer role and the reviewer’s operations on Messages. Reading leaves Current unchanged. |
| Reopen a Board at `maxMembers: 1` with one developer besides Main. | A follow-up reaches the original developer even with a new Session. A second Member is rejected. |
| Reenter at `maxGoals: 1` first with the open goal, then with a different goal. | The original goal keeps its timestamp. The harness reports the limit to Main and keeps the Board accessible. Main can explicitly complete the goal and add another. History retains both operations. |
| Ask which Playbooks can help with a brief. | The catalog is visible. No Playbook is activated. |
| Ask the agent to use briefing to compare two proposals. | The Leader starts on that request. The user need not repeat it. |
| The `authority/` directory is absent, the files are blank or no rule matches. | The harness applies its own policy without assigning a Playbook level. |
| A rule for publishing a report moves from `consult.md` to `inform.md`. | The specified recipient is notified. The Playbook no longer requires a reply before proceeding. |
| A Board event triggers an action covered by both `act.md` and `consult.md`. | The action waits for human approval. Other work continues. |
| A Member asks which budget applies. The user replies “Use the annual budget.” | The Leader routes the answer to that assignment. The Member continues without a second user prompt. |
| The Member finds conflicting totals. | The Leader can send a follow-up to the same Member and receives its revised finding. |
| An unrelated chat or a new Playbook is active when a late result arrives. | The result stays with the original assignment. |
| A requested Skill is missing. | The affected role sees the missing reference and can report a blocker or use an allowed alternative. |
| A listed role has no definition. | Activation fails with the missing path. The previous conversation remains usable. |
| A Member with no writers or subscriptions receives an assignment. | It can read all zones, find earlier progress and share its own progress. Main can read it. Nobody wakes and the Member gains no collaboration writer. |
| Two tools write the same topic or a subscription has no writer. | Activation fails with the topic and affected files. |
| The developer submits a change without `revision`. | The write fails without storing a post or waking anyone. |
| The reviewer checks an earlier clarification. | It can search by task and read the original post without having been woken when it was published. |
| Advisory review publishes `reviews.reported`. | Only the Leader receives the notice. The developer can inspect the report without interrupting its current task. |
| The harness cannot wake subscribers. | It can run briefing but rejects shipyard before taking over. |
| A developer posts `changes.ready` in shipyard. | Only the verifier wakes. The reviewer can still read the post. |
| The developer tries to publish `verification.passed`. | Publication fails and nobody wakes. |
| The steward reports an updated MR while the reviewer is busy. | The Leader receives the notice and the reviewer receives the new reference after its current work. |

See the [briefing template](../template/briefing/PLAYBOOK.md) and
[shipyard Playbook](../playbooks/shipyard/PLAYBOOK.md) for complete examples.
