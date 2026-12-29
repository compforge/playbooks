# Agent Playbooks Specification

**Draft 0.4** · [简体中文](agent-playbooks-spec.zh-CN.md)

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
a **Team**. The same Main Session can use several Playbooks at once.
Main leads each Team, and each Team receives messages independently.
The same Team can continue across activations.

**Delegation is the default.** The Leader
coordinates the work and assigns specialist tasks to Members as needed.
Roles can remain unfilled. Authority and independence requirements always apply.

The words **MUST**, **SHOULD** and **MAY** mark requirements,
recommendations and options for compatible implementations.

### Role, Member and Session

- A **Role** defines responsibilities, Skill references, optional watches
  and execution settings. **Leader** is implicit. The Playbook declares each
  additional role once.
- Each **Member** MUST keep one fixed role in a Team. Main MUST always
  serve as **Leader**, and only Main can hold that role.
  A harness MAY run multiple Members in the same declared role within
  the [Team and role limits](#counting-members).
- A **Session** can hold conversation history and working context.
  Members may have their own Sessions for work on the Team.

The harness MUST identify a Member globally by Playbook name, role name
and Member name. Main MUST keep the identity `<playbook>/leader/main`
in each Team. Teams track participation separately. Membership in one
Team grants no access to another Team's [Board](#board).

**Playbook Context** combines the Team's shared context with the parts
of each Member's context relevant to that Team. The Board holds the shared
part. The Main Session is also the Leader's Session. One clarification may
matter to several Teams. Session contents are not shared automatically.
No merged Session or separate Playbook Context ID is required.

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
spec: "0.4"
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

`PLAYBOOK.md` and `roles/<id>/ROLE.md` MUST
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
| `watch` | Both, optional | Distinct, nonempty, exact message topics that wake this role. Defaults to `[]`. |
| `skills` | Both, optional | List of distinct Skill names available for the role to request. |
| `spec` | Playbook, required | Use the string `"0.4"`. |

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
on behalf of the Team.
Silence, Board messages and Artifacts cannot authorize an action. Approval covers only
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

The Board is shared context for one harness, Main Session and Playbook.
Every Member MUST be able to read the roster, open goals and shared messages,
including messages addressed to other Members. Watches affect attention only.
The harness SHOULD let Members look up each role’s responsibilities and
watched topics on demand so they can decide whom to involve.

- **Members** identify participants by address and role. Main joins as Leader.
  The roster MAY show each Member’s latest self-reported progress.
- **Goals** are long-lived messages maintained by Main. Members MUST be able
  to read open goals in creation order. Adding or completing a goal wakes nobody.
- **Messages** carry content, a sender and optionally one or more receivers
  and a `topic`. The harness MUST bind the sender and role at publication, assign
  a stable reference and preserve the original content. A task label or reply
  reference can connect related messages. Requests, questions, answers and
  results all use the same channel.
- An **Artifact** is a mutable work product shared on one Board. Members
  MUST be able to discover, read and maintain Artifacts within their
  permissions. Creating or changing an Artifact MUST NOT publish a message
  or wake anyone.

Members SHOULD start with a short message and reuse existing resources.
They MAY share an Artifact when the material is lengthy, needs repeated
consultation or changes as the Team works. No message requires an Artifact.

Any kind of message MAY reference one or more Artifacts. Before publication
the harness MUST reject a message with an invalid reference, including a
reference to another Board’s Artifact. Rejection MUST NOT trigger delivery.
The harness MUST preserve the original message and its references unchanged.
Each reference MUST resolve to the Artifact’s current content on the same
Board. When a particular revision matters, identify it in the message.

For sustained work, Members SHOULD post progress on the Board when they
start and whenever their scope, work location or progress changes materially.
Each report SHOULD describe the current work, progress so far and any
relevant workspace or resource so readers can understand it on its own.
Reporting a location does not reserve it.

Describe what to share in the role instructions. No writer registration,
payload schema or shared topic catalog is required. For example, a developer
shares a candidate under `changes.ready`. A verifier declares
`watch: [changes.ready]` and describes how to check that candidate.
A topic grants no authority. Check the sender and evidence before acting.

On reentry the harness MUST restore this Board's goals, messages, Artifacts
and eligible identities. Reuse each Member Session where supported and available.
If a Session cannot be resumed, keep the identity, disclose the context
loss and use the Board to continue. Never replay prior actions automatically
or carry approvals across activations. Storage, tool names, indexing and
audit history are implementation choices.

### Skills and execution backends

Every Member can use general capabilities permitted by its own harness.
For example, a reviewer can inspect a diff using the harness’s built-in tools
and share findings on the Board. The `skills` list names relevant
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
| `harness` | Nonempty string naming the harness that runs Members in this role. The host resolves the name. `native` or the current host's name selects the host's default execution backend. |
| `models` | Nonempty array of distinct, nonblank model ID strings in preference order. |

Before activation, the harness MUST reject invalid Playbook or role configuration
and unknown fields. For roles that can start Members, it MUST also reject
unavailable harnesses. Only the host can define
commands, credentials, transports, permissions and workspace bindings.
A Playbook MUST NOT supply them through either file.

#### Counting Members

For every direct assignment and subscription wakeup, the harness MUST
enforce both applicable limits. Main MUST NOT count toward either limit.
Each other Member counts once toward the Team total
and once toward its role. Counts are per Board, independent of concurrency.
Returning Members MUST count on reentry, even before their first new
assignment.

- Declaring a role, subscription or limit MUST NOT start a Member or
  reserve a place. The first assignment to a Member MUST count immediately,
  even when the work is queued. Idle and faulted Members still count.
- Follow-ups, answers, recovery and Session changes MUST preserve the
  Member's identity. At capacity, posts requiring no new Members MUST still
  reach eligible recipients, queuing notices for busy Members.
- If a direct assignment would exceed a positive limit, the harness MUST reject
  it before queuing or starting work. It MUST tell the Leader which Team or
  role limit blocked the assignment and MUST NOT redirect it.

A limit of `0` prevents creating additional Members in that scope. The harness MUST
validate configuration syntax, skip backend availability checks for these
roles and reject Member creation.

#### Execution defaults

The host MAY override only `harness` and `models`. Resolve each independently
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
  "models": ["fast-model", "general-model"]
}
```

A host override of `models` MUST replace the whole list. On first use, the
harness MUST select the first available candidate in the configured order.
For follow-ups, answers and subscription wakeups, it SHOULD reuse that
Member's last successful candidate while available, then fall back to the
configured order. Members of the same role make independent selections.

If no candidate is available, the harness MUST report the blocker to the
Leader. It MUST NOT switch harnesses or select a model outside the list.
It MAY try another candidate only before submitting work. It MUST NOT
replay submitted work to switch models.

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
  clears that level.
  All rules about absent files and defaults apply to the effective tree.
- Resolve local links relative to the referring file's logical path, then
  search all layers in the same order. A user role can read a project
  reference and vice versa. A Playbook directory may itself be a symlink.
  The harness MUST reject paths that escape their layer's resolved directory,
  including through internal symlinks.
- Apply all format and cross-reference checks to the effective tree alone,
  including role declarations and watches. An invalid winning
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
   The user should see which Playbook joined the conversation.
4. Follow-up requests in that conversation MUST reach Main. A different
   conversation MUST NOT inherit this activation. Using another Playbook
   MUST NOT interrupt routing for the first Team. Leaving a Team ends routing
   only for that Team. Late results MUST stay with their original Team and task.

### Work together

In **event-driven choreography**, a Playbook describes each role’s
responsibilities and the message topics it watches. The workflow emerges
at runtime as Members decide how to respond to messages based on the
current goal and the shared context on the Board.

When a declared role fits and delegation is possible, the Leader SHOULD
focus on coordination and assign the work by address. Reuse the same Member
for related work when possible. If that Member is busy, queue a follow-up
or wait for them.

If no declared role fits or delegation is impossible, for example because
of a Member limit or backend failure, Main MUST handle the task directly
within its capabilities and authority. A missing role alone MUST NOT be
grounds for refusal. Main still posts as Leader and follows the Playbook’s
handoff requirements. This MUST NOT change other assignments or future routing.

Authority rules, host permissions and independent checks still apply.
Main MUST report unmet requirements and hold any action that depends on
them. Main MUST NOT present a self-check as independent verification or
approve on a human’s behalf.

The harness MUST give each Member its role instructions. Members read the
goals, roster and original messages on the Board as needed, ask each other questions
and share answers, results and evidence there. The harness delivers messages.

1. **Direct.** A message MUST notify its explicit receivers even when they
   have no watches. A directed message needs no topic.
2. **Watch.** A role can opt into exact matches on `msg.topic`. The harness
   MUST route a match to an appropriate Member of that role, respecting
   identity, task ownership and capacity. If staffing fails, alert Main.
   Do not require the author to specify a scheduling policy.
3. **Heartbeat.** The harness MAY prompt a Member to check for missed
   work. Timing, eligibility and retry policy belong to the runtime.

Make messages readable before notification. Combine Direct and Watch,
exclude the sender and notify each selected Member once per message.
A progress update without receivers or a matching topic stays quiet.
Members can act on complete messages as delivered and consult the Board
for missing context. They decide what to do, share results and return to idle.
The harness MUST retain new messages or their references until busy
Members can process them. Reading shared context MUST NOT claim another
Member's work. On exit revoke access and stop routing for that Team only.
If a required watch cannot be supported, reject activation before taking
over the conversation.

### Keep responsibility for the goal

Main can continue independent work. When only required feedback remains,
Main can wait for updates or let a host that supports wakeups notify it
when work progresses. The harness MUST let Main retrieve relevant results,
failures and requested answers and act on them. They MUST remain accessible
after Main's turn ends. The harness MUST report delivery failures and
any loss of execution context or history to Main. Starting a new Session MUST NOT be reported as resuming the
original Session, even if the history carries over. Background execution
and recovery of execution context after a restart are optional.
The shared Board MUST remain available on reentry.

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
| File overrides enabled. Only the user supplies Shipyard's `PLAYBOOK.md`. Two project roots supply `roles/verifier/ROLE.md`. | Shipyard appears once. Activation by name uses the nearer role and the user's Playbook definition. |
| File overrides enabled. A user role links to a project checklist. A project role links to a user checklist. | Both links resolve through the effective tree, including from a symlinked Playbook directory. An internal symlink outside its layer is rejected. |
| File overrides enabled. The project replaces a role's `config.json` with `{}` and leaves `authority/inform.md` blank. | The user's limit for that role and inform rules are cleared. Other authority files still apply. |
| File overrides enabled. A project `config.json` is malformed and the user copy is valid. | Activation fails and identifies the project file. The user copy is ignored. |
| A role links to a script in `scripts/`. | During discovery and activation, the harness does not run the script or register it as a Board tool. |
| A Playbook declares `main` or `leader` in `roles`. | Activation fails with the reserved role name. |
| A harness supporting multiple Members per role starts two architects and four developers without `maxMembers`. | All six are individually addressable. The roster includes all six and Main. Separate Sessions are optional. |
| A role declares `maxMembers: 10` and a subscription. | On a new Board only Main is present, as Leader. A sequence of related assignments reuses one named Member. |
| Shipyard needs a one-line edit and can start a developer. | The Leader assigns the edit to a developer and stays in the Leader role. |
| The Team is full and the developer responsible for a fix is busy. | The Leader queues the follow-up for that developer or waits for them. |
| The only backend for an investigation fails at launch. | Main investigates directly and shares the evidence as Leader. Other assignments and subscriptions stay unchanged. |
| With Shipyard active, the user asks for a standalone image. Main can generate it and no declared role fits. | Main generates the image directly as Leader. |
| The Leader splits independent company reports between researchers named `cedar` and `willow`. | A follow-up for `cedar` reaches only that researcher, even after a Session change. |
| A subscription is the first work for a role. | The harness supplies a Member identity. The Leader can address it directly and subsequent notices create no extra Member. |
| The Playbook or a role sets `maxMembers` to `-1`, `1.5`, `"1"` or `9007199254740992`. | Activation fails with the offending configuration path. |
| The Playbook's `config.json` contains `harness`, `models` or another unsupported field. | Activation fails with the Playbook configuration path. |
| A role has `maxMembers: 0` and an unavailable harness. | Activation succeeds. A direct request to create a Member in that role fails. No backend starts. |
| The Playbook sets `maxMembers: 0`. Main posts to a topic watched by developer and verifier. | The post identifies Main as Leader. Main learns that neither role could be staffed. |
| Shipyard needs an edit. The developer role has `maxMembers: 0` and a verifier is available. | Main makes the edit and sends the exact candidate directly to the verifier. Commit and push still require an independent pass. |
| The Playbook sets `maxMembers: 0`. Independent verification is required for a change Main made. | Main starts no other Members, reports that independent verification is missing and keeps the dependent action on hold. |
| Only the reviewer sets `maxMembers: 0`. A steward posts an MR notice. | The Leader receives a notice naming the reviewer role. Only the steward counts toward the Team limit. |
| The Playbook allows two Members besides Main and the architect role allows one. | One architect joins. A second architect is rejected. A developer can still join. The Team limit then blocks a reviewer. |
| Main inspects a patch while reviewers are unavailable. A reviewer can now join. | The next review notice goes to a reviewer. Main’s inspection does not satisfy a required independent review. |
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
| A steward lists `["a", "b", "c"]`. The host overrides only `harness`. The selected harness offers c and b. | The first selection is b. Other roles inherit Main's settings. |
| The host overrides `models` with `["d"]`. Only models in the original list are available. | Report the blocker without submitting work. |
| A role supplies `model`, an empty `models` array, a blank ID or a duplicate ID. | Activation fails and identifies the role configuration. |
| Two Members share `["a", "b"]`. One last succeeded with b. Both candidates are available when the other Member starts. | The first SHOULD continue with b. The new Member selects a. |
| The connection drops after work was submitted. | Do not replay the work on the next candidate. |
| A role selects `"harness": "codex"` and the host can start Codex. | On Codex the role runs on the host's default backend. A different host runs that role through its configured Codex integration. Main stays on the original host. |
| A role supplies `profile` or an empty `harness`. | Activation fails and identifies the role configuration. |
| A role that can start Members supplies a command or an unknown harness. | Activation fails and the original conversation continues. |
| The verifier role watches `changes.ready` and has no assigned Member. A developer looks up who can verify a patch. | The developer SHOULD be able to find the verifier’s responsibilities and watched topics. The lookup alone starts no Member and reserves no slot. |
| Two architects join at different times. A developer reads Members. | The roster distinguishes both architects and shows each join time and last wakeup, if any. Reading leaves wakeup times unchanged. |
| Main edits a patch directly and posts progress without receivers or a matching topic. | Readers can identify Main as Leader from the sender and roster. The post retains its original time. No subscriber wakes. |
| Two Members report progress on the same task in different workspaces. One moves and posts an updated report. The reports have no receivers and match no watches. | All three reports remain readable. Nobody wakes. If the roster shows progress, only the Member who moved has a new report. |
| Members complete an assignment with short messages and links to existing resources. | No Artifact is required or created automatically. |
| A Member asks a question referencing a list of date boundary cases. Another Member adds a case and replies with a reference to the same Artifact. | Only the messages notify recipients. Both keep their original text and references. Following either reference shows the added case. |
| A progress report references two Artifacts but has no receivers or matching watch. | Readers can discover both Artifacts on the Board and follow both references. Nobody wakes. |
| A directed post on a watched topic references one local Artifact and one from another Board. | The whole post is rejected. No message appears and no recipient or subscriber wakes. |
| Two developers publish with the same topic. | A reader can tell which developer wrote each post, both from the original and from its reference. |
| Five goals are open under the default limit. The Leader attempts a sixth. | All five remain unchanged. Completing the second frees one place. Appending now preserves the other four entries and their timestamps. |
| While preparing a release, the Leader adds a compatibility check. | A Member joining later sees both goals in order, each with its own text and creation time. Adding a goal wakes nobody. |
| Exit Shipyard or restart the harness. Reactivate in the original Main Session. | The same Board retains its roster, open goals, Artifacts, original messages and their IDs. Main remains Leader. The old activation grants no access. No assignments, questions or notices replay. No Members wake automatically. No permissions or approvals are restored. |
| Change only the harness, Main Session ID or Playbook name. | Each combination has a separate Board. An Artifact on one Board is invisible to the others. A post on one is invisible to the others and cannot wake their subscribers. |
| Two Main Sessions each assign `developer@api` in Shipyard. Both developer Sessions are resumable. | Both address `shipyard/developer/api`. Each wakeup SHOULD resume the developer Session for that Main Session. Membership, wakeup times, messages and limits are independent on each Board. |
| Reopen a Board at `maxMembers: 1` with one developer besides Main. | A follow-up reaches the original developer even with a new Session. A second Member is rejected. |
| Reenter at `maxGoals: 1` first with the open goal, then with a different goal. | The original goal keeps its timestamp. The harness reports the limit to Main and keeps the Board accessible. Main can explicitly complete the goal and add another. |
| Ask which Playbooks can help with a brief. | The catalog is visible. No Playbook is activated. |
| Ask the agent to use briefing to compare two proposals. | The Leader starts on that request. The user need not repeat it. |
| The `authority/` directory is absent, the files are blank or no rule matches. | The harness applies its own policy without assigning a Playbook level. |
| A rule for publishing a report moves from `consult.md` to `inform.md`. | The specified recipient is notified. The Playbook no longer requires a reply before proceeding. |
| A Board event triggers an action covered by both `act.md` and `consult.md`. | The action waits for human approval. Other work continues. |
| A Member asks which budget applies. The user replies “Use the annual budget.” | The Leader routes the answer to that assignment. The Member continues without a second user prompt. |
| The Member finds conflicting totals. | The Leader can send a follow-up to the same Member and receives its revised finding. |
| Main uses Shipyard and Briefing in the same Main Session. A verification result arrives while Main works on the brief. | Main can continue leading both Teams. The result stays with the original Shipyard assignment. Briefing Members do not automatically receive it. |
| The user clarifies a constraint to Main. Main shares it with just one Team. | Only that Team's Board shows the clarification. Neither Team gains access to the full Main Session. |
| Main waits for required verification or the host can wake Main when it arrives. | Main can retrieve the result and decide what to do next. A wait can end or a Team can go idle with the goal still unmet. |
| A requested Skill is missing. | The affected role sees the missing reference and can report a blocker or use an allowed alternative. |
| A listed role has no definition. | Activation fails with the missing path. The previous conversation remains usable. |
| A researcher with no watches receives a question. | Direct wakes the researcher. Others can read the question. |
| A receiver also watches the exact topic. | One notification, including a reference to the original. A prefix alone does not match. |
| Two messages arrive during work. | Both messages or their references survive until the Member can process them. The Member can finish and return to idle. |
| A heartbeat prompts a check after work has finished. | The Member can return to idle without repeating the action. |
| A developer sends `verification.passed`. | The sender remains identifiable. The topic alone cannot satisfy independent verification. |
| A role watches a topic without a declared publisher. | Activation succeeds. Duplicate or blank watch entries fail. |
