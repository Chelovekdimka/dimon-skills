---
name: ui
description: Visible interface work, before and after the code - agrees direction, tokens, states and copy first, then checks the running page in a browser for dead controls, missing states, small screens and accessibility. Use with code for any task that adds or reshapes a page, screen or component, and for "design the UI", "check the UI", "is this accessible".
---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY follow RFC 2119.
A list under a rule takes that rule's word.

# ui

## 1. Before the code (main session)

- Small change in an existing design: MUST follow its tokens and components. You MAY then skip to §3.
- Existing design with no contract: MUST take tokens, components and layout rules from the code and
  name the file each came from. MUST NOT invent new ones.
- New design: MUST ask for the purpose, the audience, the tone, one thing to remember, and limits
  (brand, platform, stack). MUST offer 2 or 3 clearly different directions, one line each, and MUST
  let the user pick.
- MUST write the result to `docs/ui-contract.md`, one per project, with:
  - components and icons; spacing scale; 3 or 4 type roles; color roles, with what the accent is
    for; contrast floor (WCAG AA: 4.5:1 for text, 3:1 for large text and controls);
  - the states of each surface (§2); the text of main actions, empty states and errors.

## 2. What to build (coder)

- MUST build every state, not only the happy one:
  - data view: loading, empty, error, partial, full
  - form: idle, busy, invalid, sent, failed
  - action: enabled, disabled, busy, and a confirm step when it destroys something
- A button MUST say what it does ("Save invoice", not "Submit"). An error MUST name the field and how
  to fix it.
- MUST use the contract's tokens. MUST NOT hard-code a color, spacing or type value beside them.
- SHOULD use native elements, and MUST use real labels. Everything MUST work from the keyboard, with
  visible focus.
- MUST respect reduced motion. Content MUST NOT depend on an animation to appear.

## 3. Check the running page (main session)

- MUST run the app and use a browser tool: the built-in browser, or the project's Playwright.
- MUST look at each changed surface at 320 px and at desktop width, in its key states: empty, error,
  long text.
- A blank or half-loaded screenshot MUST NOT count. MUST take it again.

Each of these MUST be a Must fix finding:

- a control that does nothing, only logs, or shows success with nothing sent
- placeholder text; invented reviews, numbers or customers
- a required state that is missing
- sideways scroll, overlap or cut text at 320 px
- contrast under the floor; meaning carried by color alone
- an action the keyboard cannot reach; focus that is invisible or hidden
- a control with no accessible name; an input with no label; a target under 24×24 px
- an error in the console

Values outside the contract and vague button text MUST be Should fix. Taste MUST be only Nice to
have.

- Fixes MUST go through `code`. A fix MUST NOT count before a new screenshot shows it.
- An automated accessibility scan covers only part of this list. MUST say what it covered.
- With no browser, MUST report each rendered check as not checked, and MUST NOT report it as a pass.
  A screen reader pass stays manual: MUST say so.
