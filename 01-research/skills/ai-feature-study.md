---
id: 01-research/ai-feature-study
name: Study how people meet an AI feature's wrong answers
stage: 01-research
fires-when: An AI feature ships soon and nobody has watched real users meet a wrong, incomplete or refused answer; "AI feature user study", "how do users trust the AI output", "wrong answer testing", "wizard of oz for the AI", "what do users expect the AI to do".
inputs: [what the feature does and what it outputs, whether a model exists (working, partial or none), known wrong outputs from demos or pilots, the participants by role and situation]
output: work/01-research.md#ai-feature
draws-on: [ux-research-pack/uxr-ai-feature-study]
version: 1.0
updated: 2026-11-17
---

# Study how people meet an AI feature's wrong answers

A study that records what people expect from an AI feature and what they do when its output is wrong, incomplete or refused.

## Use when
- An AI feature will ship and its wrong-answer behaviour has not been observed with users.
- The question is what people expect and how they respond to errors, not whether they can find a button.
- No working model exists yet and a Wizard of Oz test is being considered.

## Not for
- Flow and task success on a predictable interface: use `usability-test-plan`.
- Rating issues already seen in sessions: use `usability-findings`.
- Ongoing AI quality measurement after launch: use `ai-feature-evaluation`.

## Inputs
- What the feature does, what it outputs and what the user does next with it.
- Whether a working model, a prototype or nothing yet exists.
- Known wrong outputs from demos or pilots, if any.
- The participants by role and situation, and any input they could bring from their own work.
- Anonymise real data first: replace names with P1, P2, and remove contact details and anything that identifies a person.
- If these are missing, start from a one-line description of the feature, and mark the plan as a first draft.

## Steps
1. Confirm what the feature outputs, what the user does with the output, the model status, and which wrong outputs worry the team most.
2. Before anyone touches the feature, ask participants how they do the task today and what they expect the feature to do and not do. Record their words exactly.
3. Build tasks on the participant's own real input, such as their document or query, where the consent allows it. Otherwise use realistic inputs they choose. Do not use only scripted inputs that always work.
4. Plan wrong-answer scenarios in advance: a plausible wrong output, an incomplete one, and a refusal. For each, log what the participant does: notices it, checks it, corrects it, abandons the task, or trusts it over their own judgement. Note whether they can correct the output quickly, dismiss it, or see why it answered as it did.
5. After each task, ask trust and correction questions. Start with behaviour, then ask: what would you check before using this, how would you fix it, and would you act on it as it is?
6. If no model exists, plan a Wizard of Oz test. A person produces the responses behind the interface. Write the rules (closed and scripted, open, or a mix), script the wrong answers too, and pilot the set-up.
7. Plan the analysis: mismatches between expectation and behaviour, recovery in each wrong-answer scenario, and counts as "[n] of [N] participants" per group.

## Guardrails
- The study stays on expectations, wrong answers and trust. Flow and task success belong to a usability test.
- Real participants meet the AI's wrong answers. Claude never role-plays a user to test the feature.
- Participants' real inputs are anonymised before anything is pasted into Claude.
- Trust is reported per scenario, as behaviour. Never rate a person.
- Consent must cover the use of the participant's own inputs. Check with your privacy lead or a qualified adviser.

## Output
Write to `work/01-research.md#ai-feature`:

```markdown
# AI feature user study plan
**Feature:** [name] | **Model status:** [working / partial / Wizard of Oz] | **Participants:** [P1, P2]

## Mental model and expectations
- Today's task: [how they do it now] | Expectation question (asked before first use): [question]

## Tasks on real inputs
| Task | Input source (theirs, anonymised) | What a correct output looks like |
|---|---|---|
| [task] | [their own document or query] | [criteria set before sessions] |

## Wrong-answer scenarios
| Scenario | Type (plausible wrong / incomplete / refusal) | What to watch | Logged as |
|---|---|---|---|
| [scenario] | [type] | [correction, dismissal, explanation sought] | [notice / check / correct / abandon / over-trust] |

## Trust and correction checks
1. What would you check before using this?
2. How would you fix it?
3. Would you act on it as it is?

## Wizard of Oz rules (if no model)
- Wizard type: [closed / open / mixed] | Scripted wrong answers: [list] | Pilot: [date]

## Decision
[Product lead] decides by [date] which wrong-answer scenarios go into the sessions, and whether a Wizard of Oz set-up is needed.
```

## Done when
- Expectations are captured before first use, in the participant's own words.
- At least one wrong, one incomplete and one refusal scenario is scripted, including the wizard's script.
- Trust is logged per scenario as behaviour, with counts per group.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-ai-feature-study](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-ai-feature-study/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
