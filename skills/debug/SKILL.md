---
name: debug
description: Finds the cause of a bug before anyone fixes it - a command that reproduces it, ranked hypotheses, one probe at a time - and ends with a diagnosis for the user to approve. Use for "why does this fail", "it crashes", "flaky test", "it got slow", or any bug report whose cause is not known.
---

# debug

Diagnosis comes first and changes no product code. A fix starts only after the user's yes.

## 1. Main session

- Do not run the loop yourself. Spawn `dimon-skills:debugger` with: the symptom, steps, exact
  error text, environment, when it last worked, and the commit to start from. Ask the user
  first for a missing fact that the agent cannot find.
- A cause that is visible at a glance, such as a typo in the quoted line, needs no agent. State
  it, with its proof, and go to the question below.
- Then tell the user: the cause as `path:line`, how it was proved, the proposed fix, and its
  risk. Ask: fix it, or leave it.
- On a yes, load `code`. The coder gets the cause, the reproduce command, the fix outline and
  the debugger's branch, as a reference to copy the test from, not to merge. Then remove that
  branch and worktree.

The rest is for the debugger.

## 2. Reproduce

- Write no theory before one command shows the bug. Try, in this order: a failing test, an HTTP
  or CLI script, a replay of captured data, a headless browser script, `git bisect run` between
  a good and a bad commit.
- For a failed CI job, read its log first: the first real error, then the last passing and the
  first failing run.
- Make the command fast, repeatable and exact: it goes red on the reported symptom, not on a
  nearby one.
- Flaky bug: find where it fails. Alone on repeat runs: timing. Only in the suite: shared state.
  Only in CI: environment. Raise its rate until you can work with it, and note the rate.
- Cut inputs, config and steps one at a time until each one left is needed.
- With no way to reproduce it, stop: `stuck:` with what you tried and what you need.

## 3. Hypotheses

- Write 3 to 5, ranked, before you test any. Draw them from recent changes, from similar code
  that works, and from these classes: logic, data, state, integration, resource, environment.
- Each has a prediction that can fail: "If X is the cause, changing Y makes it go away."

## 4. Probes

- One probe tests one prediction and changes one thing. Use a debugger or REPL first, then
  targeted logs with a unique tag, such as `[DEBUG-a4f2]`.
- When the bug crosses components, log what enters and leaves each one. Find the first place
  where the value goes wrong, then trace it back to where it is created.
- For a slow path, measure a baseline first.
- Give each hypothesis a verdict: confirmed, refuted or inconclusive, with the probe.
- When all fail, draw new ones from what you learned. After a second full round, stop with
  `stuck: cause unknown` and the list.
- Before you propose to reverse a behavior, search the history and the tests for the reason it
  exists. When it looks intended, say so.

## 5. End

- Done when changing the confirmed cause makes the reproduce command go green. Undo that change
  afterwards; it is proof, not the fix.
- Commit the reproduce test on your own branch with the subject `debug: <symptom>`. Remove debug
  logs.
