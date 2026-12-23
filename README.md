[English](README.md) · [简体中文](README.zh-CN.md)

# Agent Playbooks

**Delegate a goal, not a sequence of prompts.**

The Playbook Spec helps an agent keep working toward a goal until the job is done.
We measure progress by how often you still have to step in just to keep
the work moving. You might need to decide which time zone to use for
existing customers’ exports. After you answer, how often do you still
have to say “go on”, relay a result or remind the agent to check its work?

A **Playbook** captures how to bring one kind of work to completion.
It describes what counts as done, which roles can help, what an agent
can decide on its own, when to inform you and when to wait for your approval.
The agent you’re talking to owns the outcome and delegates specialist
work by default.

## From Skills to Playbooks

**A Skill captures how an individual does a job. A Playbook captures how a team works together.**

The Playbook Spec gives teams a structured way to capture and reuse what
they learn about organizing work. A Skill can teach an agent how to review
a patch. A Playbook can describe how a team organizes the review, fixes
the problem and verifies the result.

**Agent = Model × Harness × Context**

The Model reasons about the task. The Harness provides tools and an
execution environment. Context tells the agent what to do, which
constraints apply and how far the work has progressed. A Session helps the agent build
and carry that context forward. For example, a reviewer traces a call and
reproduces a bug. Returning to the same Session lets the reviewer
repeat those steps to check whether the next patch fixes the bug.

**Playbook = N × Agent + Division of labor + Collaboration**

A Playbook can take work that one agent would handle in a single
session and divide it among several Members by role. N counts the Members
taking part, including the Leader. Several Members can share a role.

- **Division of labor** defines each role’s responsibilities and decision
  authority. For example, [Shipyard](playbooks/shipyard/PLAYBOOK.md)
  specifies which changes need independent review and who reviews them.
- **Collaboration** defines how Members hand off work, share evidence and
  check results. The reviewer gives the developer the steps to reproduce
  the bug and checks the fix when the patch changes.

The **Main Session** is your conversation with the Leader about what you
want delivered. You can clarify requirements, ask for a fix or pursue
several goals at once. The Leader keeps everyone aligned on the goals and
constraints. Even if you reopen Shipyard in that Main Session, the Leader
sends follow-ups to the same Member, who returns to the original Session
whenever possible. The Board gives the team shared context by
recording goals, progress and decisions.

The Leader checks the combined results against your latest requirements.
Suppose the verifier confirms that a date filter works, but the reviewer
finds that older clients can no longer export data without supplying dates.
Both findings hold. The change still breaks compatibility. The agent can
arrange a fix and another check without asking you to relay messages.

**Dividing the work also lets a team choose models by role.** A Leader
needs to understand your intent, coordinate the work and judge whether
the evidence supports delivery. Just as a team lead need not be the
strongest engineer, the Leader need not use the most capable model.
For a compiler migration, for example, a model with strong technical
reasoning can handle the architecture work while a model suited to
coordination leads the team and remains accountable for delivery.

## Who drives the work?

The Members working together in one Main Session under one Playbook
form a **Team**. Activating the Playbook enables communication and tools
for that work. The same delivery and authority rules apply when a single
Member handles the work alone.

- A **Role** defines responsibilities, Skills, optional watches and execution settings.
- A **Member** is an agent working in a role. A name like
  `shipyard/developer/api` identifies the same Member across Boards.
- The **Main Member** (Main) is the agent you’re talking to. Main owns the
  goal and delivery, brings in other Members and consults you on decisions
  that need your input. Only Main can be **Leader**, its default role.
- A **Session** can hold conversation history and working context.
  When a Member wakes again under the same Main Session and Playbook,
  reusing that Member’s original Session is best effort. If the Member’s harness
  can’t resume a Session by ID or can’t find it, the same Member
  can continue in a new one.
- The **Board** keeps the shared record for one Playbook in one Main Session
  on a given harness.
- The **Harness** starts Members and delivers messages.
  Each Member can use the Skills and built-in tools its harness provides.

Declaring a role doesn’t start a Member. The Leader usually reuses one
Member per role. When API and UI changes can proceed independently, it
can bring in two developers named `api` and `ui` and send follow-ups
to each by name.

In Shipyard, even a one-line edit goes to a developer. If that developer
is busy, the Leader can queue a follow-up. Main [covers a role](spec/agent-playbooks-spec.md#leader-coverage)
only when delegation is unavailable. Self-checks cannot satisfy independent review.

[Shipyard’s configuration](playbooks/shipyard/config.json) allows up to ten
Members besides Main. You can also [limit Members per role](spec/agent-playbooks-spec.md#counting-members)
and [choose a harness and model](spec/agent-playbooks-spec.md#role-configuration).

## What’s on the Board?

Return to Shipyard in the same Main Session and you can still read the
team’s earlier work, even after exiting, switching Playbooks or restarting
the harness.
A different Main Session or Playbook has its own [Board](spec/agent-playbooks-spec.md#board).
Reopening a Board does not replay pending work or restore permissions
or approvals.

Each member works at its own pace toward a shared outcome. The developer
can finish a patch and go idle while the verifier checks it. The Leader
checks the combined evidence before declaring the goal complete.

The Board is shared context. Members can read the roster, open goals and
all messages, including those addressed to someone else. Main maintains
the goals. Each member shares what others need to continue.

In Shipyard a developer can ask the architect a technical question via
`designs.requested` or request logs from the steward via `support.requested`.
The specialist replies directly using `replyTo`. The Leader handles unresolved
scope and authorization decisions.

Address a member to request their attention. A role can also declare
`watch: [changes.ready]` to react when `msg.topic` matches. Either
route works on its own. Overlap yields one notification. Members check
current evidence and return to idle after working. The harness handles
scheduling and heartbeat reminders.

## Try the format

These examples use the [0.4 draft](spec/agent-playbooks-spec.md).
[Teamwork](https://github.com/compforge/teamwork) provides the coordination
mechanisms for running Playbooks in a harness. Check that your harness
supports `PLAYBOOK.md`, `ROLE.md`, the Board and collaboration tools.
For work that needs only assignments and answers, see the
[briefing template](template/briefing/PLAYBOOK.md).

Copy [the entire shipyard directory](playbooks/shipyard) to
`.agents/playbooks/shipyard/` in a project. Then ask the agent to use it.

> Use shipyard to add a date filter to CSV exports. Keep existing
> clients working and prepare a PR.

The Leader can ask a developer to trace the query while a verifier prepares
boundary cases. If the time zone is ambiguous, the Leader asks you. Reply
“Use the account time zone” and the Leader [records your clarification](playbooks/shipyard/PLAYBOOK.md).
The verifier can check your exact wording when testing the midnight boundary.

When the developer [submits the patch](playbooks/shipyard/roles/developer/ROLE.md),
the [verifier](playbooks/shipyard/roles/verifier/ROLE.md) checks it before
commit or push. If midnight records are missing, the verifier sends the
developer steps to reproduce the bug. The developer fixes the patch and submits it again.

With a verified patch and your authorization, the Leader
[asks](playbooks/shipyard/PLAYBOOK.md) the
[steward](playbooks/shipyard/roles/steward/ROLE.md) to open the PR.
You get the link while the [reviewer](playbooks/shipyard/roles/reviewer/ROLE.md)
assesses risk and decides whether to inspect the diff directly, use automated review (CCR) or
skip a low-risk advisory review. The [report](playbooks/shipyard/roles/reviewer/ROLE.md)
explains that decision and any gaps. Required review gates still apply.

### Customize Shipyard for one project

If your harness supports [file overrides](spec/agent-playbooks-spec.md#file-overrides),
keep a complete Shipyard in `~/.agents/playbooks/shipyard/`. In a trusted
project, copy just the [verifier role](playbooks/shipyard/roles/verifier/ROLE.md)
to `.agents/playbooks/shipyard/roles/verifier/ROLE.md`. Keep its header and
add a check to the body, such as “Run `make test-exports` before reporting
a pass.” Ask for `shipyard` as usual. The project supplies the entire role
file. The [API checklist](playbooks/shipyard/references/verifiers/api-compatibility.md)
and `PLAYBOOK.md` still come from your user directory.

## Author a Playbook

Think of a project you recently finished. What counted as done, who
checked the result and which decisions needed your approval?

Copy the [briefing template](template/briefing) for a simple example of
delegation and follow-up. See the [specification](spec/agent-playbooks-spec.md#1-write-a-playbook)
for the file format and how to describe [decision authority](spec/agent-playbooks-spec.md#authority).
Shipyard shows how to include practical guidance on
[when to escalate](playbooks/shipyard/references/escalation.md) and
[how to verify compatibility](playbooks/shipyard/references/verifiers/api-compatibility.md).
