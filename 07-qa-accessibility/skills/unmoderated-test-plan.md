---
id: 07-qa-accessibility/unmoderated-test-plan
name: Plan an unmoderated usability test
stage: 07-qa-accessibility
fires-when: A round of usability tests must run without a moderator, such as ten sessions by Friday; "unmoderated usability test", "remote test without a moderator", "task wording for testers", "self-running usability test".
inputs: [the research questions, the design under test (link or screenshots with invented test data), the devices people will use, who should take part in behaviour terms]
output: work/07-qa-report.md#usability-plan
draws-on: [ux-research-pack/uxr-unmoderated-test-plan]
version: 1.0
updated: 2026-11-17
---

# Plan an unmoderated usability test

A plan for a usability test that runs without a moderator, where the task wording on screen has to carry the whole session.

## Use when
- Sessions must run without a moderator and the flow is finished enough to test.
- The question is one flow with clear, self-explaining tasks.
- A pilot is possible before launch.

## Not for
- Prototypes that need explaining, complex or sensitive tasks, or studies where follow-up questions matter: use `usability-test-plan` with a moderator.
- Comparing metrics across rounds with identical tasks: use `usability-benchmark`.
- Rating the problems found: use `usability-findings`.

## Inputs
- The research questions, the design under test (a link or screenshots with invented test data) and the devices testers will use.
- Who should take part, in behaviour terms, or the participant screener if one exists.
- If these are missing, start from the one flow to test and mark the plan as a first draft.

## Steps
1. Confirm what the team needs to learn, how finished the prototype is, and whether the tool records screen only or screen and audio.
2. Run the fit check. Early prototypes, complex or sensitive tasks, and studies that need follow-up questions go to a moderated test. Record which parts fail and stop there for those parts.
3. Write tasks that stand alone: one goal per task, the starting point stated, a clear end ("when you have done X, select Done"), and no interface words that give the answer away. Read each task as a stranger with no context would.
4. Define success for each task before launch, in terms the recording or tool data can show: reached a page, chose an option, entered a value.
5. Write a short in-tool screener built on behaviour questions, and a think-aloud instruction if audio is recorded.
6. Add attention and comprehension checks. After a task is read, the tester restates it in their own words. Sessions where the task was misunderstood, or where the tester critiqued the design instead of doing the task, are flagged as unusable for review.
7. Pilot on the real devices with a number of testers you set, fix the wording, then launch. Name the person who watches every recording and the date by which they will do it.

## Guardrails
- Test a design only after its tasks pass the stranger test. Claude does not assume a pass for any session that was not watched.
- Unusable sessions are flagged for review. Testers are never rated or scored.
- The screener checks fit to the study brief. A person decides who takes part.
- Test data is invented. No real customer data appears in the test.
- Claude writes the tasks; real testers do the sessions.

## Output
Write to `work/07-qa-report.md#usability-plan`:

```markdown
# Unmoderated test plan
**Design under test:** [name, version] | **Devices:** [list] | **Sessions:** [n, set by you] | **Tool records:** [screen / screen and audio]

## Fit check
| Part of the study | Runs unmoderated? | Why | If not |
|---|---|---|---|
| [flow] | [yes / no] | [prototype state / complexity / follow-up needed] | Moderated plan |

## Tasks as shown on screen
| # | Task text | Start point | End signal | Success definition |
|---|---|---|---|---|
| 1 | "[goal]. When you have [done X], select Done." | [screen] | [Done selected] | [observable outcome] |

## Screener and checks
| Item | Wording | Fits the brief if |
|---|---|---|
| Screener question 1 | [behaviour question] | [answer] |
| Comprehension check | "In your own words, what are you asked to do?" | [matches the task] |

## Pilot and review
| Step | Owner | Date | Notes |
|---|---|---|---|
| Pilot on [devices] | [name] | [date] | [wording changes] |
| Watch every recording | [name] | [date] | [unusable sessions flagged: n] |

## Decision
[Research lead] approves launch after the pilot fixes, by [date].
```

## Done when
- Every part of the study has passed or failed the fit check, with a reason.
- Every task has a stated start, an explicit end and a success definition set before launch.
- A pilot on real devices and a named reviewer for every recording are in the plan.

## Sources
Rewritten in this repository's format from:
- [ux-research-pack / uxr-unmoderated-test-plan](https://github.com/polar-bear-org/claude-skills/blob/main/packs/ux-research-pack/skills/uxr-unmoderated-test-plan/SKILL.md) by 90n (LicenseRef-PolarBear-Internal-Use)
