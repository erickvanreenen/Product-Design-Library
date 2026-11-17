---
id: 01-research/interview-debrief
name: Write same-day debrief notes for a session
stage: 01-research
fires-when: A research session has just finished and the notes are a wall of text, or a team wants clean, quotable notes from one interview or visit; "debrief this session", "clean up my interview notes", "same-day notes", "session summary with quotes".
inputs: [the transcript, typed notes or both from one session, with its date and method, the interview guide and the version used]
output: work/01-research.md#debriefs
draws-on: [ux-research-pack/uxr-interview-debrief]
version: 1.0
updated: 2026-11-17
---

# Write same-day debrief notes for a session

Notes from one session, written the same day, with verbatim quotes, observations and interpretations kept apart, and surprises recorded.

## Use when
- A session has just ended and the notes need organising before memory changes them.
- Several sessions run back to back.
- Notes must be ready for later synthesis.

## Not for
- Patterns across all sessions: use `thematic-analysis`. A debrief covers one session and names no themes.
- Ratings of issues by task from a usability test: use `usability-findings`.

## Inputs
- The transcript, typed notes or both, from one session, with its date and method.
- The interview guide and the version used.
- Anonymise first: replace names with P1, P2, and remove contact details, employers and anything that identifies a person.
- If these are missing, start from the raw notes for one session, and mark the debrief as a first draft.

## Steps
1. Record which session this is: participant id, date, method, guide version and observers.
2. Write the header with the participant id only. If a name, employer or contact detail appears, leave it out and ask for it to be removed from the chat.
3. List key quotes verbatim with timestamps, grouped by the guide's sections. Use the participant's exact words. Mark gaps as "[inaudible, hh:mm]". Never fill a gap.
4. Write observations, one per line: what the participant did or said, as seen or heard.
5. Write interpretations in their own list. Each one is labelled as an interpretation and linked to the observation it reads.
6. Record surprises: anything that broke an expectation, and the assumption or research question it touches.
7. Note follow-up: questions to add or change in the guide, items to verify, and gaps in the record, such as a failed recording, notes only, or an observer who joined late.

## Guardrails
- One session per debrief, written the same day.
- No paraphrase inside quotation marks. Never merge or sharpen a quote.
- No comment on the participant as a person. Notes describe what happened.
- Claude never fills a gap in the notes.
- No theme is named in a single-session debrief.

## Output
Write to `work/01-research.md#debriefs`:

```markdown
# Interview debrief notes
**Participant:** P1 | **Date:** [date] | **Method:** [interview / visit / other] | **Guide version:** [v] | **Observers:** [roles]
**Evidence base:** one session; [transcript and notes / notes only]

## Key quotes by section
| Section | Timestamp | Quote (verbatim) |
|---|---|---|
| [section from guide] | [hh:mm] | ["exact words"] |

## Observations
- O1: [what P1 did or said, as seen or heard]

## Interpretations
- I1 (of O1): [what it might mean]

## Surprises
| Surprise | Assumption or research question it touches |
|---|---|
| [what broke an expectation] | [assumption or RQ] |

## Follow-up
- For the next session: [question to add or change]
- To verify: [item] | Gaps in the record: [what is missing]

## Decision
[Moderator] decides before the next session which guide changes to make. Debriefs go to [analysis owner].
```

## Done when
- The header holds a participant id and no name, employer or contact detail.
- Every quote is verbatim with a timestamp, and every gap is marked rather than filled.
- Observations and interpretations are in separate lists, and no theme is named.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-interview-debrief](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-interview-debrief/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
