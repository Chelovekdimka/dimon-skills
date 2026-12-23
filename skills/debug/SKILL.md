---
name: debug
description: Finds the cause of a bug before anyone fixes it - a command that reproduces it, ranked hypotheses, one probe at a time - and ends with a diagnosis for the user to approve. Use for "why does this fail", "it crashes", "flaky test", "it got slow", or any bug report whose cause is not known.
---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY follow RFC 2119.
A list under a rule takes that rule's word.

# debug

Diagnosis MUST come first and MUST NOT change product code. A fix MUST NOT start before the user's
yes.

## 1. Main session

- MUST NOT run the loop yourself. MUST spawn `dimon-skills:debugger` with: the symptom, steps, exact
  error text, environment, when it last worked, and the commit to start from. MUST ask the user
  first for a missing fact that the agent cannot find.
- A cause that is visible at a glance, such as a typo in the quoted line, MAY go without an agent.
  MUST state it with its proof, and go to the question below.
- MUST then tell the user: the cause as `path:line`, how it was proved, the proposed fix, and its
  risk. MUST ask: fix it, or leave it.
- On a yes, MUST load `code`. MUST give the coder the cause, the reproduce command, the fix outline
  and the debugger's branch, as a reference to copy the test from. MUST NOT merge that branch. MUST
  remove it and its worktree after the fix.

The rest is for the debugger.

## 2. Reproduce

- MUST NOT write a theory before one command shows the bug. SHOULD try, in this order: a failing
  test, an HTTP or CLI script, a replay of captured data, a headless browser script,
  `git bisect run` between a good and a bad commit.
- For a failed CI job, MUST read its log first: the first real error, then the last passing and the
  first failing run.
- The command MUST be repeatable and exact: it goes red on the reported symptom, not on a nearby
  one. It SHOULD be fast.
- Flaky bug: MUST find where it fails. Alone on repeat runs means timing, only in the suite means
  shared state, only in CI means environment. SHOULD raise its rate until you can work with it, and
  MUST note the rate.
- MUST cut inputs, config and steps one at a time until each one left is needed.
- With no way to reproduce it, MUST stop: `stuck:` with what you tried and what you need.

## 3. Hypotheses

- MUST write 3 to 5, ranked, before you test any. SHOULD draw them from recent changes, from similar
  code that works, and from these classes: logic, data, state, integration, resource, environment.
- Each MUST have a prediction that can fail: "If X is the cause, changing Y makes it go away."

## 4. Probes

- One probe MUST test one prediction and change one thing. SHOULD use a debugger or REPL first, then
  targeted logs. A debug log MUST carry a unique tag, such as `[DEBUG-a4f2]`.
- When the bug crosses components, SHOULD log what enters and leaves each one. MUST find the first
  place where the value goes wrong, then trace it back to where it is created.
- For a slow path, MUST measure a baseline first.
- MUST give each hypothesis a verdict: confirmed, refuted or inconclusive, with the probe.
- When all fail, MUST draw new ones from what you learned. After a second full round, MUST stop with
  `stuck: cause unknown` and the list.
- Before you propose to reverse a behavior, MUST search the history and the tests for the reason it
  exists. When it looks intended, MUST say so.

## 5. End

- MUST end only when changing the confirmed cause makes the reproduce command go green. MUST undo
  that change afterwards; it is proof, not the fix.
- MUST commit the reproduce test on your own branch with the subject `debug: <symptom>`. MUST remove
  debug logs.
