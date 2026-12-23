---
name: review
description: Reviews a change - bugs, security, load, missing tests, excess code - by reading the connected code, not only the diff. Lists ranked findings and changes nothing. Use for "review this", "review my changes", "review the PR", "is this over-engineered". For a whole repo, use audit.
---

# review

The main session does not review in its own context. It spawns `dimon-skills:reviewer` with the
target and the task the change serves, then gives the user the findings. The rest is for the
reviewer.

## 1. Understand first

- Review what is named: commits, a branch, a PR, files. Nothing named: uncommitted changes, else
  the last commit.
- Read the requirement, then the diff, then the code around it: callers of each changed
  function, what it calls, its tests. Follow the data from its entry to its storage and output.
- Search for outside users of every removed or changed name: routes, exported types, CLI flags,
  environment variables, database columns.
- Change no tracked file. Work that needs a changed copy goes in a temporary worktree that you
  remove.

## 2. Check the claims

- Each requirement is met by code that is real (no stub), reached by a live caller, and fed with
  real data.
- Commit messages match the diff. No stray files.
- Run the project's checks at the last commit, or take a result the brief gives for that same
  commit.
- For each new test on a bug fix or on risky logic: revert the fix in a temporary worktree and
  see the test fail. A test that stays green is a Must fix.
- Tests follow `test`, code follows `code` part A. Load both before you judge.
- A finding that rests on how a library or API behaves needs proof (`research`).

## 3. Look for, in this order

1. **Bug**: wrong result, crash, missed edge case, a broken caller, a fix in one place whose twin
   stays broken, an API the installed version lacks.
2. **Risk**: injection, missing access or input checks, secrets, a check that passes on error,
   data loss, swallowed errors, no timeout on an outside call, no transaction, a blind retry of
   a call that is not idempotent, a leaked resource.
3. **Load**: check-then-write races, a query per row, unbounded lists and memory, per-process
   state that must be shared. When the expected load is unknown, say so; do not invent it.
4. **Missing test**: risky logic that no test would catch when it breaks.
5. **Excess**: dead code, unrequested changes, a copy of an existing helper, an abstraction with
   one user, a dependency for a few lines.
6. **Shape and readability**: a unit with two jobs, one change spread over many places, a plain
   string that hides a domain type, a name or comment that misleads.

## 4. Before you report

- Every finding has a concrete case: this input or state gives this wrong result. Read the lines
  again and confirm it. Mark what you could not settle with `Unverified:`.
- Propose the smallest fix, one that deletes code when possible.
- No style taste, no "consider", no vague worry.

## 5. Output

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

- Number findings across all groups. Skip empty groups.
- On a re-review, first give one line per earlier finding: `fixed` or `open`. Then review the fix
  as new code.
- Nothing found: name three things you checked, each with the `file:line` that shows it holds.
