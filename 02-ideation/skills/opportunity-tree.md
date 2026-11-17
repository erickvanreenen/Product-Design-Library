---
id: 02-ideation/opportunity-tree
name: Map opportunities and ideas as an opportunity solution tree
stage: 02-ideation
fires-when: Research has produced many needs and the team is about to jump to the first idea; "opportunity solution tree", "which need should we work on", "map the opportunities", "compare ideas for this problem", "what do we test first".
inputs: [the outcome the team owns, as set by the product lead, interview findings (themes, insight statements, jobs, pain points) with quotes and participant ids, any ideas already on the table]
output: work/02-direction.md#opportunities
draws-on: [ux-research-pack/uxr-opportunity-tree]
version: 1.0
updated: 2026-11-17
---

# Map opportunities and ideas as an opportunity solution tree

A tree that links one outcome to the unmet needs found in research, several ideas for one chosen need, and the smallest test for each idea.

## Use when
- Research has produced more needs than the team can work on.
- An outcome is set and the team must choose which need to address.
- Ideas are competing without a shared basis for comparison.

## Not for
- Beliefs the team holds before any research: use `assumptions-and-bets`.
- Reporting findings to a decision meeting: use `research-readout`.

## Inputs
- The outcome the team owns, as set by the product lead.
- Interview findings: themes, insight statements, jobs and pain points, with quotes and participant ids.
- Optional: ideas already on the table, so they can be placed on the tree.
- Anonymise first: replace names with P1, P2, and remove contact details, employers and anything that identifies a person.
- If an outcome is not given, use "[outcome, set by: name]". If the findings are missing, start from one study's findings and mark the output as a first draft.

## Steps
1. Confirm the outcome and who set it, which studies count as evidence, and who will choose the target opportunity.
2. Write the outcome at the root exactly as given. If none is given, leave a placeholder. Never invent a metric.
3. List the opportunities. For each, take a need, pain point or desire from the findings with its quotes, participant ids and a count. Phrase it as a need in the participant's terms, never as a feature. Any need with no quote goes under open questions.
4. Structure the tree. Group large opportunities under smaller, more specific ones, so the target can be small enough to act on in one cycle.
5. Show the evidence for each opportunity side by side. A named person chooses the target. Claude does not rank the opportunities for them.
6. Under the target, set out at least three candidate ideas, including any already on the table. Never record one idea alone.
7. For each idea, name the riskiest assumption (will it be used, is it valuable, can people use it, can it be built), the smallest test with real people, and the result that would change the plan.

## Guardrails
- Opportunities are needs, never features. Ideas sit under an opportunity, not at its level.
- Tests involve real people. A synthetic answer is not a test.
- No invented targets, rates or results. Thresholds are left for the team in brackets.
- Every opportunity comes from real interviews with its quotes.
- Claude does not choose the target opportunity.

## Output
Write to `work/02-direction.md#opportunities`:

```markdown
# Opportunity solution tree
**Outcome:** [outcome] (set by [name], [date]) | **Evidence base:** [studies, N participants]

## Opportunities
| Opportunity (as a need) | Smaller opportunities | Participants | Quotes |
|---|---|---|---|
| [need] | [smaller need]; [smaller need] | [n] of [N] (P1, P4) | "[verbatim]" (P1) |

## Target opportunity
[Chosen opportunity], chosen by [name] on [date], because [reason in their words].

## Ideas for the target
| Idea | Riskiest assumption | Smallest test with real people | Result that would change the plan |
|---|---|---|---|
| [idea A] | [assumption] | [test] | [signal] |
| [idea B] | [assumption] | [test] | [signal] |
| [idea C] | [assumption] | [test] | [signal] |

## Open questions
- [need raised with no quote behind it, and the interview that would check it]

## Decision
[Product lead] decides which idea's test runs first, and which branch to explore next, by [date].
```

## Done when
- The root is an outcome set by a named person.
- Every opportunity is phrased as a need, with quotes, ids and a count.
- The target has at least three ideas, each with an assumption and a test.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-opportunity-tree](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-opportunity-tree/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
