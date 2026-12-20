# Code review

Review completed changes in order of correctness, safety, expected load,
tests, speed, and simplicity. Ask the user only for significant decisions
when host rules allow it.

## Review a delegated stage

The coordinator assigns a reviewer independent of the implementer. A single
independent review can cover compatible stages. Give the reviewer the scoped
diff, intent and settled constraints, expected outcome, and planned checks.

The reviewer reports findings with source locations, concrete consequences,
and the smallest sufficient correction. Leave the stage's changes with its
worker. The coordinator returns valid findings to that worker, including
after a pause, and checks their resolution. Coordinate any shared contract
changes and handle small integration fixes centrally. Record the review
status and any remaining decisions with the stage.

For direct work, follow the applicable review rules. If the host cannot
supply an independent reviewer, disclose that limit and follow any required
review gate. The rest of this reference provides review criteria for both
paths. Apply fixes directly only when the review brief authorizes editing.

## Scope

Paths, symbols, or an area the user named win. A named fixed point (branch,
tag, `main`, PR) → `git diff <fixed>...HEAD` (three-dot), still honor those
paths inside it.

Otherwise: `git diff --no-color` and `git diff --cached --no-color`. No local
diff → files from this conversation. Still nothing → `git show --stat --patch
--no-color HEAD`.

The diff is the starting scope, not a restriction to line-local edits. A
behavior-preserving refactor may reshape the changed code and its directly
affected owners or consumers when that is necessary to leave the stage
coherent. Do not refactor unrelated subsystems or pre-existing debt. Preserve
unrelated user changes.

## Understand

Read the diff, then the affected callers, dependencies, and tests. Trace the
changed flow from input through storage to output. When a signature, return
value, or behavior changes, check every affected caller, including unchanged
code. Follow the project's exploration rules.

Use relevant docs and runtime or deploy config to establish expected data size,
concurrency, and process count. Judge scale against that evidence; state an
assumption when it affects a fix or finding. Do not design for imaginary load.

## Evaluate fixes

Refactors preserve behavior; bug fixes restore behavior established by the
brief, contracts or tests. Judge structure by nesting, branching, state held
in mind and jumps, not line count.

Extract for meaningful reuse, a distinct responsibility or domain meaning.
Keep clear straight-line flows together; inline obvious wrappers. Split by
responsibility, not line count. At equal clarity, prefer fewer moving parts.
Choose the smallest refactor that fully resolves the problem, not the smallest
edit.

**Always check**

1. **Correctness** — trace changed behavior for wrong results, crashes, edge
   cases, and broken callers. Check shared owners when a fix covers only one
   caller. Fix defects in the affected flow; do not hunt across unrelated code.
2. **Safety** — check input validation, authorization, injection, secrets, and
   failure paths where relevant. Look for swallowed errors, partial writes,
   wrong write order, and missing atomicity that could lose or corrupt data.
   For retryable writes, check duplicate delivery and restart after partial
   completion: neither should repeat an unintended side effect.
3. **Load and speed** — check races, work repeated by every process, state
   that should be shared, growing memory, queries per item, and costly loops.
   Before adding locks, check whether mutable state needs to be shared at all.
   Where it does, make write ownership explicit.
   Fix demonstrated slowdowns and failures at expected load; do not add
   speculative infrastructure or optimize without a concrete cost.
4. **Reuse** — search the repo for each new helper, component, or copied
   pattern. Prefer shared libraries and the same package. An existing API
   already does the job → call it. No parallel wrapper. Duplicates in scope →
   keep the better one, retarget imports, delete the rest.
5. **Smell** — pass-throughs, extra HTML/JSX, one-off barrels, muddy shape.
   Inline, move, consolidate, or delete. Check whether responsibilities live in
   the module that owns them. Prefer a data shape that rules out invalid
   combinations over scattered corrective checks. Parse external data at its
   boundary; avoid repeating validation of established internal invariants.
   Do not wrap a wrapper.
6. **Orphans** — unused imports, locals, helpers, exports, files, or
   commented-out blocks **this change** made dead. Grep real uses, including
   dynamic `import()` and string path lookups. Zero uses → delete. Public
   package export without proof → ask. Pre-existing dead outside scope → leave.
7. **Tests in scope** — read [testing.md](testing.md). Cover risky new branches,
   parsers, authorization and writes with focused consumer-interface tests,
   including relevant [hostile cases](testing.md#hostile-cases). Apply
   [Keep or drop](testing.md#keep-or-drop) to every added or changed test;
   rewrite, merge or delete failures. Do not reshape prod for weak tests.

Before fixing or reporting a suspected defect, confirm the concrete input or
situation, the path that reaches it, and the wrong result. Re-read the code and
verify the assumptions. Fix the cause rather than hide its symptom with a
fallback. When repeated fixes fail the same check, revisit their shared
assumption before adding another workaround.

Structural changes need a concrete benefit under the readability rules above,
not a style preference. Respect a documented shortcut
while its assumptions and stated limits still hold; check them against the
stage and expected use.

**Resolve findings**

In findings-only review, report confirmed defects and concrete structural
improvements that fit the stage, then leave corrections with the worker.
In a standalone review authorized to edit, fix those issues directly. A
change that needs a product call, changes the contract, reaches an unrelated
subsystem, or cannot be verified safely belongs in the decision list.

Tie-break: existing helper > inline > new helper.

## Stop

Use targeted searches. Stop when scoped behavior, safety, expected load,
structure and checks support the stage. Do not refactor to prove activity.

## Verify

Support findings with source evidence or a focused check. Report the commands
run and observed results. Reuse valid evidence and leave the integrated Verify
gate to the coordinator. When authorized to make a fix, run the applicable
checks for changed behavior. Preserve the stage's **Verify** acceptance
criteria and surface any needed change to them.

Before a refactor, establish the behavior to preserve. Use existing checks;
add focused characterization coverage only where needed. Verify each coherent
structural change before building on it.

For a fixed bug without coverage, add a focused regression test when warranted
or record the coverage gap.

## Output

This is the whole return. Plain English, short sentences. **Assessment** is
required and states the quality and structural conclusion, not the review trail.
Explain unfamiliar terms when needed. Give unresolved problems a source location,
concrete consequence, and smallest sufficient fix. Put the most serious first.

```markdown
### Assessment

<What the change does, remaining risks, and whether a broader refactor was warranted.>

### Findings

- <source location, concrete consequence, and smallest sufficient fix>

### Fixed

- <what you changed and why, when authorized to edit>

### Follow-ups

### <Improvement>

<A concrete worthwhile improvement outside the safe review scope, why it
matters, and what to change.>

### Needs a decision

### <Problem>

<What's wrong and why it matters.>

<How to fix it. One obvious change → that change. A call they have to make → the real options and which you'd pick.>
```

Include only sections with results. Record failure details and material check
limits. State load assumptions when they affect the result.

## Done

The review is complete when confirmed findings and their evidence are
reported. The stage remains with its worker until required corrections are
resolved. The coordinator owns final verification of the integrated result.
