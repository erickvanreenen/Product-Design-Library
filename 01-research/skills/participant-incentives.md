---
id: 01-research/participant-incentives
name: Write a participant incentive plan
stage: 01-research
fires-when: The team has promised participants a thank-you and needs to agree how, when and whether it is paid; "participant incentives", "how much do we pay participants", "incentive plan", "no-show payment rules", "can finance pay participants".
inputs: [the study types the team runs and the time each asks of a participant, the payment options finance allows, any existing incentive rule]
output: work/01-research.md#incentives
draws-on: [ux-research-pack/uxr-incentive-plan]
version: 1.0
updated: 2026-11-17
---

# Write a participant incentive plan

A plan that sets out what each study type receives, how and when it is paid, and the rules for sessions that do not go to plan.

## Use when
- Invitations are about to go out and no incentive rule exists.
- A new type of study starts, such as a diary study or a contextual visit.
- Finance asks how participants are paid, and whether payments are taxable.

## Not for
- The single line in an invitation, when the rules already exist: copy it into the `recruitment-brief`.
- Deciding who may be contacted again: use `participant-database`.

## Inputs
- The study types the team runs and the time each one asks of a participant.
- The payment options finance allows today, and any existing incentive rule.
- No names or payment records of participants.
- If these are missing, start from the study about to run, and mark the plan as a first draft.

## Steps
1. Confirm which study types are in scope, which payment options finance allows, and who owns the budget.
2. Build a table with one row per study type (interview, moderated test, unmoderated test, diary study, contextual visit, survey). Record the time asked, the incentive type, and the amount, left as `[set by: budget owner]`.
3. State the fairness rule you apply, such as the same incentive for the same time asked, whatever the participant's role.
4. Set the payment method and timing: who pays, how (from the options finance allows), and when (at the end of the session, within a set period, or at milestones for a diary study).
5. Decide in advance the rules for no-shows, late cancellations, early exits and technical failures. Agree these before the first session. Paying people who leave early is the first default to discuss.
6. Write questions for finance and a qualified adviser: tax treatment, gift rules, records needed, payments abroad, and people who cannot accept a payment.
7. Draft the invitation wording describing the thank-you and when it arrives, with the amount left blank.

## Guardrails
- Claude never suggests an amount, a rate, a range or a benchmark, including as an example. The budget owner sets every amount.
- An incentive never depends on what a participant says or how well they performed.
- No payment record with a name appears in the plan.
- Tax and gift points are questions for finance and a qualified adviser, never answers.

## Output
Write to `work/01-research.md#incentives`:

```markdown
# Participant incentive plan
**Budget owner:** [name, role] | **Finance contact:** [name] | **Version:** [date]

## Incentive per study type
| Study type | Time asked | Incentive type | Amount |
|---|---|---|---|
| [interview] | [length] | [type finance allows] | [set by: budget owner] |

**Fairness rule:** [rule you set]

## Payment
[Who pays: role] / [method finance allows] / [when: session end, within a period, or by milestone]

## When sessions do not go to plan
| Case | Rule |
|---|---|
| [no-show / late cancellation / early exit / technical failure] | [rule agreed in advance] |

## Questions for finance and a qualified adviser
- [tax treatment]
- [gift rules and records needed]
- [payments abroad; people who cannot accept payment]

## Invitation wording
[What the thank-you is and when it arrives. Amount: set by the budget owner.]

## Decision
[Budget owner] fills every amount, and [finance contact] answers the tax and gift questions by [date], before the first invitation goes out.
```

## Done when
- Every amount cell reads `[set by: budget owner]`.
- Every no-show, cancellation, early exit and failure case has a rule.
- Tax and gift points are written as questions for finance and a qualified adviser.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-incentive-plan](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-incentive-plan/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
