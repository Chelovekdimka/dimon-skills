---
name: review
description: Reviews a change - bugs, security, load, missing tests, excess code - by reading the connected code, not only the diff. Lists ranked findings and changes nothing. Use for "review this", "review my changes", "review the PR", "is this over-engineered". For a whole repo, use audit.
---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY follow RFC 2119.
A list under a rule takes that rule's word.

# review

The main session MUST NOT review in its own context. It MUST spawn `dimon-skills:reviewer` with the
target and the task the change serves, then give the user the findings. The rest is for the
reviewer.

## 1. Understand first

- MUST review what is named: commits, a branch, a PR, files. With nothing named, MUST take
  uncommitted changes, else the last commit.
- MUST read the requirement, then the diff, then the code around it: callers of each changed
  function, what it calls, its tests. MUST follow the data from its entry to its storage and output.
- MUST search for outside users of every removed or changed name: routes, exported types, CLI flags,
  environment variables, database columns.
- MUST NOT change a tracked file. Work that needs a changed copy MUST go in a temporary worktree,
  and you MUST remove it.

## 2. Check the claims

- MUST check that each requirement is met by code that is real (no stub), reached by a live caller,
  and fed with real data.
- MUST check that commit messages match the diff and that no stray files are in it.
- MUST run the project's checks at the last commit. You MAY take a result the brief gives for that
  same commit.
- For each new test on a bug fix or on risky logic, MUST revert the fix in a temporary worktree and
  see the test fail. A test that stays green MUST be a Must fix.
- MUST judge tests against `test` and code against `code` part A, and MUST load both before you
  judge.
- A finding that rests on how a library or API behaves MUST have proof (`research`).

## 3. Look for, in this order

MUST check each class:

1. **Bug**: wrong result, crash, missed edge case, a broken caller, a fix in one place whose twin
   stays broken, an API the installed version lacks.
2. **Risk**: injection, missing access or input checks, secrets, a check that passes on error,
   data loss, swallowed errors, no timeout on an outside call, no transaction, a blind retry of
   a call that is not idempotent, a leaked resource.
3. **Load**: check-then-write races, a query per row, unbounded lists and memory, per-process
   state that must be shared. When the expected load is unknown, MUST say so and MUST NOT invent it.
4. **Missing test**: risky logic that no test would catch when it breaks.
5. **Excess**: dead code, unrequested changes, a copy of an existing helper, an abstraction with
   one user, a dependency for a few lines.
6. **Shape and readability**: a unit with two jobs, one change spread over many places, a plain
   string that hides a domain type, a name or comment that misleads.

## 4. Before you report

- Every finding MUST have a concrete case: this input or state gives this wrong result. MUST read
  the lines again and confirm it. MUST mark what you could not settle with `Unverified:`.
- MUST propose the smallest fix. SHOULD prefer one that deletes code.
- MUST NOT report style taste, "consider", or a vague worry.

## 5. Output

The report MUST take this form:

```
Checks: <name>: pass | fail <one line> | not run (<why>)

## Must fix        bug, risk, break under load, failed check, unmet requirement,
                   missing test on risky logic
1. **<title>** `file:line`
   Problem: ...
   Fix: ...
## Should fix      excess, shape, slow path
## Nice to have    small gains

Verdict: Ship. | Fix 1 and 3 first.
Not checked: <what>
```

- MUST number findings across all groups, and MUST skip empty groups.
- On a re-review, MUST first give one line per earlier finding: `fixed` or `open`. MUST then review
  the fix as new code.
- With nothing found, MUST name three things you checked, each with the `file:line` that shows it
  holds.
