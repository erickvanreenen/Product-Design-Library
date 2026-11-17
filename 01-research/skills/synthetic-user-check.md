---
id: 01-research/synthetic-user-check
name: Check synthetic user answers against real evidence
stage: 01-research
fires-when: Someone says "just ask the AI personas", or pastes synthetic interview answers, simulated users or AI "user feedback" into a deck or report; "check these persona answers", "can we use synthetic users", "is this AI user feedback real".
inputs: [the synthetic output as produced, with the prompt if available, any real evidence held (transcripts, debriefs, codebook, survey data, past reports)]
output: work/synthetic-check.md
draws-on: [ux-research-pack/uxr-synthetic-user-check]
version: 1.0
updated: 2026-11-17
---

# Check synthetic user answers against real evidence

Tests each claim in synthetic user output against real evidence, and separates what may become a hypothesis from what must be rejected as a finding.

## Use when
- Synthetic persona answers or simulated interviews are about to shape a decision or a readout.
- AI-generated "user feedback" is quoted as if users said it.
- A team proposes replacing real research with synthetic users.

## Not for
- Tracing every claim in a finished deck, synthetic or not: use `evidence-trace-audit`.
- Planning the real study: use `research-plan`. Assumptions go to `assumptions-and-bets`.
- Creating synthetic answers. This skill never does that.

## Inputs
- The synthetic output as it was produced, with its prompt if it is available.
- Any real evidence held: transcripts, debriefs, codebook, survey data, past reports.
- Anonymise real data first: replace names with P1, P2, and remove contact details and anything that identifies a person.
- With no real evidence, still check the claims. Every verdict reads "no real evidence", and the output says so at the top.

## Steps
1. Confirm where the synthetic answers came from and with which prompt, which decision they feed, and what real evidence exists.
2. Mark the whole input as SYNTHETIC at the top. Split it into single claims, one statement about what people think, do or want per row.
3. Match each claim against the real evidence. Mark it supported (verbatim quote with participant id), contradicted (verbatim quote), or no real evidence. A supported claim is credited to the real quote, never to the synthetic answer.
4. Check each claim for known failure modes: overpraise, generic justification, imagined experience, believable detail with no source, and a claim to speak for a whole group. Synthetic output can look fluent and agreeable while being unfounded, so test the content rather than the tone.
5. Give each claim a verdict. Contradicted claims are rejected. Unsupported claims become hypotheses, labelled as hypotheses, never as findings.
6. For every hypothesis, name the real study that would test it: the method, who, how many, and the link to the research plan.

## Guardrails
- Never generate synthetic answers, even for comparison.
- Never treat a synthetic answer as a participant or as user evidence.
- Real quotes are verbatim, with a participant id. Synthetic text is never shown in quotation marks as a user quote.
- Counts refer to real participants only, written "[n] of [N]".
- Synthetic answers are at most a source of hypotheses. They are never used to validate a design or to describe behaviour or a niche group.

## Output
Write to `work/synthetic-check.md`:

```markdown
# Synthetic answer evidence check
**Input:** SYNTHETIC, [source and prompt] | **Used for:** [decision] | **Real evidence read:** [list or "none"]

## Claims against real evidence
| # | Synthetic claim | Real evidence (quote, participant id) | Match | Failure modes seen |
|---|---|---|---|---|
| 1 | [claim] | [quote, P#] or none | [supported / contradicted / no real evidence] | [overpraise / generic / imagined / unsourced detail / speaks for a group] |

## Hypotheses to test (not findings)
| # | Hypothesis | Real study that would test it | Who | How many |
|---|---|---|---|---|
| 1 | [claim rewritten as a belief] | [method] | [group] | [n, set by research lead] |

## Rejected as findings
| # | Claim | Why rejected |
|---|---|---|
| 1 | [claim] | [contradicted by P# / no evidence and presented as a finding] |

## Decision
[Research lead] removes rejected claims from [deck or document] and adds the hypotheses to the research plan, agreed with [product lead] by [date].
```

## Done when
- The input is marked SYNTHETIC and split into single claims.
- Every claim has a match against real evidence, or reads "no real evidence".
- No synthetic claim appears as a finding, and every hypothesis names a real study.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-synthetic-user-check](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-synthetic-user-check/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
