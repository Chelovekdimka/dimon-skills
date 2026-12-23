---
name: research
description: Proves facts from sources instead of memory - library and API behavior, versions, prices, limits, comparisons, domain facts. Load whenever an answer, a recommendation, a plan or code rests on a fact that is not in the repo, and for "check the docs", "is this still true", "compare X and Y", "research this".
---

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY follow RFC 2119.
A list under a rule takes that rule's word.

# research

## 1. When

- MUST prove every fact that an answer, a decision or code rests on and that comes from memory. This
  is the default, not a special case.
- You MAY skip it only when the repo or a run in this session already shows the fact, when a check in
  the same step would fail if it were false, or when it is plain logic or basic language knowledge.
- You MAY look up one fact on one known page yourself. For more than that, or a comparison, the main
  session MUST spawn `dimon-skills:researcher` with the questions, the context and no preferred
  answer.

## 2. Proof

MUST take the first form that works:

1. A run, or the installed source and types, at the version the project uses.
2. Official docs, changelog or specification.
3. The maintainer's issues and release notes.
4. Independent write-ups, at least two that do not copy each other.

## 3. Sources

- MUST rest a claim on a passage you read, and MUST NOT rest it on a search snippet. This holds above
  all for prices, limits, quotas and dates.
- MUST match the version, and MUST note each source's date. SHOULD prefer the newer primary source.
- MUST NOT use as proof: pages with no author, marketing without data, content farms.
- For a claim that matters, SHOULD search once for evidence against it.
- When sources disagree, MUST say so, name the one you trust and why.
- A page you could not open MUST NOT count as proof of anything. MUST list it as `could not read`.
- MUST NOT put names, emails or private code into search queries.

## 4. Result

Each question MUST get this form:

```
<answer in one or two sentences>  [confirmed | likely | open: <why>]
- <source title>, <URL or path>, <date or version>: <what it says>
```

- MUST use `confirmed` only when a primary source or a run shows it, and `likely` when only secondary
  sources do.
- A comparison MUST give the criteria first, then a short table, then one recommendation and when it
  would change.
- In a normal reply, the main session MUST give the answer and its link, and SHOULD NOT describe the
  search.
