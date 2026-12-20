# Workflow and modes

[Back to the README](../README.md) · [Installation](installation.md)

Briefback installs as one skill. Describe your task in ordinary language. The
agent follows this workflow for work larger than a quick fix:

```text
Research → Grill → Plan → Execute → Review → Verify → Deliver
```

A quick fix takes the short path with targeted checks. A request for research
only, discussion only, or a plan only ends at the requested outcome.

## Modes

| Mode | What it does | Optional command |
| --- | --- | --- |
| [Research](../skills/briefback/references/research.md) | Saves evidence and open questions for this chat or the next | `/briefback research` |
| [Grill](../skills/briefback/references/grill.md) | Settles open decisions under the host's question and execution rules | `/briefback grill` |
| [Plan](../skills/briefback/references/plan.md) | Records stages, checks, dependencies, and any linked tasks | `/briefback plan` |
| [TDD](../skills/briefback/references/tdd.md) | Develops a test-first slice during Execute | `/briefback tdd` |
| [Review](../skills/briefback/references/review.md) | Reviews a stage and routes or fixes confirmed findings according to the assignment | `/briefback review` |
| [Handoff](../skills/briefback/references/handoff.md) | Saves the context needed to continue in another chat | `/briefback handoff` |
| [Document](../skills/briefback/references/document.md) | Turns research, a plan, or a shipped change into a durable project page | `/briefback document` |

“Research how authentication works,” “Discuss the rollout with me,” and
“Plan the migration only” are examples of scoped requests. Execute, Verify, and
Deliver are workflow phases. TDD is an execution mode. Handoff and Document
support the workflow when you need them.

## 1. Research

Check current behavior, source, constraints, and how you can verify the result
before picking an approach or dividing the work. Reuse findings that still
apply. Investigate the gaps that could change an implementation decision. The
agent can give independent questions to research workers in parallel when
the host supports subagents or child chats.

Save findings, source links, and open questions under
`.briefback/<feature>/research/`. Use the index as the starting point when
another chat takes over. Check existing domain map pages against current code.

## 2. Grill

In interactive Grill, the agent brings significant open decisions to you with
recommendations based on the research. Each round covers decisions ready to
make. With user questions disabled in autonomous mode, the orchestrator makes
decisions within the agreed scope and can ask an advisor to challenge its
options or assumptions if the host supports one.

The agent records decisions and assumptions in **Settled** and carries them
into the plan when one is needed. Explicit confirmation requirements apply in
either mode. Permission to proceed after Grill follows the request and host
rules.

## 3. Plan

Save a plan for multi-stage work using a durable host plan artifact or
`.briefback/<feature>/plan.md`. Each stage names an observable outcome, a check,
and its real prerequisites. Compact work can proceed from Settled when
durable coordination is unnecessary.

When a tracker is available and its use is authorized, reuse or create a
feature or epic and one child task for each planned stage. Put the feature
and stage keys in the plan. Link tasks back to the plan, relevant research,
and specs. If the host supports chat links, link the tree to the coordinating
chat and each stage to its working chat. Keep links and dependencies in sync
when the plan changes.

## 4. Execute

The orchestrator selects ready stages, settles shared contracts, and gives
substantial stages to workers when delegation is available. Each brief
specifies the outcome, relevant decisions, owned files, and checks. Compatible
independent stages can run together. The orchestrator can handle small changes
and integration fixes directly.

## 5. Review

An independent reviewer checks delegated stages and reports findings. The
orchestrator returns valid findings to the same worker, including after a
pause, and tracks their resolution. A standalone review can make in-scope
fixes when authorized.

## 6. Verify

The orchestrator integrates the changes and verifies the complete result
against the agreed criteria. Reuse applicable stage evidence and rerun checks
affected by changes. Keep task progress, dependencies, ownership, and check
results current as stages become ready or need more work.

To resume, open the plan, linked research and tasks, and the latest handoff
if there is one. Recover settled decisions, who owns active work, and which
checks still apply. Continue with a ready stage inside the authorized scope.

## 7. Deliver

After verification, follow the project and host rules for delivery, such as
leaving changes in the checkout or opening a pull request. Record the outcome,
delivery links, significant checks, and material gaps with the plan and tasks
when present.

## Example

For a customer CSV export that spans the API and list UI:

1. **Research.** Trace filters, pagination, visible columns, and permissions.
   Record the existing list tests and where export checks can run.
2. **Grill.** Settle that the export includes all filtered rows and visible
   columns under the existing list permission. Record the expected row limit.
3. **Plan.** Define a shared CSV request contract, then plan API and UI stages
   that both depend on it. The API stage checks filtered rows and permissions.
   The UI stage checks that the request uses the active filters and columns.
   In Clowdy, for example, record the feature key and all three child keys in
   the plan and link each task to its brief and working chat.
4. **Execute.** Once the contract is ready, start the API and UI stages in
   parallel with separate files and owners.
5. **Review.** An independent reviewer finds that the API can skip the active
   filter on later pages. The API worker fixes it and reports the focused check.
6. **Verify.** Integrate the stages and exercise export from the list with a
   filter that matches more than one page.
7. **Deliver.** Follow the host's delivery mode and record the result and checks.

## Artifacts and fresh chats

Keep related work under one feature slug:

```text
.briefback/<feature>/
├── research/
│   └── index.md
├── plan.md
└── handoff.md
```

Create the artifacts the work needs. Use Handoff when moving unfinished work to
a fresh chat. Use Document when asked to turn findings or shipped changes into
durable project documentation, including the domain map where applicable.
Local CLI setup state lives separately at `.briefback/config.json`.

The CLI installs and refreshes the project workflow from the
[BRIEFBACK.md template](../BRIEFBACK.md).
