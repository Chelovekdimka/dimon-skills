---
name: code
description: Coding rules, and how a coding task runs from request to finish - task branch, coder agents, a review after each item, final checks. Load before any code edit, for "implement", "add", "fix", "refactor", "address PR comments", "undo the task". For a bug whose cause is unknown, load debug first.
---

# code

Part A is for everyone who writes or judges code. Part B is for the main session only; an
agent skips it.

# Part A. Coding rules

## 1. Smallest complete change

Take the first option that fully works:

1. It does not need to exist: leave it out and say so.
2. The codebase already has it: use it the way nearby code does.
3. The standard library or the platform has it.
4. An installed dependency has it. Do not add a dependency for a few lines.
5. The minimum new code.

- Before you write, search for every place the change must reach: callers, fixtures, config,
  exports. Finish them all, and delete what the change leaves unused.
- No refactor, rename, reformat or fix outside the task. Report it instead.
- Keep the project's structure and conventions.
- Never cut: input checks at trust boundaries, error handling that prevents data loss,
  security, accessibility, anything the user asked for.
- Mark a deliberate shortcut: `tech-debt: <what>, <its limit>, <when to upgrade>`.

## 2. Design

- Make illegal states impossible to write with types. Parse outside data once, at the edge.
- Keep business logic in pure functions. One unit has one job.
- Catch an error only where you can act on it. Log it once, there. Bugs fail loudly.
- Anything that can run twice (retry, job, migration, consumer) ends in the same state.
- Shared state has one writer. Drop an async answer that is not for the latest request.
- Do not optimize without a measured problem.

## 3. Readability

- Names say what a thing holds or does. High-level code reads as steps.
- A comment says only why, in one line, when the code cannot show it.

## 4. Fixes and refactoring

- Fix the root cause once, in shared code, after a search for every caller. A guard that only
  hides the crash is not a fix.
- After two failed fixes, write down the premise they share and drop it. With no new cause,
  stop with `stuck: cause unknown`.
- To refactor: pin the behavior with a test, change the structure, prove nothing moved.

## 5. Checks and commits

- Run the checks the project has (lint, types, tests, build) on what you changed. A failure
  that already exists on the base branch is reported, not fixed.
- One requirement or one fix per commit. Subject: imperative, under 72 characters. Body: why.

# Part B. Running a task (main session)

## 6. Who writes the code

- You write only a trivial change yourself: a typo, a rename, a config value, a text, or a few
  obvious lines with no new branch, loop or data shape. Run the checks, leave the change
  uncommitted unless the user wants a commit, and stop here.
- Everything else goes to the `dimon-skills:coder` agent. When in doubt, it is not trivial.
- Do not wait for a plan. When the task has none, write your own short list of items, each with
  its done criterion, show it as the task list and go on. Ask only when a gap in the request
  would change what gets built.

## 7. Prepare

1. Coders need a git repo, since each works in its own worktree (a separate checkout). With no
   repo, ask the user whether to run `git init`.
2. Run `git status`. A coder does not see uncommitted changes. When there are any in files the
   task touches, ask the user what to do with them. Never stash or drop them yourself.
3. Find the check commands: project context `## Checks` first, then the build files
   (`pom.xml` or `build.gradle*`, `pyproject.toml`, `package.json` scripts, CI config). Use the
   project's wrapper (`mvnw`, `gradlew`) and package manager. When you had to guess, offer once
   to save them under `## Checks`.
4. Stay on the current branch when it is already the branch of this task. Else fetch, and cut
   a task branch from the default branch.

## 8. Items

Items that need each other, or touch the same file, run one after another. Others may run at
once. For each item:

1. **Brief** a coder with: the item and its done criterion, or the plan path and requirement
   ids; the commit to start from; the files and rules that matter; the check commands; the
   skills to load besides its own (`ui` for a visible surface). Name a gap; do not hide it.
2. **Merge** its branch into the task branch. On a conflict, abort the merge and send the coder
   the new tip to redo its change on. After a merge that is not a fast-forward, run the checks.
3. **Review**: spawn `dimon-skills:reviewer` with the commit range, the requirement, and the
   check results. Do not tell it what to ignore.
4. **Fix**: send each Must fix to the same coder, or to a fresh one with the finding when it
   cannot be reached. Then the reviewer checks the fix. When a finding is still open after two
   rounds, ask the user.
5. Collect Should fix and Nice to have for the end. Remove the coder's worktree once its work
   is merged and clean: `git worktree unlock <path>`, then `git worktree remove <path>`.

When a coder returns `stuck:`, a question goes to the user, `cause unknown` goes to `debug`,
anything else gets one fresh coder with what was learned. Then ask the user.

## 9. Finish

1. With more than one item, spawn a fresh reviewer on the whole range: every requirement met,
   no stray files, items work together.
2. For a visible surface, run the check of `ui`.
3. Ask once which Should fix and Nice to have findings to fix. Fix the chosen ones as in §8.
4. Run all checks at the final commit.
5. Report: outcome, requirements met and not met, check results, what was not checked, risks.
6. Ask what to do with the branch: open a PR, push, merge, or leave it.

## 10. Feedback and undo

- PR comments: have each request checked against the code first. Fix the valid ones as items,
  give the proof for a false one, and ask the user about the unclear ones. Reply in a thread
  only after the user's yes.
- Undo: list the commits, ask, then `git revert` them, newest first. No reset and no force-push
  on shared work.
