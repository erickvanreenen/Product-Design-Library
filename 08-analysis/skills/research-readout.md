---
id: 08-analysis/research-readout
name: Write a research readout that ends in a decision
stage: 08-analysis
fires-when: Insights are written and checked and the room needs to leave with a decision, not a warm feeling; "research readout", "present the findings", "readout deck", "memo for people who were not in the sessions", "what do we need them to decide".
inputs: [the insight statements or themes with their quotes, participant ids and counts, the decision and research questions from the research plan, the decider and the date the decision is needed, the audience (live or read alone)]
output: work/08-measurement.md#readout
draws-on: [ux-research-pack/uxr-readout-deck]
version: 1.0
updated: 2026-11-17
---

# Write a research readout that ends in a decision

A readout that opens with the decision asked, supports it with three to five insights and their evidence, and says what the study did not learn.

## Use when
- Insights have been checked and are ready to share.
- A decision is needed from a named person by a set date.
- The findings need to be read by people who were not in the sessions.

## Not for
- Checking that claims trace to their sources: run `evidence-trace-audit` first.
- Recording what was decided and whether it shipped: use `research-action-tracker`.

## Inputs
- The insight statements, or themes, with their quotes, participant ids and counts.
- The decision and research questions from the research plan, and any open questions left.
- Who decides, the date the decision is needed, and the audience (live, read alone, or both).
- Anonymise first: replace names with P1, P2, and remove contact details, employers and anything that identifies a person.
- If these are missing, start from the decision the study was meant to inform, and mark the readout as a first draft.

## Steps
1. Confirm the decision the readout asks for, who makes it and by what date, and whether it is presented live, read cold, or both.
2. Open with the bottom line: the decision asked, the recommendation, the decider and the date. If the study does not support a recommendation, say so here.
3. Choose three to five insights that bear on that decision. Put everything else in an appendix. Each insight carries one verbatim quote with participant id and timestamp, a count as "[n] of [N] participants", and its source. A single voice is labelled as a single-voice observation, never a theme.
4. Write what the study did not learn: open research questions, groups not reached, and method limits. Leaving this out is how a readout overclaims.
5. Write each recommendation with its confidence (high, medium or low), the reason for that confidence (number of participants, consistency, method), and the insights it rests on. Use no new numbers. A metric that is not in the study data does not appear.
6. Prepare two versions: a live version (slides with speaker notes and the clips to play) and a read-cold memo that stands without a presenter.
7. Close with a decision section: the options, the named decider and the date.

## Guardrails
- Quotes are anonymised, and each one is used only if the participant consented to that use. Check clips with your privacy lead or a qualified adviser.
- No invented numbers, quotes or stakeholder views. Gaps stay as bracketed placeholders.
- No "users say", "most users" or "everyone" without the count.
- The named decider chooses. Claude does not choose the option or send the readout.

## Output
Write to `work/08-measurement.md#readout`:

```markdown
# Research readout
**Study:** [name, dates, method, N] | **Audience:** [live / read cold] | **Decider:** [name, role]

## Bottom line
We ask [name, role] to decide [decision] by [date]. We recommend [option], because [one line from the insights].

## What we learned
| # | Insight | Quote (participant, timestamp) | Count | Source |
|---|---|---|---|---|
| 1 | [insight] | "[verbatim]" (P2, 12:04) | [n] of [N] | [session / clip / data row] |

## What we did not learn
- [open research question, group not reached, or method limit]

## Recommendations
| Recommendation | Rests on insight | Confidence and reason |
|---|---|---|
| [recommendation] | [#] | [high / medium / low]: [reason] |

## Appendix
[other themes, single-voice observations, full method notes]

## Decision
[Name, role] chooses between [option A], [option B] or [option C] by [date]. The choice goes into the research action tracker.
```

## Done when
- The opening names the decision, the recommendation, the decider and the date.
- Every insight has a verbatim quote, a participant id and a count, and the main body holds no more than five.
- "What we did not learn" is filled, and the memo reads without the presenter.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-readout-deck](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-readout-deck/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
