---
name: ui
description: Visible interface work, before and after the code - agrees direction, tokens, states and copy first, then checks the running page in a browser for dead controls, missing states, small screens and accessibility. Use with code for any task that adds or reshapes a page, screen or component, and for "design the UI", "check the UI", "is this accessible".
---

# ui

## 1. Before the code (main session)

- Small change in an existing design: follow its tokens and components, skip to §3.
- Existing design with no contract: take tokens, components and layout rules from the code and
  name the file each came from. Invent no new ones.
- New design: ask for the purpose, the audience, the tone, one thing to remember, and limits
  (brand, platform, stack). Offer 2 or 3 clearly different directions, one line each. The user
  picks.
- Write the result to `docs/ui-contract.md`, one per project:
  - components and icons; spacing scale; 3 or 4 type roles; color roles, with what the accent is
    for; contrast floor (WCAG AA: 4.5:1 for text, 3:1 for large text and controls);
  - the states of each surface (§2); the text of main actions, empty states and errors.

## 2. What to build (coder)

- Every state, not only the happy one:
  - data view: loading, empty, error, partial, full
  - form: idle, busy, invalid, sent, failed
  - action: enabled, disabled, busy, and a confirm step when it destroys something
- Buttons say what they do ("Save invoice", not "Submit"). An error names the field and how to
  fix it.
- Use the contract's tokens. No hard-coded color, spacing or type value beside them.
- Use native elements and real labels. Everything works from the keyboard, with visible focus.
- Respect reduced motion. Content never depends on an animation to appear.

## 3. Check the running page (main session)

Run the app and use a browser tool: the built-in browser, or the project's Playwright. Look at
each changed surface at 320 px and at desktop width, in its key states: empty, error, long text.
A blank or half-loaded screenshot does not count; take it again.

Must fix:

- a control that does nothing, only logs, or shows success with nothing sent
- placeholder text; invented reviews, numbers or customers
- a required state that is missing
- sideways scroll, overlap or cut text at 320 px
- contrast under the floor; meaning carried by color alone
- an action the keyboard cannot reach; focus that is invisible or hidden
- a control with no accessible name; an input with no label; a target under 24×24 px
- an error in the console

Should fix: values outside the contract, vague button text. Taste is only Nice to have.

- Fixes go through `code`. A fix counts only on a new screenshot.
- An automated accessibility scan covers only part of this list. Say what it covered.
- With no browser, report each rendered check as not checked, never as a pass. A screen reader
  pass stays manual: say so.
