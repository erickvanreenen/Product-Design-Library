---
id: 00-governance/research-data-plan
name: Write a research data handling plan
stage: 00-governance
fires-when: Recordings or transcripts sit in personal drives, nobody knows when data is deleted, or a study is about to start; "research data plan", "where do recordings live", "when do we delete transcripts", "data handling for this study", "anonymise before pasting".
inputs: [the study format, the tools for recording, transcription, notes and storage, who works on the data, the approved storage and retention rules the privacy lead has set]
output: work/data-plan.md
draws-on: [ux-research-pack/uxr-data-handling-plan]
version: 1.0
updated: 2026-11-17
---

# Write a research data handling plan

A plan that lists each type of data a study collects, where it lives, who can see it, and when it is deleted.

## Use when
- A study is about to start and nobody has written down where its data goes.
- Recordings or transcripts sit outside approved storage.
- Research material is about to be pasted into an AI tool.

## Not for
- The standing contact list across studies: use `participant-database`.
- The wording participants read and agree to: use `consent-form`.

## Inputs
- The study format, the tools used for recording, transcription, notes and storage, and who works on the data.
- The approved storage and any retention rules the privacy lead has already set.
- Anonymise real data first: replace names with P1, P2, and remove contact details and anything that identifies a person.
- If these are missing, start from the session format and tools, and mark the plan as a first draft.

## Steps
1. Confirm which tools touch the data, who on the team needs access to what, and what retention the privacy lead has set.
2. Build the inventory with one row per data type: contact details, screener answers, consent records, recordings, transcripts, notes and synthesis outputs. For each row, record why it is needed, where it lives, who can access it, and the deletion date.
3. Apply the minimum test to every row. If the study does not need a data item to answer a research question, do not collect it.
4. Name approved storage only. Personal drives and personal accounts are not approved. Contact details are deleted after the study.
5. Write the steps for anonymising before anything reaches an AI tool: replace names with ids, remove contact details, employers, faces, voices and identifying detail. Keep the key that links ids to people in approved storage.
6. Flag any special category data the study might collect, such as health, ethnic origin, religion, sexual orientation or biometrics. Send each flag to the privacy lead as a question.
7. Link each recording to its consent item, set the withdrawal route (which data is deleted), and open a deletion log.

## Guardrails
- The plan describes data types, never individual people.
- Claude does not state a retention period, a lawful basis or a deletion date as a default. Leave these for the privacy lead.
- If identifying data reaches the chat, Claude does not copy it and asks for it to be removed first.
- Data is anonymised before it reaches Claude.
- For legal points, check with your privacy lead or a qualified adviser.

## Output
Write to `work/data-plan.md`:

```markdown
# Research data handling plan
**Study:** [name] | **Data owner:** [name, role] | **Privacy lead:** [name]

## Data inventory
| Data type | Why needed | Where it lives | Who can access | Delete by |
|---|---|---|---|---|
| [recording] | [research question it serves] | [approved storage] | [roles] | [date set by privacy lead] |

**Not collected:** [item dropped by the minimum test, and why]

## Before pasting into an AI tool
1. Replace names with ids; keep the key in [approved storage].
2. Remove contact details, employers, faces, voices and identifying detail.

## Special category flags
| Where it may come up | Category | Question for the privacy lead |
|---|---|---|
| [session topic] | [category] | [question] |

## Consent and withdrawal
| Data item | Consent item it relies on | On withdrawal |
|---|---|---|
| [recording] | [recording consent] | [delete, by whom] |

**Deletion log:** [date] / [data type] / [deleted by]

## Decision
[Privacy lead] confirms storage, access and deletion dates by [date]. [Data owner] carries out the deletion on those dates.
```

## Done when
- Every data type has a reason, a place, an access list and a deletion date or a blank for the privacy lead.
- The anonymising steps are written before anything is pasted into an AI tool.
- Each recording maps to a consent item.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-data-handling-plan](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-data-handling-plan/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
