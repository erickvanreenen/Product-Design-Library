---
id: 01-research/participant-screener
name: Write a participant screener and answer key
stage: 01-research
fires-when: A screener reads like a quiz with the right answers showing, last round's participants were not who they said, or the team asks for "screener questions", "screen for the right users" or "a screener answer key".
inputs: [the recruitment brief or the criteria, quotas and disqualifiers, last round's screener and any answers that did not match the session]
output: work/01-research.md#screener
draws-on: [ux-research-pack/uxr-participant-screener]
version: 1.0
updated: 2026-11-17
---

# Write a participant screener and answer key

A short screener that finds the people the study needs by asking about recent behaviour, with a hidden answer key that a person reviews.

## Use when
- The screener reveals the answer it wants.
- Participants in the last round did not match the criteria.
- The recruitment brief is agreed and the questions are next.

## Not for
- Deciding who to recruit or who books: use `recruitment-brief`.
- Access needs and adjustments: use `accessible-research-sessions`. A screener never screens out disabled people.

## Inputs
- The recruitment brief, or the criteria, quotas and disqualifiers.
- Last round's screener and any answers that did not match the session.
- Anonymise real data first: replace names with P1, P2, and remove contact details.
- If these are missing, start from one behaviour the study needs and mark the screener as a first draft.

## Steps
1. Confirm the behaviour that defines a fit, the quotas that matter, and the form tool that will host the screener.
2. Write behaviour and recency questions first. "Describe the last time you did X" works better than "Would you consider X?" Use frequency ranges, not yes or no.
3. Hide each qualifying answer among realistic options. Include one decoy that no real target would pick.
4. Add one or two open questions that the person answers in their own words. These show both real fit and invented answers.
5. Set disqualifiers: works in research, design or for a competitor; took part in a study within a period you set; knows the team. Ask about protected characteristics only if the brief needs them and the privacy lead agrees.
6. Write the quota logic for each group and a stop rule for when a quota is full. Keep the screener under ten questions, because each extra question loses real candidates.
7. Write the answer key. For each question, state which answers fit the brief and why. Each criterion reads "fits", "does not fit" or "check in person", never a total score.

## Guardrails
- No question reveals its qualifying answer. Every closed question has plausible distractors.
- Never rank respondents or give anyone a score.
- Inconsistent answers are marked "check in person", never "fraud".
- A named person reviews each response and decides who is invited. Claude does not decide.
- Use behaviour and recency over intent and self-image.
- Each question ties to a criterion in the brief.

## Output
Write to `work/01-research.md#screener`:

```markdown
# Participant screener and answer key
**Study:** [name] | **Form tool:** [tool] | **Decides who is invited:** [name, role]

## Questions
| # | Question | Type | Options (qualifying answer hidden) |
|---|---|---|---|
| 1 | [Describe the last time you did X] | [open / ranges / multiple choice] | [options, including one decoy] |

## Disqualifiers
- [works in research, design or for a competitor]
- [took part in a study within the period set]
- [knows the team]

## Quotas
| Group | Quota | Stop rule |
|---|---|---|
| [group] | [n] | [close when full] |

## Answer key
| # | Fits the brief when | Does not fit when | Check in person when |
|---|---|---|---|
| 1 | [answer and reason] | [answer] | [vague or inconsistent answer] |

## Decision
[Named person] reviews each response, criterion by criterion, and decides who is invited by [date].
```

## Done when
- No question reveals its qualifying answer, and every closed question has plausible distractors.
- The key gives fit per criterion, with no total.
- Inconsistent answers are marked for an in-person check.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-participant-screener](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-participant-screener/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
