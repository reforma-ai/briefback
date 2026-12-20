# @reforma/briefback

## 2.6.1

### Patch Changes

- 59b1434: Link to the Briefback skill as the workflow and mode reference. Keep the separate installation guide for CLI options, updates, and plugin setup.

## 2.6.0

### Minor Changes

- 26fe806: Align the Briefback skill and generated project instructions on Research → Grill → Plan → Execute → Review → Verify → Deliver, with resumable plans and optional host tracking and delegation.

## 2.5.2

### Patch Changes

- eae9a48: Prefer a structured question tool that can present the entire Grill round in one call. Keep a recommendation for each question and use Markdown when the tool cannot present the round or the user asks for plain text.

## 2.5.1

### Patch Changes

- dc1ea8e: Record tracker tasks (Clowdy, Linear, Jira, GitHub Issues) in the plan, under the plan and each stage, and in the research index, so the artifact and the task point at each other.

## 2.5.0

### Minor Changes

- 63b3111: Document now compresses finished work into a map page per domain in `.briefback/docs/map/`: what the domain is, who owns what, what a change to it touches, and which parts are live, leftover, or ghosts. Research and Plan read the page first when one exists. When the last stage of a plan is complete, the agent offers once to run Document.

### Patch Changes

- 349b36c: Add a Read list to plan stages, a rule to find what refers to a file before moving, renaming or deleting it, and a cold-read check for plans and handoffs.

## 2.4.3

### Patch Changes

- 42cc1fc: Guide agents to search and reuse existing tests before adding coverage.

## 2.4.2

### Patch Changes

- e79608d: Add conditional guidance for reproducing bugs, measuring improvements, testing
  technical choices, and recording verification evidence.

## 2.4.1

### Patch Changes

- 9f3e415: Stop prescribing how Grill asks its questions. The skill no longer requires
  ordinary chat text or forbids a questionnaire or picker; the agent's own
  instructions and environment decide how a round reaches the user.

## 2.4.0

### Minor Changes

- cedac21: Keep Grill in autonomous execution: settle decisions internally or delegate them,
  then proceed within the authorized scope without waiting for user confirmation.

## 2.3.1

### Patch Changes

- 689e1f6: Include the license and third-party notices in standalone Briefback skill installations.

## 2.3.0

### Minor Changes

- 9b758d8: Keep decisions that outlive a task: the grill adds a reason and revisit condition
  to those items, the plan keeps them, and Document carries them into the domain
  page. Reports and plan commits now say what was checked and what was not,
  existing docs are treated as claims to verify, and a claim that could not be
  checked stays marked unverified. Add rules for shared files, coordinated stage
  assignments, concurrent ready work, a pilot for risky repetitive work, and
  material dead ends in handoffs.
  Remove repeated guidance without changing the delivery loop.

### Patch Changes

- a925c31: Add a Credits section to the README and carry Matt Pocock's MIT notice in
  `LICENSE` for the Grill and test-first material adapted from mattpocock/skills.

## 2.2.0

### Minor Changes

- 22a3379: Make tests written during implementation try to break the code. Test-first slices
  now add hostile cases chosen from the contract, and every stage that writes tests
  follows the testing guide. Tests that assert nothing, depend on copy, locale, or
  markup, or repeat what another test already catches are rewritten, merged, or
  dropped, and review applies the same check.

## 2.1.0

### Minor Changes

- 6537211: Add concise rules for optional delegation and parallel work across ready stages
  and tasks. Preserve user scope, per-stage review and commit tracking, and active
  worker ownership through handoffs.

## 2.0.4

### Patch Changes

- bb7c7bc: Keep plan tasks current during implementation and record landed commit hashes
  with descriptions under the stages they implement.

## 2.0.3

### Patch Changes

- 31f8d82: Lead onboarding with agreement before implementation, show automatic activation from ordinary-language requests, add a concrete first-use example, restore the workflow visualization, package badges, and license and maintainer sections, and preserve detailed workflow and installation guidance in packaged documentation. Align package and marketplace descriptions with the same positioning and use briefback.dev as the website.
  
  Declare Node.js 22.20+ to match the existing skills dependency and document the same prerequisite in onboarding.
- 502381b: Strengthen review checks for correctness, safety, expected load, and risky behavior while preserving automatic fixes. Balance code size with the effort to follow the flow when choosing helpers or inline code. Improve research with deeper flow tracing, evidence-backed findings, and explicit assumptions and coverage limits.

## 2.0.2

### Patch Changes

- 4205a94: Activate Briefback automatically for software work larger than a quick fix and expose the ordered delivery loop in the skill description.

## 2.0.1

### Patch Changes

- 778cf44: Keep the public README examples entirely in English.

## 2.0.0

### Major Changes

- fc3bad8: Replace the separate workflow skills with one `briefback` skill that routes research, grill, plan, TDD, review, handoff, and documentation requests to focused references.

### Minor Changes

- b2382a7: Ship the repo as an Agent Plugins package, with a Claude Code overlay on the same skills tree.

### Patch Changes

- 0da77d7: Restore the README banner, badges, and visual section markers, and include the banner asset in the published npm package.
- 268cac9: Link Briefback and Prosecraft from their READMEs so users can discover the companion writing skills.
- b2382a7: Run `/code-review` in one subagent that fixes locally and returns what it changed versus what needs a decision.
- 444ce96: Rename GH Org
- c43464a: Smooth an overly segmented paragraph in the README.
- c4b3b50: Ask grill rounds as ordinary chat text. Skip a second host questionnaire that re-asks the same questions.
- b2382a7: Run `/research` in a subagent so the parent chat keeps the takeaway, not the search trail.

## 1.2.3

### Patch Changes

- 5aefd0a: Grill lists discrete options one per line and restates the settled list.
  The plan keeps that list; each PR includes a briefing an outsider can implement from.

## 1.2.2

### Patch Changes

- 7181b3d: Write research notes and document pages in the project's language (default English), not the chat or `.briefback/` files.

## 1.2.1

### Patch Changes

- a3d0e8c: Make code-review reply with what it fixed and leftover problems in plain language, not a keep/shrink/burn form.

## 1.2.0

### Minor Changes

- 476576d: Add `/document` to turn research, a plan, or a shipped change into a project
  page, then remove the packaged `.briefback/` working files.

### Patch Changes

- fe9149a: Disclose a reuse-hunt prompt from code-review when an existing API may live outside the parent read.

## 1.1.5

### Patch Changes

- 1a2ecfe: Drop the repeated Grill confirmation line, and say optional steps can be skipped so review stays in the loop.

## 1.1.4

### Patch Changes

- e1b02d9: After Grill confirmation, continue the loop: plan when the work needs more than one slice, otherwise implement. Do not wait for the user to pick the next skill.
- b3c630d: Fix the README skill table: research saves notes for a later chat, and tdd is one red-green slice, not one PR.

## 1.1.3

### Patch Changes

- f6be225: Rewrite the code-review skill as a parent-led review: unfixed findings are a
  problem heading plus the change to make, not a keep / shrink / burn label.
  Strip vendor-specific jargon from the other skills so they read the same in
  any project.

## 1.1.2

### Patch Changes

- 33bf112: Replace BRIEFBACK.md on init and update instead of failing when a copy already exists.
- 33bf112: Bugfixes

## 1.1.1

### Patch Changes

- 9cfa7c2: Install all skills first with `--skill '*'`, then ask about BRIEFBACK.md and the
  AGENTS.md pointer.
- 9cfa7c2: Sharpen skill descriptions for model invocation and align handoff and
  code-review with the Briefback loop.

## 1.1.0

### Minor Changes

- 2638741: Add interactive first-time setup, delegate skill installation choices to the
  skills CLI, install a concise workflow reference for coding agents, and leave
  `.briefback/` version control policy to each project.

### Patch Changes

- 2638741: Let `briefback update` initialize projects that do not have Briefback yet.

## 1.0.0

### Major Changes

- ee821e8: Briefback 1.0.0

### Minor Changes

- ee821e8: Publish the first Briefback CLI and reusable skill collection.
