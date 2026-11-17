---
id: 01-research/desk-research
name: Summarise what is already known before new research
stage: 01-research
fires-when: A study is about to start and nobody has checked what the team already knows; "desk research", "what do we already know", "what did last year's research say", "summarise existing research", "do we need to research this again".
inputs: [the decision the coming study serves, past research reports, repository entries, analytics exports, support themes or service notes with their dates, the date or event after which findings are stale]
output: work/01-research.md#known
draws-on: [ux-research-pack/uxr-desk-research]
version: 1.0
updated: 2026-11-17
---

# Summarise what is already known before new research

A table of claims from existing sources, each with its date and method, sorted into established and suggestive, with the open questions that only new research can answer.

## Use when
- A study is about to start and past research has not been read.
- The team is about to repeat a question that may already have been answered.
- A finding may be out of date after a redesign or a change of market.

## Not for
- Listing the beliefs the team holds and their risk: use `assumptions-and-bets`.
- Filing findings from a study that has just ended: use `research-repository-entry`. This skill reads old evidence and writes no new findings.

## Inputs
- The decision the coming study serves, in one line.
- The past research and data you have: reports, repository entries, analytics exports, support themes, sales or service notes, each with its date.
- Optional: read-only access to the drive or repository where the material lives.
- Anonymise first: replace names with P1, P2, and remove contact details, employers and anything that identifies a person. Support tickets are summarised as themes, never quoted with a customer's name or account.
- If these are missing, start from the decision and a list of what is believed to exist, and mark every row "source not seen" in a first draft.

## Steps
1. Confirm the decision the study serves, the date or event after which findings are stale, and which sources you have.
2. Read only the material you provide. For each claim relevant to the decision, write one row: the claim, its source, its date, and the method and sample as the source states them.
3. Sort each claim as established (clear method, still current) or suggestive (small or unknown sample, old, second-hand, or unclear method). Give a reason for every row.
4. Apply the staleness rule. Stale claims stay in the table, marked stale, because they show what to re-check rather than what to trust.
5. List contradictions between sources side by side. A contradiction is a finding in itself, so do not average it away.
6. Write two closing lists: open questions that only primary research can answer, and a "do not research again" list, each item with the source that answers it.
7. Where the record is silent, write "nothing found". That is a result, and it goes into the open questions.

## Guardrails
- Only the sources you provide are used. General knowledge is never presented as a finding.
- Counts and samples are written exactly as the source states them. Never round them up to "users".
- Support and sales material appears as themes, never with a customer's name.
- A gap reads "nothing found", never a plausible guess.
- Claude does not guess what users think. It summarises the sources given, each with its date.

## Output
Write to `work/01-research.md#known`:

```markdown
# Desk research summary
**Decision served:** [decision] | **Stale before:** [date or event] | **Sources read:** [n]

## Evidence table
| Claim | Source | Date | Method and sample (as stated) | Established or suggestive | Why | Stale? |
|---|---|---|---|---|---|---|
| [claim] | [report, export, theme] | [date] | [method, sample] | [established / suggestive] | [reason] | [yes / no] |

## Contradictions
| Claim A (source, date) | Claim B (source, date) | What would settle it |
|---|---|---|
| [claim] | [claim] | [question for primary research] |

## Open questions for primary research
1. [question] (nothing found / only suggestive / contradicted)

## Do not research again
| Question | Answered by | Date |
|---|---|---|
| [question] | [source] | [date] |

## Decision
[Research lead] confirms the open questions and the "do not research again" list with [product lead] by [date], before the research plan is written.
```

## Done when
- Every row has a source and a date, and every sort has a reason.
- Stale and contradicted claims are visible, not dropped.
- The open questions list is written, and each item says why it is open.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-desk-research](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-desk-research/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
