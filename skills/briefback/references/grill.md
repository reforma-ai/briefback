# Grill

Settle significant product, scope, or architecture decisions after collecting
the facts. Map dependencies between decisions as a **design tree**. Carry
settled decisions in the conversation and into the plan when one is needed.

## Host rules

- **Interactive Grill enabled.** Ask the user the significant open questions
  even when the host allows autonomous execution after decisions are settled.
- **Autonomous execution with user questions disabled.** The coordinator
  resolves decisions within scope. When a challenge would help and the host
  supports delegation, ask an advisor subagent or child chat to test options
  and assumptions. The advisor reports to the coordinator, who decides and
  records the result.
- **Confirmation and scope.** Honor explicit approval requirements and host
  permissions. After settling a decision, proceed within authorized scope.
  A discussion-only request ends with the discussion or **Settled** summary.

## Rounds

Start with the task, implied decisions, and assumptions. With no open
questions, record the settled reading and follow any confirmation requirements.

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

Use current [Research](research.md) and look up missing facts before asking
or deciding. While a lookup runs, work on independent branches of the
decision tree. Wait to settle any decision that depends on that lookup.

In interactive rounds, wait for the user's answers before acting on them.

Push back when a simpler approach fits. Name blockers instead of designing around them. Recommend the project's default unless the user has reason not to; if the guide is silent, prefer the smallest change matching nearby code.

## Done

The frontier is empty and every branch is settled. Record the decisions and
material assumptions with **Settled**.

```markdown
**Settled**
- <agreed choice>
- <durable decision and its reason and revisit condition>
- <material assumption>
```

For multi-stage work or a likely handoff, follow [Plan](plan.md) and move
**Settled** into the plan's **Decisions** and **Assumptions**. Use the host's
native planner when it can save that plan. For compact work without a plan,
keep **Settled** here and continue only within authorized scope.
