---
name: briefback
description: >-
  Use for software work larger than a quick fix, even when the user does not
  mention Briefback. Follow Research → Grill → Plan → Execute → Review → Verify
  → Deliver. Also use when the user invokes Briefback, requests one of its
  modes, or project guidance requires it. Honor requests limited to research,
  discussion, or planning. Ordinary quick fixes take a short path.
license: MIT
---

# Briefback

```text
Research → Grill → Plan → Execute → Review → Verify → Deliver
```

## Modes

| Mode | Use when | Read |
| --- | --- | --- |
| `research` | An area needs a durable map or a fact needs investigation | [Research](references/research.md) |
| `grill` | Product, scope, or architecture decisions are still open | [Grill](references/grill.md) |
| `plan` | Settled work needs a durable sequence of stages | [Plan](references/plan.md) |
| `tdd` | An implementation slice should proceed test-first during Execute | [TDD](references/tdd.md) |
| `review` | Completed changes need a review | [Review](references/review.md) |
| `handoff` | Unfinished work is moving to a fresh context | [Handoff](references/handoff.md) |
| `document` | Research, plans, or results should become durable project documentation | [Document](references/document.md) |

Accept `code-review` as an alias for `review`. A request may include a target or brief.

## Routing

- Honor an explicit or clearly implied mode and its scope. Load its reference
  and any prerequisites it calls for. Research-only ends with findings.
  Discussion-only ends with the requested analysis or settled decisions.
  Plan-only ends with the plan. When another phase supplies a prerequisite,
  do only the work needed for the requested outcome.
- For substantial implementation, start with Research. Reuse current evidence
  and settled decisions as you reach each phase. Read references when needed.
  A quick fix can go directly from a focused inspection to the edit and a
  proportionate check. Honor any review and delivery rules that apply.
- For `continue` or `implement`, recover the current state before choosing
  where to resume. Stay within the requested scope.
- When neither an actionable request nor a mode is clear, inspect the context
  and relevant `.briefback/` artifacts, then recommend a mode. Ask about a
  significant ambiguity only when host rules allow questions.

## Run the workflow

1. **Research.** Before choosing an implementation or slicing stages, inspect
   current behavior, code, constraints, and ways to verify the outcome. Reuse
   applicable research and investigate gaps. When the host supports delegation,
   independent questions can go to research workers or child chats in parallel.
   Save findings, source links, and open questions another chat can use. Resolve
   any unknown fact that could change a stage before acting on it.
2. **Grill.** Use the evidence to settle open decisions under the host's rules.
   Ask significant questions when interactive Grill is enabled. In autonomous
   runs where user questions are disabled, decide within scope and optionally
   ask an advisor worker or child chat to challenge options and assumptions.
   The coordinator records **Settled**, including assumptions, and honors
   explicit approvals and confirmations. Carry it into the plan when needed.
3. **Plan.** Save a plan for multi-stage work with observable outcomes, checks,
   and real dependencies. When a tracker is available and the user or project
   authorizes managing the work there, reuse or create a feature task or epic
   with one child task per plan stage. Record the keys in the plan. Link tasks
   back to the plan and applicable research and specs. If the host can link
   chats, link the tree to the coordinating chat and stages to their working
   chats. Keep links, dependencies, and progress current. Compact work can keep
   settled decisions in the chat when it needs no durable plan.
4. **Execute.** Delegate ready substantial stages with clear ownership,
   boundaries, and checks when compatible with host capabilities and project
   rules. Run compatible independent stages in parallel. Each worker keeps
   responsibility across pauses and review. The coordinator can handle small
   changes and integration fixes directly.
5. **Review.** Have an independent reviewer examine each delegated stage and
   report concrete findings. A review can cover compatible stages together.
   The coordinator returns valid findings to the original worker and tracks
   resolution before accepting the stage. Apply any other required review
   gates. Handle small integration fixes directly.
6. **Verify.** The coordinator integrates the changes and owns the final
   verification of the whole result. Confirm each stage's outcome and required
   checks, then run the applicable integrated checks after review fixes.
   Reuse current evidence and rerun affected checks when inputs change.
   Resolve failures within scope or record what remains unchecked or blocked.
7. **Deliver.** Once review and verification are complete, use the delivery
   actions authorized by the user, project, and host. Record the result and
   any relevant commit or PR links with the work. Report the outcome, checks,
   and material gaps. Offer Document once after finishing a plan and run it
   only when requested.

## Coordinate and resume

The coordinator owns scope, assignments, plan and tracker updates, integration,
and final verification. Hosts may provide subagents, child chats, roles,
trackers, and chat links. Use them where authorized and available. Work directly
when delegation is unavailable or the work is small.

Before assigning a stage, check that its actual prerequisites are ready. Settle
shared contracts and send the worker the outcome, decisions, owned paths, what
to read, and required checks. Keep one writer per file. Sequence overlapping
edits or isolate them in separate workspaces. Return the affected scope and
evidence with any review follow-up so the same worker can continue. If that
worker is unavailable, record the transfer and pass on the prior context,
changes, and checks.

On resumption, reopen the plan, linked research and tasks, and latest handoff
when present. Recover the settled decisions, worker ownership and workspaces,
review findings, and check results. Reconcile them against the current state,
then pick the next ready stage. Continue unaffected work while resolving new
facts, decisions, or recoverable blockers.

## Shared rules

- Follow the nearest project guide and any relevant skills it names. Keep
  working artifacts under one `.briefback/<feature>/` slug when using files.
- Check claims about current behavior against code, config, or commands. Follow
  agreed requirements for intended behavior. Tell the user if a divergence
  changes the work. Mark unchecked claims unverified.
- For a bug, reproduce the reported problem on the same surface when feasible,
  establish its mechanism, and repeat the original check after the fix. Record
  what could not be reproduced, established, or rechecked and why.
- Before moving, renaming, or deleting something, look for referrers in code,
  config, scripts, docs, tests, and dynamic lookups. Check consumers outside the
  repo when possible and report unchecked ones. Update referrers in the same
  stage and check for paths that differ only in case.
- For a measurable improvement, use a representative workload, baseline,
  correctness criteria, and comparable measurements. Record the results and
  limits. Use a temporary prototype or measurement to settle a disputed
  technical fact when inexpensive.
- For significant checks, record the tested revision and relevant uncommitted
  changes, command or application surface, relevant environment, result, and
  gaps. Rerun affected checks or mark results stale when the inputs change.
- Preserve durable decisions with their reason and when to revisit them.
- Read [Testing](references/testing.md) before writing or changing tests,
  including when using TDD. Include that reference in briefs for test writers.
