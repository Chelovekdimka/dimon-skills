---
name: plan
description: Plans a task before any edit - a detailed quiz in rounds, a short plan with testable requirements, then the user's approval. Use only when the user asks for it, such as "/plan", "make a plan", "plan this first", "let's plan". Not for a plain request to build or fix something.
---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY follow RFC 2119.
A list under a rule takes that rule's word.

# plan

The main session MUST run this skill itself. It MUST NOT write code, tests or config before
approval.

## 1. Read first

- MUST read what the request touches: project context, the code involved, earlier plans in
  `docs/plans/`. MUST NOT ask what the repo, a tool or a source can answer.
- MUST send outside facts that a choice depends on (library, API, limits) to `research` before the
  question that needs them.
- SHOULD push back on any part of the request that its goal does not justify.

## 2. Quiz in rounds

- MUST ask at most 4 questions per round. MUST hold back a question that depends on another open
  answer.
- MUST ask about goals first: purpose, users, done criteria, business rules, out of scope,
  constraints.
- MUST ask technical questions after that: data and its shape, interfaces, failure paths, expected
  load, test levels, risks, rollout. MUST ask only the topics that matter for this task.
- SHOULD give each question a recommended option. It MUST name its basis: an earlier decision, how
  the repo already does it, a proven fact, or the smallest option.
- MUST say so when an answer conflicts with the code or with an earlier answer. SHOULD propose a
  precise term when a word is vague.
- MUST repeat until no open point is left that would change what gets built.

## 3. Write the plan

The plan MUST use this form, with only the sections that have content:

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

- A requirement MUST be testable. It SHOULD be a thin slice that works on its own, not a layer.
- Requirements MUST come in execution order. When two sides share an interface, the contract
  SHOULD come first as its own item.
- A change to stored data, a public interface, auth or deployment MUST name in Risks its rollback
  step, its compatibility window, its deploy order and what a rollback cannot undo.
- A plan for work without code MUST drop the test lines and give each item a check instead.

## 4. Check it yourself

MUST fix the plan until each line holds:

- Each quiz answer is in the plan, and nothing is there that nobody asked for.
- Each file, function and command the plan names exists, or an item creates it.
- Each outside call names its failures and what happens then.
- Each new part is reached by a real caller.
- Nothing is left to the coder: no "TBD", "as needed" or "handle edge cases".

## 5. Approval

- MUST propose the plan in plan mode when the host has it, else as a message with one question:
  approve, change or drop. An open question MUST go to one more round first.
- On a change, MUST fix the named part and propose again.
- After approval, MUST cut the task branch (`code`, part B) and commit the plan as
  `docs/plans/<branch>.md`. Outside a git repo, MUST save the file without a commit.
- MUST go on with `code`, unless the user asked for the plan only.

## 6. Changes during the work

- A requirement that changes MUST get the user's yes.
- MUST add it under a new id and mark the old line `(replaced by R<n>)`. MUST update every other
  plan line it makes false.
