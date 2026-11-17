---
id: 01-research/survey-analysis
name: Analyse survey responses honestly
stage: 01-research
fires-when: A survey export has arrived and someone is about to average a rating scale into a headline; "analyse this survey", "survey results", "cross-tab these answers", "code the open text", "is this difference real".
inputs: [the response export, the questionnaire wording, how people were invited, how many were asked, the fielding dates]
output: work/01-research.md#survey-analysis
draws-on: [ux-research-pack/uxr-survey-analysis]
version: 1.0
updated: 2026-11-17
---

# Analyse survey responses honestly

A survey analysis that states who answered, shows distributions with their bases, codes the open text, and says what the data cannot show.

## Use when
- A survey export is ready and a number is about to reach a slide.
- Subgroups are being compared.
- Open-text answers need coding.

## Not for
- Designing the questionnaire: use `survey-design`. Good analysis cannot rescue a leading question.
- Interview transcripts: use `thematic-analysis`.

## Inputs
- The response export, the questionnaire wording, how people were invited, how many were asked, and the fielding dates.
- Anonymise first: replace names with response ids, remove contact details, employers and anything that identifies a person.
- If these are missing, start from the export alone, say what cannot be known about who was asked, and mark the output as a first draft.

## Steps
1. Confirm the decision the survey serves, the exclusion rules you set before looking at results, and the minimum base for any subgroup.
2. State who answered: how many were invited, answered and completed, the fielding dates and the channel. Compare who answered with who was asked, and name who is likely missing.
3. Write the cleaning log. Each exclusion rule (for example speeders, straight-lining, duplicates or failed checks) is listed with the count removed. The rules come from step 1, never from the results.
4. Give frequencies for each question with the base on every figure. Show rating scales as the full distribution, not as an average, and flag splits, floors and ceilings.
5. Run cross-tabs only where every subgroup meets the minimum base. Below that, suppress the cell and say why. Describe differences as hints unless the sample design supports more.
6. Code the open text. Each code has a one-line definition, a count written as "[n] of [N] responses", and verbatim quotes with response ids.
7. Write what the data cannot say: why people answered as they did, what they will actually do, and what non-responders might think. Turn each limit into a follow-up question for interviews.

## Guardrails
- No average of a rating scale is used as a headline. The distribution is shown.
- No margin of error is claimed for a convenience sample. Differences there are hints.
- No profile of an individual respondent. Subgroups below the minimum stay suppressed.
- Open-text quotes are verbatim, with response ids. Never paraphrase inside quotation marks.
- Claude never fills a low response with estimates.

## Output
Write to `work/01-research.md#survey-analysis`:

```markdown
# Survey results analysis
**Survey:** [name] | **Invited:** [n] | **Answered:** [n] | **Completed:** [n] | **Fielded:** [dates] | **Channel:** [how reached] | **Likely missing:** [who was asked but did not answer]

## Cleaning log
| Rule | Set before results | Removed |
|---|---|---|
| [speeders / straight-lining / duplicates / failed check] | yes | [n] |

## Frequencies
| Question | Answer distribution | Base (n) | Note |
|---|---|---|---|
| [question] | [each option with its count] | [n] | [split, floor, ceiling] |

## Cross-tabs
| Question | Subgroup | Base (n) | Distribution | Reading |
|---|---|---|---|---|
| [question] | [subgroup] | [n, or "below minimum, suppressed"] | [counts] | [hint / finding] |

## Open text codes
| Code | Definition | Count | Quotes (response id) |
|---|---|---|---|
| [code] | [one line] | [n] of [N] responses | "[verbatim]" (R[x]) |

## What this data cannot say
- [limit] → follow-up question for interviews: [question]

## Decision
[Research lead] decides by [date] which results go into the readout and which follow-up interviews run.
```

## Done when
- Every figure carries its base from real responses.
- Every exclusion rule is logged with its count and was set before the results were seen.
- Subgroups below the minimum base are suppressed, and the "cannot say" section is complete.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-survey-analysis](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-survey-analysis/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
