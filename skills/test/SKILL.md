---
name: test
description: Test rules with strict TDD - a failing test before the code for every requirement, the right test level, independent expected values, deterministic tests. Load before you write, change or judge a test, or for "write tests", "TDD", "why is this test flaky".
---

# test

## 1. The TDD loop

For every requirement and every bug, one test at a time:

1. Write the test. Run it. See it fail for the expected reason, not on a typo or an import.
2. Make the smallest change that passes it.
3. Clean up with the tests green. Then write the next test.

- A test that passes on its first run proves nothing yet: break the code it covers, see it
  fail, undo the break. For a test written after a fix, the break is the old code.
- The only exceptions are recorded with a reason, in the plan or in the report:
  `tests: none, <why>`. They fit pure layout, copy, config and generated code. "Hard to test" is
  not a reason: move the logic into a unit a test can call.
- Legacy code with no tests: first pin what it does now with a characterization test, and name
  it as one.

## 2. Level

- Use the lowest level that can prove the behavior: many unit, some integration, few e2e.
- unit: one unit or a small cluster, with real collaborators. Double only what is remote, slow,
  random or has side effects.
- integration: one real part at a time (database, files, another service).
- e2e: main user journeys only.
- A bug that only a high-level test finds also gets a low-level test.

## 3. Cases

- Each requirement gets its happy path, each edge case (empty, zero, one, last, limits and the
  values just past them, rounding, time zones) and each failure path (bad input, missing
  dependency, failing call).
- Conditions that interact get a decision table. States get one test per valid and per rejected
  transition.

## 4. What a good test looks like

- It calls the public interface and checks what the caller sees. No private methods, no order
  of internal calls.
- Its expected value is a literal, a worked example or the spec, never computed the way the
  code does it.
- Its name states the behavior. It checks one condition: arrange, act, assert.
- A "finds nothing" test has a twin on the same data that finds something.
- Test data gives fields of one type different values, so a swapped field fails.
- It does not assert exact message wording, unless the requirement fixes that text.
- UI elements are found by role and name, then label, then text, then test id. Never by CSS
  class or DOM path.
- Production code has no method that only tests call.

## 5. Deterministic

- No sleep as a wait, no real clock, no unseeded random, no network, no dependence on order.
- A test creates its own data and cleans it up, or runs in a transaction or a fresh store.

## 6. Existing tests

- Change an existing test only when the requirement changes its behavior. Say which and why.
- Any other test that turns red is a bug in your change: fix the code, not the test.
- Never delete, skip or loosen a test to get a pass.

## 7. Usual tools

The project's own setup wins. With none: Java or Kotlin, JUnit 5, with Testcontainers for a
real database; Python, pytest; frontend, the runner that fits the bundler (Vitest for Vite) with
Testing Library, and Playwright for e2e.
