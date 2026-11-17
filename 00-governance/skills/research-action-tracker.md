---
id: 00-governance/research-action-tracker
name: Track what each research recommendation changed
stage: 00-governance
fires-when: A readout has ended and nobody is recording what happens next, or someone asks "what did the last study change?"; "research action tracker", "track recommendations", "did we act on the findings", "follow up on the study".
inputs: [the recommendations from the readout with the insights, quotes and counts they rest on, the owners and any decisions already made, the follow-up dates]
output: work/decisions.md
draws-on: [ux-research-pack/uxr-action-tracker]
version: 1.0
updated: 2026-11-17
---

# Track what each research recommendation changed

A tracker that records, for each recommendation, the owner's decision, the planned follow-up, and whether a change was confirmed.

## Use when
- A readout has just ended and its recommendations need owners.
- A follow-up date is due for an earlier study.
- Someone asks what research has changed.

## Not for
- Deciding what to recommend: use `research-readout`.
- Keeping findings for future studies: use `research-repository-entry`.

## Inputs
- The recommendations from the readout, with the insights, quotes and counts they rest on.
- The owners (a role or name) and any decisions already made, in the owner's own words.
- Optional: a read-only view of the team's tracker, so ticket status can be checked. The person updates the tracker.
- Anonymise first: quotes keep participant ids only, never names or contact details.
- If these are missing, start from the readout's recommendation list, and mark the tracker as a first draft.

## Steps
1. Confirm which readout the recommendations come from, who owns each one, and how a change would be recognised (release notes, the next study, or a metric the team already collects).
2. Create one row per recommendation: the recommendation in one line, the linked evidence (insight, quote with participant id, count) and the owner.
3. Record the owner's decision as they gave it: do, park until a stated date or trigger, or reject with the reason in their words. Where no decision exists, write "[awaiting decision]".
4. Add three dates to each row: decided, planned and follow-up check. A row with no follow-up date is a row nobody will revisit.
5. At each follow-up date, record whether the change shipped, what changed in the product, and how the team knows. Without confirmation from a person or a source provided, the cell reads "[not checked]".
6. Write a status summary: counts of decided, shipped, parked, rejected and awaiting. Keep rejected rows with their reasons, because they show what the team chose not to do.

## Guardrails
- The tracker follows recommendations, never people. It holds no list of who ignored research.
- Decisions are recorded as the owner gave them, never reworded into something softer or stronger.
- A change counts as shipped only when a source shows it.
- Claude records decisions that people made. It never marks an action as done without confirmation.
- The person updates the team's tracker and sends every message.

## Output
Write to `work/decisions.md`:

```markdown
# Research action tracker
**Study:** [name, readout date] | **Research lead:** [name] | **Last updated:** [date]

## Actions
| # | Recommendation | Evidence (insight, quote, count) | Owner | Decision | Decided | Planned | Follow-up check |
|---|---|---|---|---|---|---|---|
| 1 | [recommendation] | [insight 2], "[quote]" (P3), [n] of [N] | [role or name] | [do / park until [trigger] / reject: [reason] / awaiting decision] | [date] | [date] | [date] |

## Follow-through
| # | Shipped? | What changed in the product | How we know |
|---|---|---|---|
| 1 | [yes / no / not checked] | [change] | [release note / next study / metric source] |

## Status summary
Decided [n] | Shipped [n] | Parked [n] | Rejected [n] | Awaiting [n]

## Decision
[Research lead] reviews awaiting and parked rows with each owner by [date], and sets the next follow-up date.
```

## Done when
- Every recommendation has an owner, a decision or "[awaiting decision]", and a follow-up date.
- Every "shipped" row says how the team knows, and every unconfirmed row reads "[not checked]".
- Rejected rows are kept with their reasons.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-action-tracker](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-action-tracker/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
