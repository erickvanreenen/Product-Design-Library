---
id: 00-governance/evidence-trace-audit
name: Trace every claim in a draft to its evidence
stage: 00-governance
fires-when: A deck, report or insight list is about to be shared and nobody has checked where each claim came from; "check the evidence", "trace these claims", "is this deck backed up", "audit the quotes before the readout".
inputs: [the draft deck, report or insight list including captions and chart labels, the evidence files: transcripts or debriefs, codebook, findings, survey analysis, data rows]
output: work/evidence-trace.md
draws-on: [ux-research-pack/uxr-evidence-trace-audit]
version: 1.0
updated: 2026-11-17
---

# Trace every claim in a draft to its evidence

An audit that lists each claim in a finished draft, links it to the evidence behind it, and flags what cannot be traced, with one fix per flag.

## Use when
- A research readout, deck or report is about to be shared.
- Insights have been written and need checking before they reach decision makers.
- A draft includes quotes, percentages or "most users" statements.

## Not for
- Synthetic persona answers offered before a study: use `synthetic-user-check`.
- Claims that are not yet written: run `insight-statements` first.

## Inputs
- The draft: the text, including chart labels, captions and speaker notes.
- The evidence: transcripts or debriefs, the codebook, findings, survey analysis and data rows.
- Anonymise first: replace names with P1, P2, and remove contact details, employers and anything that identifies a person.
- If the evidence is missing, mark every claim "untraced, evidence not provided" and mark the audit as a first draft.

## Steps
1. Confirm which files count as the source of evidence, the minimum number of participants that may back a word such as "most" or a theme, and who applies the fixes.
2. Split the draft into single claims, one statement per row, including chart labels, captions and speaker notes.
3. Trace each claim to its evidence: a quote with participant id and timestamp, a session, a data row or an analysis artefact. Mark it traced, partly traced or untraced.
4. Check every quotation against the transcript. Flag any paraphrase in quotation marks, any two quotes merged into one, and any quote cut so that it means something else.
5. Flag thin evidence: "users", "most", "everyone", or a theme backed by fewer participants than the minimum from step 1. Rewrite each with its count, "[n] of [N] participants".
6. Flag synthetic or AI-written content presented as user data, including persona quotes, generated "user feedback" and themes with no source. Remove such content from the findings.
7. Write one fix per flagged claim: add evidence, soften to the count, mark as a hypothesis, or cut it. Claude does not supply missing evidence.

## Guardrails
- Flags describe claims, never the people who wrote them. No author is named.
- A claim counts as traced only when its evidence has been provided. A claim that says evidence exists is untraced until it is shown.
- Quote checks compare exact words. "Close enough" is a mismatch.
- Softened rewrites use the real count, never a rounder word.
- Claude never invents evidence to close a flag.

## Output
Write to `work/evidence-trace.md`:

```markdown
# Evidence trace audit
**Draft:** [name, version] | **Evidence provided:** [files] | **Claims:** [N] | **Minimum for "most" or a theme:** [set by research lead]

## Claim trace
| # | Claim (as written) | Evidence | Status |
|---|---|---|---|
| 1 | [claim] | [P2 12:04 / session / data row / artefact] | [traced / partly traced / untraced] |

## Flags
| # | Flag | Detail |
|---|---|---|
| 1 | [untraced / thin evidence / quote mismatch / synthetic as user data] | [what does not match, with the source text] |

## Fix list
| # | Fix | Rewrite (if softened) |
|---|---|---|
| 1 | [add evidence / soften to count / mark as hypothesis / cut] | [claim with "[n] of [N] participants"] |

## Summary
Traced: [n] of [N] claims | Partly traced: [n] | Untraced: [n] | Synthetic flagged: [n]

## Decision
[Research lead] approves the fixed draft, or holds it, by [date, before the share date].
```

## Done when
- Every claim in the draft, including captions and chart labels, has a row and a status.
- Every quotation has been compared with its transcript, and each mismatch is flagged with the source text.
- Every flag has one fix, and synthetic content is removed from the findings.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-evidence-trace-audit](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-evidence-trace-audit/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
