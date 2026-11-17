---
id: 00-governance/consent-form
name: Write an information sheet and consent form
stage: 00-governance
fires-when: Participants are about to be invited and the consent form predates an AI notetaker, a new recording tool or new observers; "consent form for user research", "participant information sheet", "AI notetaker consent", "verbal consent script", "easy read consent".
inputs: [the study's purpose, who runs it, format, length, observers, recording and transcription tools, storage and retention set by the privacy lead]
output: work/consent.md
draws-on: [ux-research-pack/uxr-consent-form]
version: 1.0
updated: 2026-11-17
---

# Write an information sheet and consent form

A plain-language information sheet and a set of separate consent items, so that participants know exactly what they agree to.

## Use when
- An AI transcription or notetaking tool will join the session.
- The recording, the observers or the use of quotes changes.
- A verbal or remote consent script is needed.

## Not for
- Where recordings are stored and when they are deleted: use `research-data-plan`. The form only tells people what that plan says.
- Session adjustments for access needs: use `accessible-research-sessions`.

## Inputs
- The study: who runs it, why, the format, length, observers, and the recording and transcription tools.
- Storage and retention, as the privacy lead has set them, and any current form.
- Anonymise real data first. The draft contains no real participant names or details.
- If these are missing, start from the purpose and format, and mark the draft as a first version.

## Steps
1. Confirm the recording and AI transcription tools, who will observe, and the storage and retention the privacy lead has set.
2. Write the information sheet in plain words: who is doing the research and why, what happens, how long it takes, what data is collected, who observes, how recordings are used, where data is stored and for how long, how to withdraw and what happens to the data then, and who to contact.
3. Name AI transcription in its own paragraph: the tool, what it records, where transcripts go, and that the person can decline it and still take part.
4. Write consent items as separate ticks: take part; audio or video recording; AI transcription; observers; anonymous quotes in reports.
5. Write a remote and verbal script. The moderator reads each item aloud, the participant answers each one, the moderator logs the answer and the time, and consent is confirmed again when recording starts.
6. Add accessible versions: easy read, large print and a screen reader friendly text. Describe who may consent for a child or for someone who needs support.
7. Flag any special category data the study might collect, and list the questions for the privacy lead.

## Guardrails
- Each consent item is its own tick. Recording never comes bundled with taking part.
- Withdrawal is one clear route, as easy as saying yes.
- Claude never states which lawful basis applies, and never sets retention periods. Leave them as blanks for the privacy lead.
- Use plain words a participant can read in about two minutes.
- For legal points, check with your privacy lead or a qualified adviser.

## Output
Write to `work/consent.md`:

```markdown
# Information sheet and consent form
**Study:** [name] | **Version:** [n, date] | **Contact:** [role, route]

**About this research:** [who, why, what happens, how long]

## Your data
| What we collect | Why | Where it is kept | Kept until |
|---|---|---|---|
| [recording / transcript / notes] | [reason] | [approved storage] | [set by privacy lead] |

**AI transcription:** [tool], [what it records], [where transcripts go]. You can say no and still take part.

## Consent items
- [ ] I agree to take part
- [ ] I agree to audio or video recording
- [ ] I agree to AI transcription
- [ ] I agree to observers
- [ ] I agree to anonymous quotes in reports

**Withdrawing:** [how, to whom, and what happens to your data]

## Verbal script and accessible versions
- Script: [item read aloud] / [answer] / [time logged by moderator]
- Formats: [easy read / large print / screen reader friendly / supporter consent]
- For the privacy lead: [lawful basis, retention, special category data]

## Decision
[Privacy lead] approves this version by [date].
```

## Done when
- Every consent item is a separate tick, and recording is separate from taking part.
- AI transcription is named, with its tool and a way to decline.
- Withdrawal is described as one clear route.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-consent-form](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-consent-form/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
