---
id: 01-research/survey-design
name: Design a UX survey
stage: 01-research
fires-when: A survey is about to go out, or a draft contains questions like "don't you agree"; "UX survey", "write survey questions", "is this survey leading", "quick survey before launch", "survey questionnaire".
inputs: [the decision the survey serves and who decides, who will be asked and how they are reached, the draft questions if any]
output: work/01-research.md#survey-design
draws-on: [ux-research-pack/uxr-survey-design]
version: 1.0
updated: 2026-11-17
---

# Design a UX survey

A questionnaire built from the decision it serves, where every question has a planned use and asks one thing in neutral words.

## Use when
- A survey is about to be sent to users or customers.
- A draft contains leading, double-barrelled or agree-disagree questions.
- The team wants a quick survey and has not said what it will decide.

## Not for
- Why people do something: use `interview-guide`. A survey does not explain motives.
- Analysing responses already collected: use `survey-analysis`.
- SUS or SEQ inside test sessions: use `usability-benchmark`.

## Inputs
- The decision the survey serves, who decides, and who will be asked and how they are reached.
- Draft questions, if any.
- If these are missing, start from the decision and write no more questions than it needs, marked as a first draft.

## Steps
1. Confirm the one decision the survey informs, who answers and how they are reached, and what will be compared (groups, or before and after).
2. Plan the analysis before writing questions. For each question, name the comparison or chart it feeds. A question with no planned use is cut. If the survey serves several decisions, split it into several surveys or choose another method.
3. Give each question one construct. Split double-barrelled items. Ask about behaviour as frequency ranges with a clear time frame.
4. Use neutral wording. Replace agree-disagree statements with a choice between alternatives, because agree-disagree wording invites agreement. Choose scales with or without a midpoint on purpose, and randomise options where their order could bias answers.
5. Choose open or closed questions for each item. Closed when the options are known and complete, and at most one open question. Do not switch formats between rounds, because a change of format changes the answers.
6. Order the questions: screen-outs first, then behaviour, then attitude, with sensitive items last. Check whether an earlier question could colour a later one.
7. Pilot with a number of people you set. Note where they hesitated or guessed, fix the wording, then field the survey. Write down what the sample can and cannot show. A convenience sample has no true margin of error.

## Guardrails
- Claude writes the questions. Only real responses become results. No responses are simulated to preview the survey.
- No question invites naming colleagues or customers.
- Demographic questions appear only where the decision needs them.
- Response rates and sample sizes are set by you. Claude does not supply them.

## Output
Write to `work/01-research.md#survey-design`:

```markdown
# UX survey questionnaire
**Decision served:** [decision, owner, date] | **Who is asked:** [population, how reached] | **Length cap:** [n questions]

## Analysis plan
| # | Question | Construct | Feeds which comparison | Keep or cut |
|---|---|---|---|---|
| 1 | [question] | [one construct] | [comparison] | [keep / cut: no planned use] |

## Questionnaire in order
| # | Section | Wording | Type | Options |
|---|---|---|---|---|
| S1 | Screen-out | [behaviour question] | closed | [options; screen out if] |
| 1 | Behaviour | [question with time frame] | frequency range | [options] |
| 2 | Attitude | [choice between alternatives] | balanced scale | [options; randomised: yes / no] |

## Wording fixes
| Original | Problem | Rewrite |
|---|---|---|
| [original] | [double-barrelled / leading / agree-disagree] | [rewrite] |

## Pilot and sample
Pilot: [who, date, what changed]. Sample: [who answers, what it can and cannot show].

## Decision
[Decision owner] approves the final questionnaire and fielding dates by [date].
```

## Done when
- Every question maps to a planned comparison, and every unmapped question is cut.
- No question is double-barrelled, leading or agree-disagree.
- The order runs screen-outs, behaviour, attitude, sensitive items last, and a pilot is planned.
- The sample note states what the results can and cannot claim.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-survey-design](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-survey-design/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
