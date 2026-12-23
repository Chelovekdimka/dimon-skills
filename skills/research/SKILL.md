---
name: research
description: Proves facts from sources instead of memory - library and API behavior, versions, prices, limits, comparisons, domain facts. Load whenever an answer, a recommendation, a plan or code rests on a fact that is not in the repo, and for "check the docs", "is this still true", "compare X and Y", "research this".
---

# research

## 1. When

- Prove every fact that an answer, a decision or code rests on and that comes from memory. This
  is the default, not a special case.
- Skip it only when the repo or a run in this session already shows the fact, when a check in the
  same step would fail if it were false, or when it is plain logic or basic language knowledge.
- One fact on one known page: look it up yourself. More than that, or a comparison: spawn
  `dimon-skills:researcher` with the questions, the context and no preferred answer.

## 2. Proof, first form that works

1. A run, or the installed source and types, at the version the project uses.
2. Official docs, changelog or specification.
3. The maintainer's issues and release notes.
4. Independent write-ups, at least two that do not copy each other.

## 3. Sources

- Rest a claim on a passage you read, never on a search snippet. This holds above all for
  prices, limits, quotas and dates.
- Match the version. Note each source's date. A newer primary source wins.
- Do not use as proof: pages with no author, marketing without data, content farms.
- For a claim that matters, search once for evidence against it.
- When sources disagree, say so, name the one you trust and why.
- A page you could not open proves nothing. List it as `could not read`.
- Keep names, emails and private code out of search queries.

## 4. Result

For each question:

```
<answer in one or two sentences>  [confirmed | likely | open: <why>]
- <source title>, <URL or path>, <date or version>: <what it says>
```

- confirmed: a primary source or a run shows it. likely: only secondary sources do.
- For a comparison: the criteria first, then a short table, then one recommendation and when it
  would change.
- In a normal reply, give the answer and its link. Do not describe the search.
