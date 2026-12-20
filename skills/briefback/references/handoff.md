# Handoff

For unfinished work moving to a fresh chat, write a handoff the next chat can
attach. Use it with the plan, related research, and tracker tasks to recover
scope, decisions, progress, and ownership.

## Steps

1. **Find the context.** Reopen the plan, linked research and tasks, and last
   handoff when available. Recover the settled decisions and assumptions.
2. **Current work.** Record active stages, changes, review findings and their
   resolution, check results and gaps, and remaining work. Include the
   responsible workers, their chats or workspaces, and how to resume them.
   Keep the same worker through pauses and review. If a worker cannot
   continue, preserve their unfinished changes and evidence before transfer.
3. **Synchronize progress.** Update the plan and any tracked tasks, including
   dependencies, completion, and links, to match the current work.
4. **Next work.** Check actual dependency state and list ready stages with
   their acceptance criteria and existing assignments. Include blockers.
5. **Write** `.briefback/<slug>/handoff.md` (create dirs). Reuse the same slug
   for the feature so the next chat overwrites this file. Not OS temp.
6. **Print** the path and what the fresh chat should attach.

Redact secrets. Do not paste diffs or long spec bodies — point at paths.

Use any user-specified focus within the authorized scope. Resume under the
skill's dependency and execution rules.

## File

```markdown
# Handoff: <slug>

> Next chat: read this file, the plan, research, and tracker tasks where
> available. Recover decisions, ownership, and verified progress before
> choosing the next ready stage within authorized scope.

## Context

plan: <path or saved plan link, when present>
research: <research index and relevant pages, when present>
tasks: <feature and stage task keys or links, when present>
scope: <authorized work and relevant decisions or where to find them>

## Current work

<repeat for changed or active stages>
stage: <title and progress>
changes: <paths and delivery links if available>
review: <findings and corrections, or pending review>
checks: <evidence, limits, and pending checks>
remaining: <work and blockers, when present>
dead ends: <material discarded approach and why, when present>
worker: <owner, working chat or workspace, and how to resume them>

## Next work

<repeat per ready stage>
stage: <title>
done when: <criterion>
assignment: <resume existing worker | unassigned>
phase: <next workflow phase>
```

## Done

Cold-read the handoff and the references it names. A fresh chat should be able
to tell where work stopped, which decisions apply, what was verified, who
owns each active stage, and what is ready next.

Print the handoff path once the plan is current and scope, active ownership,
and next work are clear.
