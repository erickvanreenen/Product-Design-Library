---
id: 07-qa-accessibility/usability-findings
name: Turn usability sessions into rated findings
stage: 07-qa-accessibility
fires-when: Usability sessions are done and the team needs to know what happened on each task and which problems matter most; "usability findings", "rate these usability issues", "severity ratings", "did they complete the task", "rainbow spreadsheet", "what do the test notes say".
inputs: [session notes, observer grids or transcripts per participant id with timestamps, the test plan with its tasks and success criteria set before testing]
output: work/07-qa-report.md#usability-findings
draws-on: [ux-research-pack/uxr-usability-findings]
version: 1.0
updated: 2026-11-17
---

# Turn usability sessions into rated findings

A set of task results, a shared observation sheet, and a list of usability issues rated by severity, each with evidence from the sessions.

## Use when
- Moderated or unmoderated sessions have finished and the recordings are still easy to find.
- The team says a test "went well" but the notes show failures.
- Usability problems need to be ranked for a fix decision.

## Not for
- Open interviews with no tasks: use `thematic-analysis`.
- Comparing task success, time or SUS across rounds: use `usability-benchmark`. This skill rates problems and does not produce a score.

## Inputs
- Session notes, observer grids or transcripts for each participant id, with timestamps.
- The test plan, with its tasks and the success criteria set before testing.
- Anonymise first: replace names with P1, P2, and remove contact details, employers and anything that identifies a person.
- If these are missing, start from the task list and any notes that exist, and mark the findings as a first draft.

## Steps
1. Confirm the success criteria for each task, which were set before testing, who else will rate severity, and which tasks matter most to the decision.
2. For each task, count the participants who completed it, completed it with help, and did not complete it, as "[n] of [N]" against the criteria. Never move the criteria after seeing the data.
3. For each task, set what people did beside what they said. Where the two differ, behaviour leads, and the gap is logged as a finding.
4. Build a rainbow sheet: one observation per row, and a mark under each participant id who showed it. Merge rows that describe the same behaviour in different words.
5. Write the issue list. Each issue has one problem, where it happens, and its evidence: participant ids, verbatim quotes and timestamps. One cause can show up on several screens; record it once.
6. Propose a severity for each issue using frequency, impact (how hard it is to get past) and persistence (once, or every time). Use this scale: 0 not a problem, 1 cosmetic, 2 minor, 3 major, 4 catastrophic. Mark each one "proposed" until the team confirms it. Ask at least two raters to score, because single raters disagree.
7. List the clips to pull: the timestamps that show each issue rated 3 or 4.

## Guardrails
- Behaviour leads. What people said never overrides what they did.
- Severity rates problems, never people. No "struggling participant" labels appear in the shared output.
- Quotes are verbatim. Claude never invents a completion count or a timing.
- Every issue cites observed sessions. Claude does not add an issue that no session shows.
- Only the team confirms severity. Claude's rating is always marked "proposed".

## Output
Write to `work/07-qa-report.md#usability-findings`:

```markdown
# Usability test findings
**Study:** [name] | **Sessions:** [N] | **Prototype or build:** [version] | **Raters:** [roles]

## Task results
| Task | Success criterion | Completed | With help | Not completed | Did vs said |
|---|---|---|---|---|---|
| [task] | [set before testing] | [n] of [N] | [n] of [N] | [n] of [N] | [gap, with ids] |

## Rainbow sheet
| Observation | P1 | P2 | P3 |
|---|---|---|---|
| [what was seen] | x | | x |

## Issues by severity
| Issue | Where | Evidence (ids, quotes, timestamps) | Frequency | Impact | Persistence | Severity (0 to 4) |
|---|---|---|---|---|---|---|
| [problem] | [screen, step] | P2 "[verbatim]" [mm:ss] | [n] of [N] | [note] | [once / repeated] | [proposed / confirmed] |

## Clips to pull
- [issue]: P2 [mm:ss to mm:ss]

## Decision
[Product lead] decides by [date] which severity 3 and 4 issues are fixed before release.
```

## Done when
- Every task shows completed, with help and not completed as "[n] of [N]" against criteria set before testing.
- Every issue cites participant ids and at least one timestamp or quote.
- Every severity is marked proposed or confirmed, and every severe issue has a clip.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-usability-findings](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-usability-findings/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
