---
id: 01-research/recruitment-brief
name: Write a participant recruitment brief
stage: 01-research
fires-when: Sessions are coming up and nobody owns booking real participants; "who do we recruit", "write a recruitment brief", "book participants for next week", "brief the recruitment agency", "no-shows keep breaking sessions".
inputs: [the research plan or research questions, method, session format and dates, the groups the team wants to hear from in its own words, any channel already available]
output: work/01-research.md#recruitment
draws-on: [ux-research-pack/uxr-recruitment-brief]
version: 1.0
updated: 2026-11-17
---

# Write a participant recruitment brief

A brief that states who to recruit in behaviour terms, who would waste a slot, which channels to use, and who owns the bookings.

## Use when
- Research sessions have dates and nobody has been named to book participants.
- A recruitment agency or panel needs a written brief.
- Sessions keep losing people to no-shows or to the wrong participants.

## Not for
- Writing screening questions: use `participant-screener`.
- Setting incentive amounts: use `participant-incentives`.
- Limiting how often the same people are contacted: use `participant-database`.

## Inputs
- The research plan, or the research questions, method, session format and dates.
- The groups the team wants to hear from, in its own words, and any channel already on offer (customer list, panel, agency).
- If these are missing, start from the research question and the session dates, and mark the brief as a first draft.
- Anonymise real data first: replace names with P1, P2, and remove contact details and anything that identifies a person.

## Steps
1. Confirm three things: the decision the study informs, the fixed format and dates, and the named person who owns recruiting.
2. Set out the session facts: dates, times, length, remote or in person, and the number of participants.
3. Turn each group into criteria about what people did recently ("did X in the last [period]"), not about who they are. Add a column for who would waste a slot, such as people who work in the field, took part in research recently, or know the team.
4. Set a quota for each group. State that disabled people and people with limited digital skills are welcome, because recruiters often exclude them by default.
5. List channels in order, each with a named owner and any sign-off needed. Using a customer list needs a named sign-off.
6. Build a booking tracker keyed by participant id and slot, with status (invited, confirmed, attended, no-show). Set the number of extra people to book as a no-show buffer.
7. List fraud checks for booking and for the start of each session: screener answers that do not match what the person says, generic answers, and cameras avoided where video was agreed. A mismatch goes to the owner for review. Nobody is labelled.
8. Draft the invitation and confirmation messages for the owner to send.

## Guardrails
- Every group has one behaviour criterion with a recency, and every channel has one owner. Never "the team".
- The tracker holds ids and slots, not contact details. Contact details stay in the team's approved tool.
- The incentive is a pointer to the incentive plan, never an amount.
- A fraud check flags a mismatch for a person to review. It is never a verdict on someone.
- Claude does not contact anyone.
- A quota that stays empty is reported as a gap. Never fill it with convenient people.
- For questions on using customer data, check with your privacy lead or a qualified adviser.

## Output
Write to `work/01-research.md#recruitment`:

```markdown
# Participant recruitment brief
**Study:** [name] | **Owner:** [name, role] | **Sessions:** [dates, times, length, remote or in person]

## Who we need
| Group | Behaviour and recency criterion | Quota | Who would waste a slot |
|---|---|---|---|
| [group] | [did X in the last period] | [n] | [works in the field / took part recently / knows the team] |

## Channels
| Order | Channel | Owner | Sign-off needed |
|---|---|---|---|
| 1 | [customer list / panel / agency / intercept / network] | [name] | [who signs, or none] |

**Incentive:** see the participant incentive plan | **No-show buffer:** [n extra, set by owner]

## Booking tracker
| Slot | Participant id | Status | Confirmations sent |
|---|---|---|---|
| [date, time] | P1 | [invited / confirmed / attended / no-show] | [dates] |

## Fraud checks and gaps
- [check: screener against session answers / generic answers / camera avoided], at [booking or session start], flagged to [owner]
- Gap: [quota not filled, reported as a gap]

## Decision
[Owner] confirms channels and quotas by [date]. [Research lead] decides by [date] whether to run, reschedule or narrow the study if a quota stays empty.
```

## Done when
- Every criterion is a behaviour with a recency, and every channel has a named owner.
- The tracker holds participant ids and slots only.
- The owner has confirmed channels and quotas, and a named person has decided what to do about any gap.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-recruitment-brief](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-recruitment-brief/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
