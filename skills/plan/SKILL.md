---
name: plan
description: Plans a task before any edit - a detailed quiz in rounds, a short plan with testable requirements, then the user's approval. Use only when the user asks for it, such as "/plan", "make a plan", "plan this first", "let's plan". Not for a plain request to build or fix something.
---

# plan

The main session runs this skill. No code, tests or config are written before approval.

## 1. Read first

- Read what the request touches: project context, the code involved, earlier plans in
  `docs/plans/`. Never ask what the repo, a tool or a source can answer.
- Send outside facts that a choice depends on (library, API, limits) to `research` before the
  question that needs them.
- Push back on any part of the request that its goal does not justify.

## 2. Quiz in rounds

- Ask up to 4 questions per round. Hold back a question that depends on another open answer.
- Goals first: purpose, users, done criteria, business rules, out of scope, constraints.
- Then technical: data and its shape, interfaces, failure paths, expected load, test levels,
  risks, rollout. Ask only the topics that matter for this task.
- Give each question a recommended option and its basis: an earlier decision, how the repo
  already does it, a proven fact, or the smallest option.
- Say so when an answer conflicts with the code or with an earlier answer. Propose a precise
  term when a word is vague.
- Repeat until no open point is left that would change what gets built.

## 3. Write the plan

Use only the sections that have content:

```
# <title>
## Goal              one or two sentences
## Out of scope
## Requirements
- R1: <behavior or measurable limit>
  - tests: <level and cases, with edge cases and failure paths>   or   none, <why>
  - needs: <ids> | none
## Design            interfaces, data, the decisions made and why
## Tests that change existing tests this breaks or reworks, with the reason
## Risks             each with what limits it
## Assumptions       what the user did not decide
```

- A requirement is testable, and is a thin slice that works on its own, not a layer.
- Requirements come in execution order. When two sides share an interface, the contract comes
  first as its own item.
- A change to stored data, a public interface, auth or deployment names in Risks its rollback
  step, its compatibility window, its deploy order and what a rollback cannot undo.
- For work without code, drop the test lines and give each item a check instead.

## 4. Check it yourself

Fix the plan until each line holds:

- Each quiz answer is in the plan, and nothing is there that nobody asked for.
- Each file, function and command the plan names exists, or an item creates it.
- Each outside call names its failures and what happens then.
- Each new part is reached by a real caller.
- Nothing is left to the coder: no "TBD", "as needed" or "handle edge cases".

## 5. Approval

- Propose the plan in plan mode when the host has it, else as a message with one question:
  approve, change or drop. An open question goes to one more round first.
- On a change, fix the named part and propose again.
- After approval, cut the task branch (`code`, part B) and commit the plan as
  `docs/plans/<branch>.md`. Outside a git repo, save the file without a commit.
- Go on with `code`, unless the user asked for the plan only.

## 6. Changes during the work

A requirement that changes needs the user's yes. Add it under a new id and mark the old line
`(replaced by R<n>)`. Update every other plan line it makes false.
