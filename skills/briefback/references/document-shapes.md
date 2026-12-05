# Shapes

Use the sections that serve the job. Cut the rest.

## Tutorial

Author owns success. One path, no choices, no theory.

- Start state and what "done" looks like
- Numbered steps; each one has something the reader can see
- Known-good end state in under five minutes when that's the brief

## How-to

Assumes they already know the product. A recipe.

- When to use this / the problem
- Prerequisites and access
- Steps to the outcome
- What to do if it fails (runbook: rollback + who to escalate)

## Reference

Describes the machine. Structure follows the product, not a task.

- Accurate, complete, same shape on every entry
- Request/response, flags, errors, limits — examples of the shape
- No "first install X" lesson; link to a tutorial or how-to

## Explanation

A discussion. Context, design, trade-offs, how pieces connect.
Not steps. Not an API list.

## Map

One page per domain someone will change. It compresses finished work into the
shape that is true now: not a history, not a spec. Cite the code that owns each
fact; when the page and the code disagree, the code wins and the page says so.

- **Status line first:** `verified <date> @ <commit>`, `unverified` or `stale`.
  Mark `verified` only after checking the claims against the code at that
  revision.
- What it is: the product name and the code name when they differ
- Why this shape: the decisions that still bind, each with why and when to
  revisit
- Owners: the key `path` and `symbol` for each part
- Connected to: what it uses, what uses it, and look-alikes it must not be
  confused with
- If you change this: **Hits** (first order) and **Does not hit** (the obvious
  neighbor that is the wrong one). Add consumers outside the repo when known;
  they leave no trace in it.
- State of parts: **live**, **leftover** (still present, no longer the main
  path) or **ghost** (named or documented but not wired; do not build on it)

A cold reader should get the domain from one page. Split a page that outgrows
that by sub-domain.

## README

- What this is and why it exists
- Quick start (tutorial fragment)
- Links: how-to, reference, contributing — don't inline them

## Split, then link

| Failure                             | Do                       |
| ----------------------------------- | ------------------------ |
| how-to opens with "what is X"       | link an explanation      |
| tutorial offers three install paths | pick one                 |
| reference walks a use case          | that's a how-to; link it |
| architecture has kubectl steps      | that's a runbook         |
