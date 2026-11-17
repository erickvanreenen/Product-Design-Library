---
id: 08-analysis/usability-benchmark
name: Run a usability benchmark across rounds
stage: 08-analysis
fires-when: Leadership asks whether a redesign made things better and there is no baseline; "usability benchmark", "did the redesign improve it", "track task success over rounds", "SUS and SEQ over time", "compare before and after".
inputs: [the flows to track, the comparison point (previous version, before and after a redesign, or a set date), the cadence of rounds, any results already collected per task and per session]
output: work/08-measurement.md#benchmark
draws-on: [ux-research-pack/uxr-usability-benchmark]
version: 1.0
updated: 2026-11-17
---

# Run a usability benchmark across rounds

A protocol that fixes the tasks and metrics before any data exists, so that each round can be compared with the last on the same terms.

## Use when
- A redesign needs to be compared with what came before.
- Several rounds of testing will run on the same flows.
- No baseline exists yet and one must be set before the first measured round.

## Not for
- Finding and rating problems from one round: use `usability-findings`.
- Questionnaire data outside test sessions: use `survey-analysis`.

## Inputs
- The flows to track, the comparison point and when each round runs.
- Results already collected, if any rounds have run, per task and per session, anonymised as P1, P2.
- If none exist, build the protocol with every result cell reading "not yet collected", and mark it as a first draft.

## Steps
1. Confirm the comparison point, the flows that matter to the decision, and how many sessions can run in each round.
2. Freeze the tasks: the same wording, test data and start point in every round. Log any change, because a change breaks the comparison.
3. Define each metric before any data is collected. Task success is binary, with criteria per task. Time on task uses successful attempts only, and benchmark sessions do not use think-aloud. The Single Ease Question is asked after each task on a 7-point scale. The System Usability Scale is asked at the end of the session, with 10 items on a 5-point scale.
4. Write the SUS scoring steps into the protocol: for odd items subtract 1, for even items subtract the answer from 5, add the results, and multiply by 2.5 to give a score from 0 to 100.
5. State the sample. Benchmarks need larger samples than qualitative rounds. The research lead sets the number, and the note says what that sample can and cannot show.
6. Fill the results table only from sessions that were actually run and pasted in, per task and per round, with n. Empty cells read "not yet collected". Never estimate, round or extrapolate a score.
7. Name the owner, the re-run date, and the person who sets what counts as a change worth acting on. Set that threshold before the next round, not after seeing the results.

## Guardrails
- No industry average, norm or grade is quoted as a target. Only your own rounds are compared.
- SUS is reported as a score from 0 to 100, never as a percentage, and never as a diagnosis of why something fails.
- Results are reported per task and per round, not per participant.
- A person can rate a failed task as easy. A low success rate outranks a high satisfaction score.
- Claude never reports a metric it did not see collected.

## Output
Write to `work/08-measurement.md#benchmark`:

```markdown
# Usability benchmark study
**Comparison point:** [baseline vs comparison] | **Cadence:** [when] | **Owner:** [name]

## Frozen tasks
| # | Task wording | Start point and test data | Success criteria |
|---|---|---|---|
| 1 | "[task]" | [screen, data] | [criteria] |

## Metric definitions
| Metric | Definition | When collected |
|---|---|---|
| Task success | [binary, per criteria] | Each task |
| Time on task | [successful attempts only] | Each task |
| SEQ | 7-point: "Overall, how difficult or easy was the task to complete?" | After each task |
| SUS | 10 items, 5-point; odd items minus 1, even items 5 minus answer, sum x 2.5 | End of session |

## Results (from collected sessions only)
| Task | Round | n | Success | Time on task | SEQ | Source |
|---|---|---|---|---|---|---|
| 1 | baseline | [n] | not yet collected | not yet collected | not yet collected | [session files] |

**SUS per round:** baseline: not yet collected (n = ) | comparison: not yet collected (n = )

## Sample note
[Sample set by the research lead; what it can show; what it cannot show]

## Decision
[Named person] sets the change worth acting on by [date, before the next round], and owns the re-run on [date].
```

## Done when
- Tasks, data and start points are frozen, and every metric is defined before the first session.
- Every filled cell traces to a session that was run and pasted, with its n. Every other cell reads "not yet collected".
- The re-run date, the owner, and the person who sets the threshold for change are named.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-usability-benchmark](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-usability-benchmark/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
