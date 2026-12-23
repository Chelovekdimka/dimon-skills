---
name: test
description: Test rules with strict TDD - a failing test before the code for every requirement, the right test level, independent expected values, deterministic tests. Load before you write, change or judge a test, or for "write tests", "TDD", "why is this test flaky".
---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY follow RFC 2119.
A list under a rule takes that rule's word.

# test

## 1. The TDD loop

For every requirement and every bug, MUST take these steps, one test at a time:

1. Write the test. Run it. See it fail for the expected reason, not on a typo or an import.
2. Make the smallest change that passes it.
3. Clean up with the tests green. Then write the next test.

- When a test passes on its first run, MUST break the code it covers, see it fail, and undo the
  break. For a test written after a fix, the break MUST be the old code.
- An exception MUST be recorded with its reason, in the plan or in the report:
  `tests: none, <why>`. It MAY cover only pure layout, copy, config and generated code. "Hard to
  test" MUST NOT count as a reason: MUST move the logic into a unit a test can call.
- For legacy code with no tests, MUST first pin what it does now with a characterization test, and
  MUST name it as one.

## 2. Level

- MUST use the lowest level that can prove the behavior. SHOULD have many unit, some integration
  and few e2e tests.
- unit: SHOULD cover one unit or a small cluster, with real collaborators. MUST double only what is
  remote, slow, random or has side effects.
- integration: MUST use one real part at a time (database, files, another service).
- e2e: MUST cover main user journeys only.
- A bug that only a high-level test finds MUST also get a low-level test.

## 3. Cases

- Each requirement MUST get a test for its happy path, each edge case (empty, zero, one, last,
  limits and the values just past them, rounding, time zones) and each failure path (bad input,
  missing dependency, failing call).
- Conditions that interact SHOULD get a decision table. States SHOULD get one test per valid and
  per rejected transition.

## 4. What a good test looks like

- MUST call the public interface and check what the caller sees. MUST NOT test private methods or
  the order of internal calls.
- Its expected value MUST be a literal, a worked example or the spec. It MUST NOT be computed the
  way the code does it.
- Its name MUST state the behavior. It SHOULD check one condition: arrange, act, assert.
- A "finds nothing" test MUST have a twin on the same data that finds something.
- Test data MUST give fields of one type different values, so a swapped field fails.
- MUST NOT assert exact message wording, unless the requirement fixes that text.
- MUST find UI elements by role and name, then label, then text, then test id. MUST NOT use a CSS
  class or a DOM path.
- Production code MUST NOT have a method that only tests call.

## 5. Deterministic

- MUST NOT use a sleep as a wait, the real clock, unseeded random, the network, or test order.
- A test MUST create its own data. It MUST clean it up, or run in a transaction or a fresh store.

## 6. Existing tests

- MUST change an existing test only when the requirement changes its behavior. MUST say which and
  why.
- Any other test that turns red MUST count as a bug in your change: MUST fix the code, not the test.
- MUST NOT delete, skip or loosen a test to get a pass.

## 7. Usual tools

The project's own setup MUST win. With none, SHOULD use: for Java or Kotlin, JUnit 5, with
Testcontainers for a real database; for Python, pytest; for frontend, the runner that fits the
bundler (Vitest for Vite) with Testing Library, and Playwright for e2e.
