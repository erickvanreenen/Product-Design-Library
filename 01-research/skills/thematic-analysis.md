---
id: 01-research/thematic-analysis
name: Code interviews into themes with quotes kept
stage: 01-research
fires-when: Several sessions are done and the team wants to know what came up across them; "thematic analysis", "themes from these interviews", "code the transcripts", "what patterns are in the interviews", "affinity map the notes".
inputs: [transcripts or interview debrief notes, one file or block per participant id, the research questions and the guide version used]
output: work/01-research.md#themes
draws-on: [ux-research-pack/uxr-thematic-analysis]
version: 1.0
updated: 2026-11-17
---

# Code interviews into themes with quotes kept

A coded analysis of several sessions, where each theme has a count of participants, verbatim quotes, and the counter-examples kept beside it.

## Use when
- Several interview transcripts or debriefs are ready to analyse together.
- The team wants themes with evidence rather than impressions.
- Single voices need to be separated from patterns.

## Not for
- Task-based test sessions with completion and severity: use `usability-findings`.
- Open text in a survey export: use `survey-analysis`.
- The "so what": run this first, then `insight-statements`.

## Inputs
- Transcripts or interview debrief notes, one file or block per participant id.
- The research questions and the guide version used.
- Anonymise first: replace names with P1, P2, and remove contact details, employers and anything that identifies a person.
- If these are missing, start from the session notes that exist, state how many sessions they cover, and mark the output as a first draft.

## Steps
1. Confirm the research questions that frame the coding, whether a codebook from an earlier round can be reused, and the minimum number of participants needed before something counts as a theme.
2. State the evidence base: which sessions have full transcripts, which have notes only, and what is missing. Read everything once before writing any code.
3. Code the data. Each code is a short label with a one-line definition, one example that fits and one that does not, so two people would code a passage the same way. Merge near-duplicate codes early.
4. Group related codes into candidate themes. Check each one against the data by going back to the passages, counting distinct participants, and dropping or splitting any theme that only holds together because of its label.
5. For each theme, write its definition, its count as "[n] of [N] participants", verbatim quotes with participant id and timestamp, and any counter-examples. Keep counter-examples inside the theme's entry, not in a footnote.
6. List anything from a single participant under single-voice observations, kept apart from themes. Note where the codes disagree with what the team expected, because that list is often the most useful part.
7. Prepare an affinity export: one quote or observation per note, with its participant id, clustered under the theme names, so the team can rearrange it on a shared board.

## Guardrails
- Themes describe what came up and how often. Interpretation waits for the insight step.
- Quotes are verbatim. Never put a paraphrase in quotation marks.
- Never write "users say", "most users" or "everyone" without a count.
- No characterisation of a participant. Ids only, never names.
- The counts are a reporting choice made by the analyst, not a measure of truth. A second coder confirms the themes.

## Output
Write to `work/01-research.md#themes`:

```markdown
# Codebook and themes
**Study:** [name] | **Sessions:** [N] ([n] transcripts, [n] notes only) | **Missing:** [gaps] | **Theme minimum:** [set by research lead]

## Codebook
| Code | Definition | Fits | Does not fit |
|---|---|---|---|
| [code] | [one line] | [example] | [example] |

## Themes
| Theme | Definition | Count | Quotes (id, timestamp) | Counter-examples (id) |
|---|---|---|---|---|
| [theme] | [one line] | [n] of [N] participants | "[verbatim]" (P1, 12:04) | [what P2 said or did] |

## Single-voice observations
- [observation] (P3)

## Affinity export
- [theme name]: "[quote]" (P1) / [observation] (P4)

## Open questions
- [what the data cannot answer, and the session that would]

## Decision
[Research lead] confirms the themes and codebook with a second coder by [date], before insights are written.
```

## Done when
- Every theme has a count as "[n] of [N] participants" and at least one verbatim quote with an id.
- Every theme was checked for counter-examples, and any found sit in its entry.
- Single-voice observations are separate from themes, and the evidence base says what is missing.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-thematic-analysis](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-thematic-analysis/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
