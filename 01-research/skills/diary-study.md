---
id: 01-research/diary-study
name: Plan a diary study
stage: 01-research
fires-when: A behaviour happens across days or weeks and cannot be recalled in an interview; "diary study", "log the moments as they happen", "longitudinal study", "how do people use this over a few weeks", "daily entries from participants".
inputs: [the research questions and the behaviour to be seen over time, the participants by behaviour, how they will log (app, form, messages or voice notes)]
output: work/01-research.md#diary
draws-on: [ux-research-pack/uxr-diary-study]
version: 1.0
updated: 2026-11-17
---

# Plan a diary study

A plan for participants to log moments as they happen over a set period, designed so the logging is fair to ask and the pattern can be seen.

## Use when
- The behaviour recurs in real life across days or weeks.
- Participants cannot recall the behaviour accurately in an interview.
- The logging design must be settled before recruiting.

## Not for
- A one-off decision, or behaviour people recall well: use `interview-guide`.
- Coding entries that are already in: use `thematic-analysis`. This plan covers design and the coding plan only.

## Inputs
- The research questions and the behaviour to be observed over time.
- Who takes part, in behaviour terms, and how they will log.
- If these are missing, start from the behaviour and one research question, and mark the plan as a first draft.

## Steps
1. Confirm the research questions, how and when the behaviour happens in real life, and how participants can log.
2. Run a fit check. Recurring, in-context behaviour over time suits a diary. A one-off decision belongs in an interview, so say so if that is the case.
3. Choose the logging design that matches how the behaviour occurs: event-based (each time it happens), interval-based (at a set time each day), or signal-based (when prompted).
4. Write entry prompts. Each asks about the moment just lived and can be answered in a few minutes. Photos and voice notes can be allowed. State the burden: entries per day, times minutes per entry, times days. Trim the plan until the burden is fair.
5. Plan the phases: planning, an onboarding call (how to log, a practice entry, what not to capture), the logging period with reminders on a set schedule, and a post-study interview with each participant.
6. Plan for drop-off. Over-recruit by a number you set, check in when entries stop, and pay in stages at milestones using the incentive plan. Report missing entries as missing.
7. Write the coding plan: tag entries to research questions as they arrive, note questions for the post-study interview, and pass codes to thematic analysis.

## Guardrails
- A diary is a standing request for a participant's attention. Every prompt must justify the interruption.
- Prompts never ask for other people's identifying details.
- Onboarding discourages photos showing faces or personal screens. For what consent covers, check with your privacy lead or a qualified adviser.
- Incentive amounts stay blank for the budget owner. Claude does not suggest a rate.
- Entries come from real people's days. Missing entries are reported, never filled.

## Output
Write to `work/01-research.md#diary`:

```markdown
# Diary study plan
**Behaviour over time:** [behaviour] | **Logging design:** [event / interval / signal] | **Length:** [days, set by you] | **Participants:** [n, plus over-recruit]

## Entry prompts
| Moment | Prompt (verbatim) | Format | Time to answer |
|---|---|---|---|
| [moment] | "[prompt about the moment just lived]" | [text / photo / voice] | [minutes] |

**Burden:** [entries per day] x [minutes per entry] x [days] = [total minutes]

## Schedule
| Phase | When | What happens | Owner |
|---|---|---|---|
| Onboarding call | [date] | How to log, practice entry, what not to capture | [name] |
| Logging and reminders | [dates, reminder times] | [reminder wording] | [name] |
| Check-in on silence | [after n days without entries] | [message] | [name] |
| Post-study interview | [dates] | Walk through entries with each participant | [name] |

## Drop-off and incentives
Over-recruit: [n]. Milestones and amounts: from the participant incentive plan, amounts left blank.

## Coding plan
| Research question | Entry tags | Follow-up for the post-study interview |
|---|---|---|
| [RQ] | [tags] | [question] |

## Decision
[Research lead] approves the prompts and burden after a practice entry, by [date], before recruiting opens.
```

## Done when
- The logging design matches how the behaviour occurs, and the fit check is written.
- Every prompt asks about one moment, and the burden is stated and agreed.
- Onboarding, reminders, the check-in on silence and the post-study interviews each have an owner and a date.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-diary-study](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-diary-study/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
