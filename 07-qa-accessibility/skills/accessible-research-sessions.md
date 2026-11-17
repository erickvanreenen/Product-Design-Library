---
id: 07-qa-accessibility/accessible-research-sessions
name: Plan research sessions with disabled and older participants
stage: 07-qa-accessibility
fires-when: No disabled person has taken part in research, or a study must include people with access needs; "accessible research sessions", "recruit disabled users", "research with people who use screen readers", "access needs for participants", "older users in testing".
inputs: [the research plan or recruitment brief, the session format (remote, in their place or a lab), the tasks or topics planned, the consent form in use (work/consent.md if present)]
output: work/07-qa-report.md#accessible-sessions
draws-on: [ux-research-pack/uxr-accessible-sessions]
version: 1.0
updated: 2026-11-17
---

# Plan research sessions with disabled and older participants

Designs recruitment, access, consent and session setup so that disabled and older people can take part as themselves, using their own technology and settings.

## Use when
- Research has not yet included disabled people or older users.
- A study must include people with access needs.
- Sessions are being set up and access needs should be designed in, not patched on the day.

## Not for
- An accessibility audit, or any statement of conformance. Use `accessibility-audit`, and a specialist for conformance review.
- Writing the tasks and script: use `usability-test-plan`, then adapt it with this plan.
- Which accessibility law applies: check with a qualified adviser.

## Inputs
- The research plan or recruitment brief, and the session format.
- The tasks or topics planned, and the consent form in use.
- Anonymise real data first: replace names with P1, P2, and remove contact details and anything that identifies a person.
- If these are missing, start from the study goal and session format, and mark the plan as a first draft.

## Steps
1. Confirm the session format, the parts of the product the study covers, and who owns recruitment and consent.
2. Recruit on purpose. The recruitment brief says that disabled people and people with limited digital skills are welcome. Name channels that reach them, and aim for a spread of access needs: vision, hearing, motor, cognitive, and older users. The research lead sets the numbers.
3. Ask access needs in advance with an open question: format of materials, timing, breaks, interpreters or supporters, location, and anything else that helps. Keep only what is needed to run the session. Never record a diagnosis.
4. Use the participant's own assistive technology and settings, ideally in the place they normally use them. A lab set-up is the fallback, stated as one.
5. Prepare consent in accessible formats: easy read, large print, screen reader friendly, and verbal. Agree in advance whether a supporter or interpreter is present, and make clear that the participant still speaks for themselves.
6. Adjust the session: longer slots, fewer tasks, breaks, the moderator's pace, captions or sign language where needed. Pilot the set-up before the first real session.
7. Write an analysis note: findings are stated per person and per need, and never generalised to all disabled people.

## Guardrails
- Access needs are kept only to run the session. Treat them as special category data where they reveal health, and check with your privacy lead or a qualified adviser.
- Participants use their own assistive technology first. Never assume one setup stands for a whole group.
- No statement of what any accessibility law requires. Check with a qualified adviser.
- Claude never simulates how a disabled person would use the product. Disabled people take part themselves.
- One or two participants do not represent all disabled people, and the output says so.

## Output
Write to `work/07-qa-report.md#accessible-sessions`:

```markdown
# Accessible research session plan
**Study:** [name] | **Format:** [remote / their place / lab] | **Owner:** [role]

## Recruiting
| Access need | Channel | Owner | Welcome line in the brief |
|---|---|---|---|
| [vision / hearing / motor / cognitive / older users] | [channel] | [role] | [line] |

## Access needs asked in advance
- [open question text] | Stored under: [data plan reference]

## Set-up per participant
| Participant | Own assistive technology | Location | Consent format | Supporter or interpreter | Adjustments |
|---|---|---|---|---|---|
| P1 | [as the participant described] | [place] | [format] | [role agreed] | [breaks, length, pace] |

## Pilot
- [date, set-up tested, what changed]

## Analysis note
Findings are stated per participant and per need. [n] of [N] participants is never read as "disabled people".

## Decision
[Research lead] confirms recruitment channels and adjustments by [date]. Legal and consent questions go to your privacy lead or a qualified adviser.
```

## Done when
- The recruitment brief welcomes disabled people and older users, with named channels.
- Each participant's set-up, consent format and adjustments are recorded before the session.
- The analysis note and the adviser check are in the output.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-accessible-sessions](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-accessible-sessions/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
