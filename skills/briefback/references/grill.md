# Grill

Interview until you reach a shared understanding. Map the work as a **design tree**: every decision branches into the decisions that hang off it.

Use this for non-trivial product or architecture calls. Do not grill a one-line fix.

Do **not** create extra docs, ADRs, or tickets as you go. Keep settled decisions in the conversation; if a lasting convention belongs in the project's agent guide, say so and wait until asked to write it.

## Autonomous execution

Decouple **how questions are settled** from **what happens after `Settled`**:

- **Settling questions:** Run interactive rounds whenever host or mode rules allow asking the user, even in an autonomous run. Resolve rounds internally (pick recommended answers or delegate to a subagent) only when asking is disallowed or fully unattended execution is required.
- **After `Settled`:** When autonomous execution is authorized, record **Settled** and proceed directly to planning or implementation without waiting for confirmation. Explicit user constraints and required approvals still apply.

## Rounds

Start by restating the task, implied decisions, and assumptions you would otherwise make. With no open questions, confirm before continuing unless autonomous execution is authorized or asking is disallowed.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are settled.

When asking the user, put the whole frontier in one round, give a reasoned recommendation for each question, and wait for answers before the next round:

- **Structured question tool available:** Batch the frontier's independent questions into one call. Put facts and constraints in the description, and discrete choices with a recommended option in the options.
- **Fallback (no tool fits, the call fails, or the user asks for plain text):** Use this Markdown template:

```
❓ **Q1** - **<title>**

<body: facts and constraints only. No options here.>

- **(a)** <one approach>
- **(b)** <one approach>
- **(c)** <one approach>

➡️ **(a)** — <why this one>
```

Keep each option on its own bullet (one letter, one approach; never inline `(a)` `(b)` `(c)` in the body). Omit the option list when no discrete approaches exist: body, then `➡️`.

Each round reshapes the tree. Recompute the frontier; a question depending on one still open belongs to a _later_ round.

## Facts vs decisions

Finding _facts_ is your job. Look up repo facts instead of asking what you can read. Follow the nearest project guide (`AGENTS.md` or equivalent). A running lookup is an unsettled prerequisite: address the rest of the frontier now.

When asking is allowed, _decisions_ are the user's. Put each to them and wait.

Push back when a simpler approach fits. Name blockers instead of designing around them. Recommend the project's default unless the user has reason not to; if the guide is silent, prefer the smallest change matching nearby code.

## Done

The frontier is empty and every branch is settled. Restate **Settled** as bullets — what we will do, not discarded options. Do not implement until all decisions are settled. Wait for user confirmation only when asking is allowed and execution is not autonomous; otherwise continue directly.

```
**Settled**
- <settled answer>
- <durable decision> — <why; revisit if …>
```

Only durable decisions get a reason and revisit condition. Keep the line in the plan; Document carries it into the page.

Once settled, pick the next step without asking which skill to run next:

- A native planning flow is already open → continue there.
- Work needs multi-stage coordination, non-obvious dependencies, or a likely handoff → read [plan.md](plan.md) and write the plan; move **Settled** into **Decisions** instead of leaving it only in conversation.
- Work fits one or two compact stages → keep **Settled** here; continue directly when autonomous execution is authorized or asking is disallowed, otherwise offer to implement next. Cross-area work alone does not require a plan.
