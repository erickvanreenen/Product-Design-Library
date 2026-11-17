---
id: 00-governance/research-repository-entry
name: File study findings as linked repository entries
stage: 00-governance
fires-when: A study has ended and its findings would otherwise stay in a slide deck; "repository entry", "file these findings", "research repository", "atomic research notes", "make these findings findable next year".
inputs: [the study's method, dates, product version, sample and limits from the research plan, the findings, insights and recommendations with their quotes, participant ids and counts, the team's tag list, the location of the source study and data]
output: work/repository-entries.md
draws-on: [ux-research-pack/uxr-repository-entry]
version: 1.0
updated: 2026-11-17
---

# File study findings as linked repository entries

Entries at four levels (experiment, fact, insight, recommendation), each linked to the level below, so that every conclusion can be traced to what was observed.

## Use when
- A study has ended and its findings need to be found again later.
- The readout is done and the insights are checked.
- A repository or document library needs new entries.

## Not for
- Setting up the tags: use `tagging-taxonomy` first if the team has none.
- Looking up what past studies found: use `desk-research`. This skill writes new entries; it does not read old ones.

## Inputs
- The study's method, dates, product version, sample and limits.
- The findings, insights and recommendations, with their quotes, participant ids and counts.
- The team's tag list, and where the source study and data are stored.
- Anonymise first: replace names with P1, P2, and remove contact details, employers and anything that identifies a person.
- If these are missing, start from the readout and the research plan, and mark the entries as a first draft.

## Steps
1. Confirm where the entries will live (document library or insight database), which tag list is used, and when the entries should be checked for staleness.
2. Write the experiment entry first: method, dates, product version, sample, conditions, limits, and links to the source study and to the approved data store.
3. Write fact entries: what was observed, with no interpretation, the count as "[n] of [N] participants", and one anonymised quote. Each fact is one entry. A fact from one participant is marked single-voice.
4. Write insight entries, each linked to one or more facts. An insight with no fact beneath it is not filed. Send it back for analysis, or mark it as a hypothesis.
5. Write recommendation entries linked to insights, with the status from the research action tracker if one exists.
6. Tag each entry from the team's list only. If nothing fits, propose a new tag for the taxonomy owner instead of inventing one.
7. Set the review date on each entry.

## Guardrails
- Quotes are anonymised. Participant ids never link back to a person outside the approved store.
- Facts carry no interpretation. Meaning belongs only in insight entries.
- No invented counts or quotes. Gaps stay as bracketed placeholders.
- Retention of the underlying data follows the research data plan. Check with your privacy lead or a qualified adviser.
- Claude does not write to a repository. The person files the entries.

## Output
Write to `work/repository-entries.md`:

```markdown
# Research repository entries

## Experiment
| ID | Method | Dates | Product version | Sample | Limits | Source study | Data location |
|---|---|---|---|---|---|---|---|
| E1 | [method] | [dates] | [version] | [N, who] | [limits] | [link] | [approved store] |

## Facts
| ID | Observation | Count | Anonymised quote | From | Tags |
|---|---|---|---|---|---|
| F1 | [what was seen or heard] | [n] of [N] | "[verbatim]" (P2) | E1 | [tags] |

## Insights
| ID | Insight | Rests on facts | Confidence | Tags |
|---|---|---|---|---|
| I1 | [what it means] | F1, F4 | [high / medium / low] | [tags] |

## Recommendations
| ID | Recommendation | Rests on insights | Status | Review date |
|---|---|---|---|---|
| R1 | [recommendation] | I1 | [do / park / reject / awaiting] | [date] |

## Decision
[Repository owner] approves these entries, and any proposed tags, by [date].
```

## Done when
- Every insight links to at least one fact, and every fact links to its experiment.
- Every experiment states its date, product version, sample and limits.
- Every tag comes from the team's list, and any new tag is marked as a proposal.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-repository-entry](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-repository-entry/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
