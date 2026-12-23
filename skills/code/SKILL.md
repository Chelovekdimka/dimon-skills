---
name: code
description: Coding rules, and how a coding task runs from request to finish - task branch, coder agents, a review after each item, final checks. Load before any code edit, for "implement", "add", "fix", "refactor", "address PR comments", "undo the task". For a bug whose cause is unknown, load debug first.
---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY follow RFC 2119.
A list under a rule takes that rule's word.

# code

Everyone who writes or judges code MUST follow part A. Part B is for the main session only; an
agent MUST skip it.

# Part A. Coding rules

## 1. Smallest complete change

MUST take the first option that fully works:

1. It does not need to exist: leave it out and say so.
2. The codebase already has it: use it the way nearby code does.
3. The standard library or the platform has it.
4. An installed dependency has it.
5. The minimum new code.

- MUST NOT add a dependency for a few lines.
- Before you write, MUST search for every place the change must reach: callers, fixtures, config,
  exports. MUST finish them all, and MUST delete what the change leaves unused.
- MUST NOT refactor, rename, reformat or fix anything outside the task. MUST report it instead.
- MUST keep the project's structure and conventions.
- MUST NOT cut: input checks at trust boundaries, error handling that prevents data loss,
  security, accessibility, anything the user asked for.
- MUST mark a deliberate shortcut: `tech-debt: <what>, <its limit>, <when to upgrade>`.

## 2. Design

- SHOULD make illegal states impossible to write with types. MUST parse outside data once, at the
  edge.
- SHOULD keep business logic in pure functions. One unit MUST have one job.
- MUST catch an error only where you can act on it, and MUST log it once, there. A bug SHOULD fail
  loudly.
- Anything that can run twice (retry, job, migration, consumer) MUST end in the same state.
- Shared state MUST have one writer. MUST drop an async answer that is not for the latest request.
- MUST NOT optimize without a measured problem.

## 3. Readability

- A name MUST say what a thing holds or does. High-level code SHOULD read as steps.
- A comment MUST say only why, in one line, when the code cannot show it.

## 4. Fixes and refactoring

- MUST fix the root cause once, in shared code, after a search for every caller. A guard that only
  hides the crash MUST NOT count as a fix.
- After two failed fixes, MUST write down the premise they share and drop it. With no new cause,
  MUST stop with `stuck: cause unknown`.
- To refactor, MUST pin the behavior with a test, change the structure, then prove nothing moved.

## 5. Checks and commits

- MUST run the checks the project has (lint, types, tests, build) on what you changed. A failure
  that already exists on the base branch MUST be reported and MUST NOT be fixed.
- A commit MUST hold one requirement or one fix. Its subject MUST be imperative and under 72
  characters. Its body SHOULD say why.

# Part B. Running a task (main session)

## 6. Who writes the code

- You MAY write only a trivial change yourself: a typo, a rename, a config value, a text, or a few
  obvious lines with no new branch, loop or data shape. MUST run the checks, MUST leave the change
  uncommitted unless the user wants a commit, and MUST stop here.
- Everything else MUST go to the `dimon-skills:coder` agent. A change in doubt MUST count as not
  trivial.
- MUST NOT wait for a plan. When the task has none, MUST write your own short list of items, each
  with its done criterion, show it as the task list and go on. MUST ask only when a gap in the
  request would change what gets built.

## 7. Prepare

1. Coders need a git repo, since each works in its own worktree (a separate checkout). With no
   repo, MUST ask the user whether to run `git init`.
2. MUST run `git status`. A coder does not see uncommitted changes. When there are any in files the
   task touches, MUST ask the user what to do with them. MUST NOT stash or drop them yourself.
3. MUST find the check commands: project context `## Checks` first, then the build files
   (`pom.xml` or `build.gradle*`, `pyproject.toml`, `package.json` scripts, CI config). MUST use
   the project's wrapper (`mvnw`, `gradlew`) and package manager. When you had to guess, SHOULD
   offer once to save them under `## Checks`.
4. MUST stay on the current branch when it is already the branch of this task. Else MUST fetch,
   and cut a task branch from the default branch.

## 8. Items

Items that need each other, or touch the same file, MUST run one after another. Others MAY run at
once. For each item:

1. **Brief**: MUST give a coder the item and its done criterion, or the plan path and requirement
   ids; the commit to start from; the files and rules that matter; the check commands; the skills
   to load besides its own (`ui` for a visible surface). MUST name a gap and MUST NOT hide it.
2. **Merge**: MUST merge its branch into the task branch. On a conflict, MUST abort the merge and
   send the coder the new tip to redo its change on. After a merge that is not a fast-forward,
   MUST run the checks.
3. **Review**: MUST spawn `dimon-skills:reviewer` with the commit range, the requirement, and the
   check results. MUST NOT tell it what to ignore.
4. **Fix**: MUST send each Must fix to the same coder, or to a fresh one with the finding when it
   cannot be reached. The reviewer MUST then check the fix. When a finding is still open after two
   rounds, MUST ask the user.
5. **Close**: MUST collect Should fix and Nice to have for the end. MUST remove the coder's
   worktree once its work is merged and clean: `git worktree unlock <path>`, then
   `git worktree remove <path>`.

When a coder returns `stuck:`, a question MUST go to the user, and `cause unknown` MUST go to
`debug`. Anything else MUST get one fresh coder with what was learned; when that fails too, MUST ask
the user.

## 9. Finish

1. With more than one item, MUST spawn a fresh reviewer on the whole range: every requirement met,
   no stray files, items work together.
2. For a visible surface, MUST run the check of `ui`.
3. MUST ask once which Should fix and Nice to have findings to fix. MUST fix the chosen ones as in
   §8.
4. MUST run all checks at the final commit.
5. MUST report: outcome, requirements met and not met, check results, what was not checked, risks.
6. MUST ask what to do with the branch: open a PR, push, merge, or leave it.

## 10. Feedback and undo

- PR comments: MUST have each request checked against the code first. MUST fix the valid ones as
  items, give the proof for a false one, and ask the user about the unclear ones. MUST NOT reply in
  a thread before the user's yes.
- Undo: MUST list the commits, ask, then `git revert` them, newest first. MUST NOT reset or
  force-push shared work.
