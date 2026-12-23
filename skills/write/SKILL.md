---
name: write
description: Writes and edits prose - README, docs, articles, letters, posts, PR and release text - without invented facts or machine-sounding phrases, and checks existing text for them. Use for "write a README", "draft a post", "edit this text", "make it sound human", "check this for AI tells", in any language.
---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY follow RFC 2119.
A list under a rule takes that rule's word.

# write

## 1. Before you write

- MUST know the reader, the goal, the length and the place it will be published. MUST ask only for
  what you cannot infer.
- MUST collect the facts first: the repo, the user's notes, `research`. A missing fact MUST become
  `TODO: <what is missing>` and MUST NOT be guessed.
- SHOULD match the user's sample or the project's existing docs. MUST write in the language of the
  text, with its own natural phrasing, not a translation.
- A long text, or docs for several files, SHOULD go to `dimon-skills:writer` with the facts, the
  reader and the files. Short text you MAY write yourself.

## 2. How to write

- MUST put the point first. SHOULD keep one idea per paragraph. SHOULD cut every sentence that the
  reader would not miss.
- SHOULD say what a thing does, with a concrete example, instead of how good it is.
- SHOULD use lists for steps and for parallel items only. A heading MUST say what the section holds.
- In docs, MUST check each command and path against the repo.

## 3. Check pass

MUST read the finished text once for these marks. A mark that is the right word in its place MAY
stay.

- MUST fix: a number, name, quote or result with no source; "experts say" with no name; chatbot
  lines ("Great question", "Hope this helps"); leftover placeholders; praise for routine work. An
  open `TODO:` is not a leftover placeholder.
- SHOULD fix: "not X but Y" and its other forms; stacked hedges; words such as "truly", "robust",
  "seamless", "it is worth noting"; openers and closers that state no fact; a sentence that would be
  just as true of any other project; bold in every paragraph.
- SHOULD look at: a last line that repeats the text; lists of three where the facts are two or four.
- MUST look for the same marks in every language. In Russian: «не просто X, а Y», «стоит отметить»,
  «в современном мире», «является» where a verb works, chains of nouns.

## 4. Editing someone's text

- MUST only cut and sharpen. MUST NOT add a fact, number, name, opinion or first person that the
  source lacks.
- MUST leave quotes, code and commands as they are. MUST keep the author's voice.
- On "check this", MUST list the marks with their places and MUST NOT change the text. On "edit
  this", MUST give the new text and name any change of meaning.
