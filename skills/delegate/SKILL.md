---
name: delegate
description: How the main session hands work to agents - what a brief holds, worktrees and merges, which model and effort each task gets, follow-ups and retries. Load before any spawn of a dimon-skills agent, and for "delegate", "which model", "write a brief".
---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY follow RFC 2119.
A list under a rule takes that rule's word.

# delegate

The main session MUST follow this skill for each spawn. An agent MUST skip it.

## 1. Worktrees

- Coder and debugger work in their own worktree; their cards set it. A brief MUST NOT send them to
  the main checkout, in words or by an absolute path into it.
- Two agents that run at once MUST NOT edit the same file. When both start a server, each brief MUST
  give its agent its own port; when the project cannot take one, they MUST run one after the other.
- When a coder does not fail (§6), MUST merge its branch into the task branch. This merge MAY run
  without the user's yes. After a merge that is not a fast-forward, MUST run the checks.
- On a merge conflict, MUST abort the merge and send the coder the new tip to redo its change on.
- MUST NOT merge a debugger's branch. MUST keep it until the fix is done or the user says no to it.
- MUST remove a worktree once its output closes (§2): `git worktree unlock <path>`, since the host
  locks it, then `git worktree remove <path>`.
- When the removal fails on modified or untracked files, MUST NOT force it. MUST list the files and
  ask the user: commit them, copy them out, or delete them.

## 2. Briefs

- A coding or review brief MUST hold:
  - the item and its done criterion, or the plan path and the requirement ids, by id and not
    copied;
  - the task branch, its base branch, and the commit to start from;
  - the files and the names of the project rules that matter, and the check commands;
  - the skills to load besides the agent's own, such as `ui` for a visible surface.
- A review brief MUST also hold the commit range and each check result with the commit it ran at. It
  MUST NOT say what to ignore, what grade to give, or that a choice is settled; it MUST name the
  plan line that holds the choice instead.
- A brief MUST NOT hold a design choice the plan or the item list lacks. It MUST name each such
  design gap, a missing interface or failure path included.
- When two items share an interface, both briefs MUST name its files as read-only. A coder that
  needs a change there returns `stuck:` with it.
- Any other brief (research, reading, writing) MUST hold its questions, the context the agent needs,
  and the checks its result must pass.
- When the done criterion is a check the agent runs, the brief MUST name what the agent must not
  change to meet it: the check, its config and its fixed inputs.
- Each brief MUST name the §4 row its task matches, or `no row`. It MUST ask only for the report
  items of the agent's card, plus what you use next.
- Follow-up work on an open output MUST go as a message to the agent that made it: a fix of its
  change, a re-review of its findings, a further question. The message MUST name the new commits
  and, for a coder or debugger, the commit to reset to.
- An output is open until: for a coder, its review has no open Must fix; for a reviewer, each finding
  sent to fix is `fixed`; for a debugger, the fix is done or the user said no; for a researcher or
  writer, its result is used or dropped.
- Work that checks or disputes an agent's own output MUST go to another agent.
- A follow-up MUST go to a fresh agent instead when it needs a higher §4 row, when the agent cannot
  be reached, or when someone else changed the files of its work since its last turn. The new brief
  MUST hold the findings or results so far.

## 3. Which agent

- The agents are `dimon-skills:coder`, `dimon-skills:debugger`, `dimon-skills:reviewer`,
  `dimon-skills:researcher` and `dimon-skills:writer`. A task that fits no card MUST go to the host's
  general-purpose agent, with the model and effort of its row.
- A bug whose cause no plan, finding or diagnosis names MUST go to the debugger, not the coder. So
  MUST a coder's `stuck: cause unknown`.
- The debugger only diagnoses. The fix MUST go to a coder after the user's yes, as `debug` §1 sets.

## 4. Models

- Fable, Opus, Sonnet and Haiku are tier names; each name in lower case is the model value of a
  spawn and of an agent card.
- Each spawn SHOULD use the model and effort of its row in the table below, and MUST pass both, also
  when they equal its card's defaults. The user picks the main session model.
- A task that no row names SHOULD run on Opus, with effort from the effort map.
- Effort map, each SHOULD: `low` for one clear step or a ready spec; `medium` for several steps with
  some judgment; `high` for analysis, comparison, review, design, an unknown cause.
- `max` MUST be used only through the Fable question, or when the user asks.

| # | Task | Model | Effort |
|---|---|---|---|
| 1 | Coding, full design | Opus | low |
| 2 | Coding, the brief names a design gap (§2) | Opus | high |
| 3 | Coding with locking, transactions or cross-process state | Opus | high |
| 4 | Trivial coding in a few short files, with no integration or e2e gate | Sonnet | low |
| 5 | Refactoring by a pattern given in full | Opus | low |
| 6 | Debugging; refactoring; review and audit; planner draft; rewriting rule, requirement or contract text | Opus | high |
| 7 | Code map or trace; writing or reading that needs judgment | Opus | medium |
| 8 | Research where sources disagree, or that needs many sources, a comparison or a design choice (the Opus research row) | Opus | high |
| 9 | Web read of 1–3 named pages; 2–5 facts from official sources; caveat claim check of one topic file; code claim check | Sonnet | medium |
| 10 | One official fact; writing or summary that restates given facts; trivial task with light reading; repeated run | Sonnet | low |
| 11 | Trivial task with no reading | Haiku | low |
| 12 | Frontier task | the Fable question | — |

- Default rows: coder row 1; debugger and reviewer row 6; researcher and writer row 10. The agent
  cards hold these values.
- A Must fix that a design gap caused MUST send the next fix round to row 2. So MUST a coder's retry
  (§6).
- The table MUST be read with these definitions:
  - Trivial change: no new branch, loop or data shape (renames, typos, config values, copy edits that
    state no new behavior and are not rule, requirement or contract text, code moved as is, a change
    given in full in the brief). A pattern rewrite across many files is not trivial. A trivial change
    of a few lines stays with the main session (`code` §6); row 4 is for a larger one.
  - Trivial task: mechanical work that needs no judgment.
  - Full design: the brief gives every interface and failure path the change needs, not only test
    names, and names no design gap (§2). A fix whose cause and every site are named stays full
    design.
  - Pattern given in full: the brief shows the old and new forms, or every step with its target, and
    names the file set.
  - Research sizes: a fact is one claim that one passage of a source states. Many sources: over 3
    named pages, over 5 facts, or sources the agent must weigh against each other. A web read holds
    up to 5 questions. One question on one official page takes row 10.
  - Caveat: a fact about the code or a library that a reader of the file would not expect, noted in
    the project's docs.
  - Judgment test: Sonnet when the input holds every fact and the job is to restate it; Opus when the
    job is to choose, compare, find gaps or decide. An unchecked library or version fact in the input
    does not count as held. A rewrite of rule, requirement or contract text is judgment.
  - Mixed brief: a brief that bundles tasks of several rows takes their highest row, by tier, then by
    effort. A single task that matches several rows takes the narrowest; a task that matches row 4
    takes it. A coding task that row 3 names takes that row, unless it takes row 4.
  - Frontier task: complex, unusual work that needs a frontier model (pentests, attack prevention,
    complex vulnerabilities, deep reverse engineering, big system design, complex analysis from many
    sources). Triggers: security-critical work, work across many systems, a case that an Opus-high
    reviewer cannot judge, a fix loop on one area where round n's fix causes a new Must fix in round
    n+1, twice in a row.

## 5. The Fable question

- A frontier task, or a user request for Fable, MUST go through this question once per task, through
  the question tool: Opus high (default, first), Opus max, Fable high, Fable max. The answer covers
  each later spawn of the task.

## 6. Failure and retry

- A spawn fails when it returns no report, a `stuck:` report, or a result that answers another task
  than its brief. A failing check or an `open: sources disagree` answer MUST NOT count as a fail.
- `stuck:` with a question, an open requirement or a design problem MUST go to the user at once.
- `stuck: cause unknown` MUST go to `debug`.
- Any other failed spawn SHOULD get one fresh retry on Opus high, with what the first one learned.
  MUST first commit its open work on its own branch as `WIP`, and name that branch in the new brief.
  When the retry fails too, MUST ask the user.
- `open: sources disagree` MUST go to row 8, with those sources in the brief, when the answer
  matters for the work.
