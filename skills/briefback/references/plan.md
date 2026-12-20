# Plan

Save one plan for multi-stage work so another chat can continue from it.
Start from current [Research](research.md) and [Grill](grill.md)'s **Settled**
decisions. Resolve missing facts or open decisions that affect the stages
before slicing the work. Compact work can stay in chat when it needs no
durable plan. An explicit Plan request always produces a plan and stops there.

## Where

Update the existing plan when one exists. Otherwise write
`.briefback/<slug>/plan.md` under the research slug or use a native planner if
its plan can be reopened and linked from tasks when applicable. Give the user
the path or the plan reference.

## Tracker and chats

When a tracker is available and management is authorized by the user or
project, reuse or create a feature task or epic and one child task per plan
stage. Look for existing tasks before creating them. Put the goal and
acceptance check on each task, mirror real stage dependencies, and record the
feature and stage keys in the plan. From each task, link back to the plan and
its applicable research and specifications. Name the feature task in the
research index.

When the host can associate chats with tasks, link the tree to the coordinating
chat and each stage task to its working chat. When the plan changes, update the
task boundaries, dependencies, references, and chat associations to match. On
a host without those capabilities, keep the equivalent coordination context
in the plan and handoff. Honor the scope of a planning-only request when
deciding whether task changes are authorized.

## Shape

```markdown
# <Feature>

> Keep this plan current during implementation.
> Check off outcomes as they are completed.
> Mark a stage complete when its outcome, review, and required stage checks pass.
> Record scope changes, review findings, and check evidence as work progresses.
> Record final integrated verification and delivery for the feature.

**Goal:** one sentence
**Approach:** 2–3 sentences — how the pieces fit
**Feature task:** `<key or link>` (omit when none)
**Research and specs:** <links to applicable sources>

**Decisions**

- <settled grill answer>

**Assumptions**

- <material assumption>

**Reuse:** existing APIs this plan calls (`path`)

## Out of scope

- <settled no>

## Stage 1 — <title>

**Depends on:** None.
**Stage task:** `<key or link>` (omit when none)
**Assignment:** <worker and working chat or workspace when assigned>

**This stage:** 2–4 sentences for someone who was not in this chat. Why this
stage exists, what coherent outcome it reaches, and which settled decisions it
encodes. Not a file list.

- [ ] Complete
  - [ ] <outcome>
  - [ ] <outcome>

**Read**

- `path` — why this stage needs it

**Files**

- `path` — `symbol`: what changes
- `path` — create: cannot live in `existing` because <reason>

**Done when:** <one observable sentence>
**Verify:** `<command>`
**Evidence:** <review result, checks, limits, and change links as available>

## Stage 2 — <title>

**Depends on:** Stage 1.
**Stage task:** `<key or link>` (omit when none)
**Assignment:** <worker and working chat or workspace when assigned>

**This stage:** …

- [ ] Complete
  - [ ] <outcome>

**Read**

- `path` — why this stage needs it

**Files**

- `path` — `symbol`: what changes

**Done when:** …
**Verify:** `<command>`
**Evidence:** <review result, checks, limits, and change links as available>

## Integrated verification and delivery

**Verify:** <commands and acceptance flows for the combined result>
**Evidence:** <observations and limits when run>
**Delivery:** <authorized target and result, with links when available>
```

Use checkboxes for steps within a stage and tracker tasks for stage outcomes.

## Dependencies and delegation

**Depends on** lists actual prerequisite stages or `None`, without cycles.
Number prerequisites before dependents and expose independent stages.
Use **Files** and **Assignment** to define boundaries and shared contracts.
Keep tightly coupled work together and delegate ready, compatible substantial
stages in parallel when the host supports it.

## Keep current

Update the plan and linked tasks as workers report. Record stage ownership,
review findings and resolution, checks and results, material limits, and
commit or PR links where available. Keep the integrated verification and
delivery result with the whole feature. If interrupted, use these records
and the [handoff](handoff.md) when present to choose the next ready stage.

## Stage boundaries

Each stage has one coherent, verifiable outcome and leaves the repo internally
consistent. It need not be independently shippable or a separate PR. Do not add
temporary production mocks, adapters, paths or scaffolding just to ship an
intermediate stage.

## Slicing

- Slice by outcome, dependency, and reviewability — not by file count.
- Substantial changes in distinct areas such as backend and frontend normally
  get separate stages when each has a clear review boundary.
- Combine areas only when the cross-area work is minor relative to the feature,
  tightly coupled, and clearer to review together, or when splitting would
  require disposable production scaffolding.
- Give a foundation its own stage only when it is independently useful,
  reusable by another consumer, meaningfully reduces risk, or needs separate
  verification.
- Split work when it contains distinct outcomes, independent architectural
  decisions, substantially different verification, or too much context for one
  reliable implementation pass (see **Read**).
- Task count is a warning that a stage may be too large, not an automatic reason
  to split it.
- For risky repetitive work, review and verify one pilot before starting the
  rest. Parallelize independent targets.

## Rules

- Ground every stage in the files listed under it. A cited path exists, or it is
  `create`.
- One approach. No menu, no TBD, no “handle edge cases”, no “similar to Stage n”.
- **Decisions** carries settled Grill answers. Keep durable decisions with
  their reason and revisit condition.
- **Assumptions** records material assumptions that affect the plan.
- **Out of scope** lists agreed exclusions.
- **This stage** applies the decisions that bind this stage. An agent who never
  saw the grill should understand the job from **Decisions** plus this
  paragraph, the outcomes, and the files.
- **Reuse** names the APIs to call. **Files** name the `symbol` in `path`.
- **Feature task** and **Stage task** hold the tracker key or link when
  available. Update them when a task is created, moved, or replaced.
- **Read** names what a worker needs besides the plan and the files it edits:
  contracts, neighboring code, map and research pages. Give exact paths, each with its
  reason, or `None.` The worker opens these and what they point to, not the whole
  repo or `.briefback/<slug>/`. **Decisions**, the stage text and **Read**
  together should fit in about 8,000 tokens; beyond that, narrow **Read** first,
  then consider splitting the stage. The figure is a rough ceiling, not a
  measurement.
- Files are edits. A `create` line names the existing file it cannot join.
  A one-call helper, pass-through, barrel, or mapping-only test belongs at the
  call site.
- **Done when** is one observable sentence. **Verify** names the command or
  acceptance flow that checks it.

## Self-check

Check that each settled decision maps to its stage or **Out of scope** and
that material assumptions appear under **Assumptions**.
Cold-read one stage as an agent that never saw this chat. From **Decisions**,
the stage text, **Read**, **Files** and **Verify** alone, can it start, and tell
when it is done? A gap is a missing fact in the plan, not a call for more
explanation. Every path in **Read** and **Files** exists or is `create`.

## Output

Report the plan path or saved plan link. Implementation follows the skill's
execution rules when authorized.
