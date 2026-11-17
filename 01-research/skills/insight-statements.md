---
id: 01-research/insight-statements
name: Write insight statements with tensions
stage: 01-research
fires-when: Themes or findings are done and the room still asks "so what?"; "write the insights", "what do these findings mean", "turn themes into insights", "what is the tension here".
inputs: [the codebook and themes, usability findings or survey analysis, the research questions and the decision the study serves]
output: work/01-research.md#insights
draws-on: [ux-research-pack/uxr-insight-statements]
version: 1.0
updated: 2026-11-17
---

# Write insight statements with tensions

Insights that say what the evidence means, using one tension each, with the counts, quotes and confidence shown beside them.

## Use when
- Themes, usability findings or survey results are complete.
- The team has observations but no clear meaning yet.
- A decision needs a short list of insights to act on.

## Not for
- Raw transcripts with no coding. Run `thematic-analysis` or `usability-findings` first, because insights written straight from transcripts skip the counting.
- Choosing the three to five insights for a meeting: use `research-readout`.

## Inputs
- The finished codebook and themes, usability findings, or survey analysis.
- The research questions and the decision the study serves.
- Anonymise first: replace names with P1, P2, and remove contact details, employers and anything that identifies a person.
- If these are missing, start from the themes that can be listed with their counts and quotes, and mark the output as a first draft.

## Steps
1. Confirm which themes, findings and survey results you draw on, what decision is coming, and what the team believed before the study.
2. Confirm the evidence base: which artefacts, how many participants and responses, and which methods. Insights draw only on these.
3. Look for tensions: where what people want and what they do diverge, where two findings collide, and where a workaround shows an unmet need.
4. Write each insight as "[people in a situation] want X but do Y because Z", in one or two sentences. Describe a situation or group, never one identifiable participant. If the data does not show the cause, write "because [unclear]" and add the question that would find it.
5. Attach the evidence: source themes, participant ids, a count as "[n] of [N]", and one or two verbatim quotes.
6. Give each insight a confidence rating (high, medium or low) with its reason: number of participants, consistency across methods, or limits of the method.
7. Test each insight. It must be true to the data, new to this team, and open more than one idea. Anything the team already believed moves to confirmations. Anything that fails "true to the data" is cut.
8. Order the insights by how much each would change what the team was about to do.

## Guardrails
- One tension per insight. A summary with no tension moves to confirmations or is cut.
- Insights describe situations and groups, never a single identifiable participant.
- Never write "users", "most" or "everyone" without a count.
- Ordering judges the insight's effect on the plan, not how vivid its quote is.
- Where the data does not show why, Claude writes "unclear". It never invents a cause.

## Output
Write to `work/01-research.md#insights`:

```markdown
# Insight statements
**Study:** [name] | **Drawn from:** [artefacts] | **Participants:** [N] | **Responses:** [N or none]

## Insights
| # | Insight | Evidence (themes, ids, count) | Quotes | Confidence and reason |
|---|---|---|---|---|
| 1 | [people in a situation] want [X] but do [Y] because [Z, or unclear] | [theme], P2, P5, [n] of [N] | "[verbatim]" (P2, 12:04) | [high / medium / low]: [reason] |

## Causes still unclear
| Insight | Question that would find out | Method |
|---|---|---|
| [#] | [question] | [interview / test / survey] |

## Confirmations
- [what the team already believed, now with evidence: theme, [n] of [N]]

## Decision
[Product lead] chooses which insights shape the next design work, by [date].
```

## Done when
- Five to nine insights, each with its themes, participant ids, a count and at least one verbatim quote.
- Every "because" is traced to the data, or written as "unclear" with a question.
- Confidence has a reason, and confirmations are kept apart from insights.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-insight-statements](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-insight-statements/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
