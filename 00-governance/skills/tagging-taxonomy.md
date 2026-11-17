---
id: 00-governance/tagging-taxonomy
name: Design a research tagging taxonomy
stage: 00-governance
fires-when: The research repository has too many tags, search has stopped working, or a repository is being set up; "tagging taxonomy", "too many tags", "how should we tag research", "tag list for the repository", "nobody can find anything".
inputs: [the current tag list with usage counts if available, a few real search requests from the people who search, the name of the person who would own the taxonomy]
output: work/tagging-taxonomy.md
draws-on: [ux-research-pack/uxr-tagging-taxonomy]
version: 1.0
updated: 2026-11-17
---

# Design a research tagging taxonomy

A short set of broad tags, each with a definition, with rules for adding tags, a named owner, and a check that people can find things with the labels.

## Use when
- A repository has grown to hundreds of tags that overlap.
- Search has stopped working because each study invented its own words.
- A repository is being set up and needs an agreed tag set.

## Not for
- Filing one study with a tag list that already works: use `research-repository-entry`.
- Testing the structure of the product's information: use `information-architecture`. This skill tests only the tag labels.

## Inputs
- The current tag list, with usage counts if they are available.
- A few real search requests from the people who search the repository.
- The person who will own the taxonomy.
- If these are missing, start from the facets you choose, and mark the taxonomy as a first draft.

## Steps
1. Confirm which facets matter to the people who search, for example journey stage, product area, user group or method, who owns the taxonomy, and how often it is reviewed.
2. Audit the current tags. Note duplicates, synonyms, spelling variants, one-use tags, and tags that describe a study rather than a finding. Produce a merge list: old tag, new tag, reason.
3. Draft a short set of broad tags for each facet. Each has a one-line definition, an example of an entry it fits, and a "not this" note where two tags sit close together. Start broad, and split a tag only when search shows a real need.
4. Write the rules for adding a tag: who may propose one, the test (would someone search for it, and does an existing tag already cover it), who approves, and where proposals wait.
5. Plan a label check: a card sort on the tag names, or a tree test on the structure, run with colleagues who search. Record which labels held, which were confused, and what to rename.
6. Set the owner, the review cadence, and a retirement rule: a tag unused for a period you set is proposed for retirement, never deleted without a decision.

## Guardrails
- Few and broad beats complete. A facet with more tags than people can scan gets merged.
- Label check results come only from sessions that were actually run. Until then, the column stays blank.
- Claude never deletes or retires a tag. It proposes, and the owner decides.
- Tags describe research, never people. No tag labels a participant.

## Output
Write to `work/tagging-taxonomy.md`:

```markdown
# Research tagging taxonomy
**Owner:** [name, role] | **Review cadence:** [set by owner] | **Last reviewed:** [date]

## Merge list
| Current tag | Becomes | Reason |
|---|---|---|
| [tag] | [tag] | [duplicate / synonym / one-use / describes a study] |

## Tags by facet
| Facet | Tag | Definition | Example entry | Not this |
|---|---|---|---|---|
| [facet] | [tag] | [one line] | [entry it fits] | [close tag it differs from] |

## Rules for adding a tag
1. [who may propose]  2. [the test]  3. [who approves]  4. [where proposals wait]

## Label check
| Method | Who took part | Labels that held | Labels confused | Change |
|---|---|---|---|---|
| [card sort / tree test] | [roles, n] | [from results you provide] | [from results you provide] | [rename / merge] |

## Decision
[Taxonomy owner] approves the tag set and merge list by [date], and sets the first review date.
```

## Done when
- Every tag has a definition and an example entry, and every close pair has a "not this" note.
- Every old tag appears in the merge list or in the new set.
- A named owner, a review cadence and a label check plan are in place.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-tagging-taxonomy](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-tagging-taxonomy/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
