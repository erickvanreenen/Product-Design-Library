---
id: 01-research/participant-database
name: Plan a participant database
stage: 01-research
fires-when: The team keeps recruiting the same few people from a spreadsheet nobody owns, or a list of past participants is growing; "participant database", "participant panel", "who can we contact again", "recontact rules", "stop using the same five customers".
inputs: [how past participants are stored today (column names only, not the rows), who can open the list, any recontact wording in use, the privacy lead's rules]
output: work/participant-database.md
draws-on: [ux-research-pack/uxr-participant-database]
version: 1.0
updated: 2026-11-17
---

# Plan a participant database

A short plan for keeping people who agreed to be contacted again, with limits on how often each person is contacted and a clear way to opt out.

## Use when
- A list of past participants is growing with no owner.
- The same people are invited study after study.
- A panel is about to be built.

## Not for
- One study's recordings, transcripts and deletion dates: use `research-data-plan`.
- Recruiting for a single study: use `recruitment-brief`, which may draw on this panel.

## Inputs
- How past participants are stored today: column names only, not the rows, and who can open the file.
- Any recontact wording already in use, and the privacy lead's rules.
- Anonymise first: replace names with P1, P2, and remove contact details and anything that identifies a person.
- If these are missing, start from the purpose of the panel, and mark the plan as a first draft.

## Steps
1. Confirm what the panel is for, who owns it by name, and what the privacy lead has said about consent to be contacted again.
2. Write the purpose in one line: the panel exists to recruit real people for future studies, and for nothing else.
3. Set the minimum fields: participant id, contact route, consent to recontact (date and wording version), behaviours relevant to recruiting, last contacted, studies taken part in, and opt-out status. Every extra field needs a written reason. Refuse fields that judge a person, such as quality, articulateness, ratings, sentiment or reliability.
4. Record consent to be contacted again separately from consent to a study, with its date. Set the renewal period with the privacy lead.
5. Set contact limits: a maximum number of invitations per period, a rest period after taking part, and a share of new people in each round. These numbers are yours to set.
6. Write one opt-out route, honoured within a set period, and name the roles that may see or edit the list.
7. Define the contact log for each study: date, study, participant id, and whether the person was invited or took part. Do not record how a participant performed.

## Guardrails
- The panel holds contact rules, never judgements. No participant is scored, ranked or profiled.
- Contact limits are set by you. Claude does not offer a default number.
- The log records contact, never performance.
- Consent to recontact is separate, dated and versioned.
- For privacy points, check with your privacy lead or a qualified adviser.

## Output
Write to `work/participant-database.md`:

```markdown
# Participant database plan
**Owner:** [name, role] | **Privacy lead:** [name] | **Purpose:** recruiting real people for future studies only

## Fields kept
| Field | Why it is needed |
|---|---|
| [id / contact route / recontact consent date and version / relevant behaviours / last contacted / studies / opt-out] | [reason] |

**Fields refused:** quality, ratings, sentiment, reliability, or any judgement of a person.

**Recontact consent:** [wording version], [how it is recorded], renewed after [period set by privacy lead].

## Contact limits
- Invitations: [number per period, set by you]. Rest after taking part: [period you set]. Fresh people per round: [share you set].

**Opt-out and deletion:** [one-step route], honoured within [period], carried out by [role].

## Access
| Role | Can see | Can edit |
|---|---|---|
| [role] | [fields] | [yes / no] |

## Contact log
| Date | Study | Participant id | Invited or took part |
|---|---|---|---|
| [date] | [study] | P1 | [invited / took part] |

## Decision
[Owner] adopts these rules. [Privacy lead] approves the fields and renewal by [date]. Existing lists are cleaned or deleted by [date].
```

## Done when
- Every field has a reason, and no field judges a person.
- Consent to recontact is separate, dated and versioned.
- The opt-out route is one step and has a named owner.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-participant-database](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-participant-database/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
