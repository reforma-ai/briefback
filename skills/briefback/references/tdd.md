# Test-Driven Development

TDD is the red → green loop. This reference keeps that loop producing tests worth keeping: what a good test is, where tests go, hostile slices, anti-patterns, and loop rules. Consult every section before and during each cycle, not after.

When exploring the codebase, read the nearest project guide (`AGENTS.md` or equivalent) so test names and interface vocabulary match the area's language.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification — "user can checkout with valid cart" tells you what capability exists — and survives refactors because it ignores internal structure.

See [testing.md](testing.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

## Seams — where tests go

A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals.

**Test only at pre-agreed seams.** State the seams under test before writing any test so effort lands on critical paths and complex logic instead of every edge case. Confirm them with the user first when running interactively without settled boundaries (ask which public interface and seams to test). When running autonomously—or when seams are already implied by a settled plan or decisions—state the chosen seams explicitly and proceed without blocking for confirmation.

The project's own guide wins: do not add a file, port, or wrapper so a test can reach inside. One real adapter is not a seam — two (production + test, or two backends) is. Don't invent `IFooService` for an in-process collaborator you own.

## Hostile slices

A passing happy path proves little. After the first slice at a seam, add slices that try to break it. Choose cases from the brief and the seam's contract before looking at your implementation, using [testing.md](testing.md#hostile-cases): a short list of what hurts most, not a matrix.

Each hostile case is its own slice at an already agreed seam. If a case needs a new seam or its safe contract outcome is unstated, ask the user when asking is allowed rather than inventing an answer; when unattended, state the chosen boundary or outcome explicitly (or stop if blocked).

- **Red first when behavior is missing.** Fix the code in the green step, not the test.
- **Passes at once.** Legitimate when existing code already guards the case, but unproven. Name the break, apply it to the production path the test protects, and watch it go red. Then undo exactly that edit, not other uncommitted work. Drop a test you cannot turn red.

## Anti-patterns

- **Implementation-coupled** — mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of the interface). Tell: breaks on refactor when behavior didn't change.
- **Tautological** — assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)` or a constant asserted equal to itself), so it passes by construction. Expected values come from an independent source of truth: a known-good literal, worked example, or spec.
- **Horizontal slicing** — writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior before you learn from the code. Work in **vertical slices** instead: one test → one implementation → repeat.

## Rules of the loop

- **Red before green.** Write the failing test first, then only enough code to pass it. No speculative features or future tests.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Watch the color.** Red means running the test and confirming it fails for the missing behavior—not a typo, import error, or existing pass. Passes immediately → fix the test, except for a hostile slice. Errors → fix the harness until it fails for the behavior, then implement. Green: run the same command; claim pass only from that output.
- **Name the break.** Before the test body, name the production change that should make it fail. Can't name one → wrong seam. Existing test already fails for it → skip the new test. Same scenario, another part of its outcome → add it to that test and watch it fail before implementing.
- **Keep or drop.** Before the next slice, apply [Keep or drop](testing.md#keep-or-drop) to the test you just wrote. Rewrite or delete a failing test in this cycle, not in review. Replace any earlier test made redundant by the new one.
- **Refactoring is not part of the loop.** It belongs to review ([review.md](review.md)), not the red → green cycle.

## Done

One cycle is complete when:

1. Seams under test are agreed (confirmed with the user when interactive without settled boundaries, or stated explicitly otherwise).
2. The new test ran red for missing behavior (not a harness error), or a hostile test that passed at once went red under a named break.
3. The same command ran green after the minimal production change (or after undoing the break).
4. No speculative features or bulk test suites were added in that cycle.
5. The test passes Keep or drop.

A seam is done when each hostile case from the contract is covered by a test that completed a cycle.
