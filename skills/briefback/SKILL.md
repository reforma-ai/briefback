---
name: briefback
description: >-
  Always use for software work larger than a quick fix, even when the user does
  not mention Briefback. Follow the ordered delivery loop: Research → Grill →
  Plan → Stage → Review → Commit, skipping only phases whose entry conditions
  are already satisfied and repeating Stage → Review → Commit until the work is
  done.
  Also use when the user invokes Briefback, requests one of its modes, or project
  guidance requires it. Route natural-language requests to the matching mode and
  load only that mode's reference. Do not use for ordinary quick fixes.
license: MIT
---

# Briefback

One entrypoint for an ordered development loop:

```text
Research → Grill → Plan → Stage → Review → Commit
                          ↑                   │
                          └── Ready stages ─┘
```

## Modes

| Mode | Use when | Read |
| --- | --- | --- |
| `research` | An unfamiliar area needs a durable map | [references/research.md](references/research.md) |
| `grill` | Product, scope, or architecture decisions are still open | [references/grill.md](references/grill.md) |
| `plan` | Decisions are settled and work needs a durable sequence of stages | [references/plan.md](references/plan.md) |
| `tdd` | One implementation slice should proceed test-first | [references/tdd.md](references/tdd.md) |
| `review` | A completed stage needs review, refactoring, and fixes | [references/review.md](references/review.md) |
| `handoff` | Unfinished work is moving to a fresh context | [references/handoff.md](references/handoff.md) |
| `document` | Finished work should become durable project documentation, including the map of the domains it changed | [references/document.md](references/document.md) |

Accept `code-review` as an alias for `review`. A request may include a target or brief.

## Routing

- An explicit or clearly implied mode wins. Read only its reference.
- For substantial work, start at the earliest necessary phase without waiting
  for invocation. Skip Research when the area is understood. Skip Plan when
  one or two compact stages fit inline, even across areas. Load later references
  only when their phase begins.
- `continue` and `implement` resume the current plan and latest handoff, or the
  settled decisions. Proceed within authorized scope. Start unfinished
  stages only when dependencies are complete. With no listed dependencies,
  preserve written order unless independence is established. Read
  [references/tdd.md](references/tdd.md) when test-first work is required.
- Neither actionable request nor mode → inspect context and `.briefback/`
  artifacts, then recommend a mode without starting it.
- If two modes fit and change the immediate work, ask one question when user
  questions are allowed by the active mode; otherwise choose the narrower mode.

## Shared rules

- Follow the nearest project guide and load relevant skills it names. A mode
  does not expand the user's authorized scope.
- Keep research, plans and handoffs under one `.briefback/<feature>/` slug.
- When the work has tasks in a tracker you can reach (Clowdy, Linear, Jira,
  GitHub Issues or similar), record their keys or links in the plan, under the
  plan and each stage, and in the research index. Use tasks you were given or
  can see for this work. Do not create tasks, guess keys or change task status
  unless the user or project rules ask. No tracker or no task: write nothing.
- Settle decisions before implementation. A stage is a verification, review and
  commit boundary, not necessarily a release or PR. Verify and review each stage
  before its separate commit (or staging per project rules), excluding unfinished
  work from other stages. Only then mark Complete.
- Keep the plan current: check off completed outcomes, reopen or revise changed
  work, and record commit hashes, descriptions and checks under their stage.
- Verify relevant claims about existing behavior in docs and old notes against
  code, config or commands. Trust the code for current behavior; follow agreed
  requirements for intended behavior. Tell the user if divergence changes the
  work. Mark unchecked claims unverified. After edits or changes to dependencies
  or environment, rerun affected checks or mark their results stale.
- For a bug, reproduce the reported problem on the same surface when feasible,
  establish its mechanism, and repeat the original check after the fix. If that
  is not possible, state what could not be reproduced, established, or rechecked
  and why.
- Before moving, renaming or deleting something, find what refers to it:
  imports, config, scripts, docs, tests, and string or dynamic references.
  Disuse is not proof. Consumers outside the repo (other repos, CI, scheduled
  jobs) leave no trace in it: ask the user or report them as unchecked. Update
  every referrer in the same stage, or leave the target in place. Check that a
  new path does not collide with an existing one that differs only in case.
- When improving a measurable metric, choose a representative workload, measure
  a baseline, identify likely noise and correctness criteria, then test hypotheses
  and measure results under comparable conditions. Check correctness and record
  results and limits, including a missing baseline or incomparable measurements.
  Do not invent a target value for the user.
- When a disputed technical choice can be resolved cheaply, use a temporary
  prototype or measurement to test it and record the result and limits. An
  experiment can inform a product preference, but cannot choose it for the user.
- For significant checks, record the revision and uncommitted changes, command
  or application surface, relevant environment conditions, result, and gaps.
  Keep the record with the work; scale its detail to the check.
- Closing report: outcome, check results and material gaps in a few lines. Do not
  repeat the plan, worker reports or logs. Review uses its own format. When the
  last stage of a plan is Complete, add one line offering Document: compress the
  work into the domain map and remove the working files. Offer once; run it only
  when asked.
- Keep durable decisions (those shaping other areas later), with why and when
  to revisit them.
- Read [references/testing.md](references/testing.md) before writing or changing
  tests, test-first or not. Tell workers writing tests to do the same.

## Coordinate execution

The parent owns scope, assignments, integration, plan updates and commits.
Prefer concurrent execution of ready independent work when it improves speed,
quality or context use. Work directly when delegation adds overhead or is unavailable.
Follow mode-specific isolation rules.

Settle shared contracts before launching compatible stages or assignments
together. Give workers a short brief: outcome, decisions, owned files, files to read and checks.
Collect only results, changed paths, checks and blockers. Do not redo their work.
While workers run, do independent work. As each stage's assignments finish,
integrate, verify, review and commit that stage, then start newly ready work.
Do not wait for unrelated workers.

One writer per file; separate overlapping work into workspaces or sequence it,
including review fixes. The parent owns shared files; reread before editing and
preserve concurrent changes. One parent or user assigns stages across chats and
worktrees. Workers edit only assigned files.

Resolve recoverable blockers; otherwise change approach, reassign or report.
Settle new decisions through Grill; return those beyond your authority to the
user. Continue unaffected work.
Stop when authorized scope is complete or further progress needs user input.
