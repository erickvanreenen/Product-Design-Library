---
id: 01-research/contextual-inquiry
name: Plan and run a contextual inquiry
stage: 01-research
fires-when: What users say and what they do look like two different stories, or a team needs to watch work where it happens; "contextual inquiry", "observe users at work", "field visit plan", "watch how they really do it", "site visit notes".
inputs: [the research questions or the research plan, where and when the work happens, who the participants are by role and situation, the access the team has]
output: work/01-research.md#contextual
draws-on: [ux-research-pack/uxr-contextual-inquiry]
version: 1.0
updated: 2026-11-17
---

# Plan and run a contextual inquiry

A plan for watching people do their real work in their real setting, asking about it as it happens and checking each interpretation with the person.

## Use when
- What people say in interviews differs from what they do.
- The work depends on documents, devices, workarounds or interruptions.
- A visit to the place of work is possible.

## Not for
- A past decision, or work that cannot be observed: use `interview-guide`.
- Clean notes from one finished session: use `interview-debrief`.
- Coding notes across several participants: use `thematic-analysis`.

## Inputs
- The research questions, or the research plan if one exists.
- Where and when the work happens, and who the participants are by role and situation (P1, P2). Record what access the team has.
- Any known site rules, such as photos, screens or confidentiality.
- If these are missing, start from one research question and one place of work, and mark the plan as a first draft.

## Steps
1. Confirm which research questions the visit serves, where and at what moment the behaviour happens, and who on site must agree to the visit.
2. Set the place and time. Choose the real setting and the moment the work peaks, with real documents and devices. Set the visit length and how many visits fit in a day, leaving time between visits for notes.
3. Adopt the stance: the participant is the expert and the researcher the apprentice. Watch the work, ask about it as it happens, and say what you think it means so the participant can correct you. An apprentice who lectures has stopped observing.
4. Plan the session in four parts: a primer (rapport, purpose, confidentiality), a transition (say you will interrupt with questions), the observation itself with questions on the research focus, and a wrap-up that summarises back to the participant.
5. Decide what to watch: workarounds, personal tools and notes, interruptions, handoffs to other people, hesitations, and one open row for the unexpected. Use two people where possible, one watching and one writing.
6. Build a note grid: time, what happened, what they used, what they said (verbatim), and interpretation, marked as such. Agree permissions in advance: the participant and the site owner agree to the visit, photos only with permission, no screens showing other people's data, and bystanders are never recorded.
7. Book a debrief for the same day as each visit.

## Guardrails
- Quotes are verbatim. An interpretation is never written as an observation.
- Interpretations are checked with the participant before leaving, or marked "not checked".
- Bystanders are not recorded or described, and colleagues are never assessed.
- Consent and site data rules are checked with your privacy lead or a qualified adviser.
- Claude plans the visit. Only what was observed goes in the notes, and interpretation is marked.

## Output
Write to `work/01-research.md#contextual`:

```markdown
# Contextual inquiry plan
**Study:** [name] | **Research questions:** [RQ1, RQ2] | **Visits:** [P1, P2]

## Where and when
| Participant | Place | Moment of the work | Visit length | Observers |
|---|---|---|---|---|
| P1 | [site or remote setup] | [when the work happens] | [length set by research lead] | [moderator, note taker] |

## Session parts
1. Primer: [rapport, goals, confidentiality]
2. Transition: [how you move into observing]
3. Observation and questions: [focus per research question]
4. Wrap-up: [what you summarise back for correction]

## What to watch
- Workarounds / personal tools and notes / interruptions / handoffs / hesitations / unexpected

## Note grid
| Time | What happened | What they used | What they said (verbatim) | Interpretation (marked) |
|---|---|---|---|---|
| [hh:mm] | [observed action] | [tool or document] | ["exact words"] | [interpretation; checked with P1: yes or no] |

## Permissions and safety
- Participant consent: [form and version] | Site agreement: [who, when] | Photos: [allowed or not] | Emergency step: [step]

## Decision
[Research lead] confirms visit dates and the site agreement by [date]. Each debrief is booked for the same day as its visit.
```

## Done when
- Every visit has a place, a moment, a length and named observers.
- The note grid separates what was seen and said from interpretation.
- Site permissions and photo rules are agreed before the visit, and each debrief is booked.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-contextual-inquiry](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-contextual-inquiry/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
