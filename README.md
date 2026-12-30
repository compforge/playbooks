[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Playbooks

**With a Playbook, you talk to one agent and a whole team sees the work through.**
You can step in whenever you want to add a requirement or change direction.
The team coordinates the work and handles the handoffs.

Say the team is adding a date filter to CSV exports. Halfway through, you add “Use the account time zone” in the same conversation.
The developer uses it to calculate the date range, and the verifier checks that the export includes records from midnight in that time zone.

A **Playbook** captures what counts as done, who does what, how Members collaborate
and which decisions require your approval. The agent you talk to owns the outcome
and brings decisions back to you when needed.

[Try Shipyard](#try-shipyard) · [Write your own Playbook](#write-your-own-playbook) · [Read the spec](spec/agent-playbooks-spec.md)

## From Skills to Playbooks

**A Skill captures how an individual does a job. A Playbook captures how a team works together.**
The Playbook Spec gives teams a structured way to capture and reuse what they learn about organizing work.

**Agent = Model × Harness × Context**

The model reasons about the task. The harness provides tools and an execution environment.
Context tells the agent the goal, constraints and progress so far. A Session helps the agent
build and carry that context forward.

**Playbook = N × Role + Division of labor + Collaboration**

N counts roles, including the Leader, and several Members can share a role.
The division of labor defines what each role owns. Collaboration agreements describe
what progress to report, whom to notify and when. See [three principles of collaboration](docs/collaboration.md#三条协作原则) (in Chinese).

- **Move the work to the data.** Favor the Member who already has the relevant context, work in progress and access to the resources.
- **Take problems to whoever can solve them.** When stuck, contact the Member with the right expertise or authority directly.
- **What isn’t prohibited is allowed.** Within their assignment and authority, Members choose how to work. Tools check restrictions silently. When they block an action, they explain why and suggest a way forward.

Teams can also [choose models by role](docs/organization.md) (in Chinese).
The Leader coordinates the work and judges whether the evidence supports delivery.
The team can reserve a stronger reasoning model for tasks such as architecture design.

## How a team works

The **Main Session** is your conversation with the Main Member about what you want delivered.
Main always serves as **Leader** and delegates specialist work as needed.
Members working together under one Playbook in that Main Session form a Team.
They can work in their own Sessions and share goals, messages and evidence through a **Board**.
The Board and the parts of each Member’s context relevant to this team form its [Playbook Context](docs/context.md) (in Chinese).
One Leader can lead several teams in the same Main Session. Each team has its own Board.

```mermaid
flowchart TB
    User[User] <--> Main[Main · Leader]
    Main <--> Board[(Board · Shared context)]
    Board <--> A[Architect]
    Board <--> D[Developer]
    Board <--> V[Verifier]
    Board <--> S[Steward]
    Board <--> O[Operator]
    Board <--> R[Reviewer]
```

Members can address a colleague by name (Direct) or post a message for the harness
to route to subscribers (Watch). The harness can also remind Members to check for missed
work (Heartbeat). **The workflow emerges at runtime** as Members decide what to do next
based on the goal and the evidence available.

An existing patch can go straight to a verifier. When a change needs implementation,
the developer can go idle after submitting a patch while the verifier checks it.
Either can consult the architect directly about a technical trade-off.

Most handoffs take a short message and a link to existing evidence.
For material the team consults or revises often, such as a growing list of date boundary cases,
Members can share an **Artifact** on their [Board](spec/agent-playbooks-spec.md#board).
Even an older message points to the current list. Editing it alone wakes nobody.

Reopen the same Playbook in the same harness and Main Session to consult the existing Board.
The harness tries to resume each Member’s Session. Reopening the Board never replays
pending work or restores previous approvals.

## Try Shipyard

[Shipyard](playbooks/shipyard/PLAYBOOK.md) is a Playbook for software delivery.
[Install Teamwork](https://github.com/compforge/teamwork) for a supported host.
Copy [the entire Shipyard directory](playbooks/shipyard) to `.agents/playbooks/shipyard/`
in a trusted project and ask the agent to use it.

> Use shipyard to add a date filter to CSV exports. Keep existing clients working.

In projects that use PRs or MRs, Shipyard [delivers one by default](playbooks/shipyard/authority/inform.md)
when you ask for an implementation. You can limit the work to a local patch.
Requests for analysis or review alone never publish changes.

1. **Clarify the request.** If the project leaves the time zone open, the Leader asks you
   and records “Use the account time zone” on the Board.
2. **Implement and verify.** The [developer](playbooks/shipyard/roles/developer/ROLE.md) posts
   `changes.ready`. The [verifier](playbooks/shipyard/roles/verifier/ROLE.md) watches that topic
   and checks the midnight boundary and older clients. If midnight records are missing,
   the verifier sends reproduction steps to the developer and checks the revised patch.
3. **Deliver.** Once the patch passes independent verification and any required blocking review,
   the Leader asks the [steward](playbooks/shipyard/roles/steward/ROLE.md) to commit and push as needed
   and open or update the PR. With a clear target and the required permissions, Shipyard proceeds
   without asking again. You get the link, target branch, head revision and pending checks.
   The team tracks those checks and leaves merging to you.
4. **Follow up.** The [reviewer](playbooks/shipyard/roles/reviewer/ROLE.md) decides how much
   advisory review the risk warrants and reports findings and gaps. Fixes from that review
   wait for your explicit request.

Roles can share a **capability** and have different **responsibilities**.
A developer with access can inspect Pod logs to test a hypothesis about the filter.
The [operator](playbooks/shipyard/roles/operator/ROLE.md) can use the same logs
to investigate service health. Deployments require a separate, authorized
request from the Leader and independent verification after rollout.

When several developers contribute to one patch, each selects a checkout and
posts `changes.contributed`. The [architect](playbooks/shipyard/roles/architect/ROLE.md)
integrates their changes and submits one candidate to the verifier. See
[collaboration (Chinese)](docs/collaboration.md#多人交付同一个补丁).

To customize checks for one project, use [file overrides](spec/agent-playbooks-spec.md#file-overrides)
if your harness supports them. Keep the complete Shipyard in `~/.agents/playbooks/shipyard/`.
Copy the verifier role to `.agents/playbooks/shipyard/roles/verifier/ROLE.md` in the project.
Keep the header and add a requirement to the body, such as “Run `make test-exports` before reporting a pass.”

## Write your own Playbook

Think of a recent delivery. What counted as done? Who could make each decision?
What did each person need to share? Copy the [briefing template](template/briefing)
and start with two files.

- [PLAYBOOK.md](template/briefing/PLAYBOOK.md) describes when to use the Playbook,
  what to deliver and what the Leader owns. It lists the available roles.
- [roles/researcher/ROLE.md](template/briefing/roles/researcher/ROLE.md) describes which facts
  the researcher checks, whom to ask for help and how to report evidence.

Add [Skills and watches](spec/agent-playbooks-spec.md#file-format),
[decision authority](spec/agent-playbooks-spec.md#authority) and
[role configuration](spec/agent-playbooks-spec.md#role-configuration) as needed.
Shipyard shows how to document [when to ask the user](playbooks/shipyard/references/escalation.md)
and [how to check API compatibility](playbooks/shipyard/references/verifiers/api-compatibility.md).

## Specification and implementation

The [Playbook Spec 0.4 draft](spec/agent-playbooks-spec.md) defines the file format,
collaboration rules and conformance scenarios. [Teamwork](https://github.com/compforge/teamwork)
implements discovery, scheduling and message delivery for supported hosts.

| Design notes (in Chinese) | Question |
| --- | --- |
| [From Agent to Playbook](docs/organization.md) | When should you split roles and choose different models? |
| [Sessions and shared context](docs/context.md) | How do Members stay aligned on goals and evidence across Sessions? |
| [Event-driven choreography](docs/collaboration.md) | How do messages drive the work, and when does the Leader intervene? |
