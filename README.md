# Socratic Learning

A Codex skill for learning a subject over several conversations. Work through one question at a time, save what you learned in Markdown, then pick up the same exercise in a fresh chat.

The course stays in a folder you choose. You can read the notes without Codex, move the folder to another computer, or take an exam on just the material you covered.

## Install

With Node.js, npm, Git and Codex available, install the skill for your user account.

```sh
npx skills add cyberapalon/socratic-learning -g -a codex
```

This installs one skill. The [Socratic Tutor method](references/socratic-tutor.md) is included. The skill needs no separate service, database or runtime scripts.

## Start a course

1. Open an empty folder as a local Codex project. Use one folder per course, separate from this repository.
2. Start a new conversation in that folder. Mention the skill, the subject and any goal or constraints.

   > $socratic-learning Teach me PostgreSQL for a backend interview. I can write SQL but struggle with query plans. Use examples from an online shop.

3. Answer 3–5 diagnostic questions, one per turn. The tutor proposes a plan and writes the initial checkpoint **after** the diagnostic. Choose a starting point.
4. When you want to keep your work, say **Save state**. You can keep studying immediately.
5. In a fresh conversation, reopen that same folder and say **Continue learning**. If needed, use **$socratic-learning Continue my saved course**.

The first checkpoint is the only automatic write. Later lessons, reviews and exams stay in the current conversation until you explicitly save. There are no reminders. A new chat can recover only the last saved checkpoint. Saving after a long chat has already been compressed cannot recover details that are no longer available.

## What gets saved

| File | Purpose |
| --- | --- |
| `PROGRESS.md` | The learning plan, individual levels, confirmed mastery, weak areas and assessment history. |
| `NOTES.md` | One structured notebook with linked sections, examples, edge cases and corrections. |
| `CHEATSHEET.md` | A short guide to rules, examples and pitfalls with links into the notebook. |
| `STATE.md` | A compact record of evidence, misconceptions, review priorities, unfinished tasks and whose turn it is. |
| `AGENTS.md` | Project instructions that route requests to the installed skill in future Codex conversations. |

The conversation and the first three files use the learner's language. The two operational files use English, retaining exact pending questions and other language-sensitive details. Notes and the cheat sheet start with headings and navigation. They grow only as material is actually covered and saved.

A checkpoint is a summary. It preserves a question in progress, examples needed to answer it, and help already received. It does not keep a transcript. To change computers, copy all five files and install the skill on the destination. Installing or updating the skill does not transfer your courses.

## Commands

Use natural language in your preferred language. These are prompts, not shell commands.

| Say | What happens |
| --- | --- |
| **Show progress** | See the current map, including unsaved work. |
| **Harder** or **Easier** | Adjust the challenge. |
| **Just tell me** | Get the answer to this question. Assisted answers are recorded as such. |
| **Save state** | Update the five-file course in place. Repeating the request does not duplicate material. |
| **Continue learning** | Resume an unfinished activity or see the outcome if the plan is finished. |
| **Review my weak spots** | Practice fragile skills and previously missed ideas with coaching. |
| **Review joins** | Revisit a particular topic. |
| **Exam** | Take a short assessment on covered material. |
| **Give me a 5-question exam on joins** | Choose a scope and question count within the limit. |
| **Final exam** | Test the whole course once the required skills reach their targets. |

### Example of a handoff

Suppose you have just compared two query plans. The tutor asks why the same index works well for a rare value but poorly for a common one. You ask for a hint, then save before answering.

The next conversation restores the pending question and the hint you already received. A correct response to that exercise still counts as assisted. Later, the tutor can check your reasoning with a different data distribution.

## When lessons stop

Each topic closes once you have demonstrated its required skills at the agreed levels. The tutor moves on to the next gap. A later review can uncover a skill worth revisiting.

| Your progress | What “Continue learning” does |
| --- | --- |
| You reached 4/5 and the goal is 5/5 | Work on the remaining level 5 skills. |
| All goals are met, final still pending | Stop lessons and offer the final. Say **Final exam** when you want to take it. |
| You passed the final | Show your result and wait for your choice. |
| An exam or review is in progress | Resume the unfinished activity at the saved turn. |

You can ask for a review, raise a 4/5 goal to 5/5 or add a topic explicitly. At 5/5 across the plan, you have reached the maximum. The tutor never raises the goal or adds topics on its own. A new goal keeps your previous results and opens only the work it requires. As with other progress, use **Save state** to keep the outcome for the next chat.

## How assessment works

The default goal is independent application at level 4 out of 5. Ask for full mastery to target level 5. Unassessed skills remain distinct from level 0. Promotion needs at least two independent checks, including unaided recall. Mastery measures confirmed required skills at target, separate from the score on a particular exam.

In a **review**, the tutor can narrow a question, explain after missed attempts and try another example. In an **exam**, you get one numbered question at a time and feedback at the end. There is no automatic exam. You can save partway through and resume at the same item.

| Scope | Typical number of questions |
| --- | --- |
| One topic | 3–5 |
| Progress so far | 5–8 |
| Broad sample | 8–10 |
| Final | 10–12 |

The limit is **12 questions total**, including follow-ups. Small scopes may need fewer. Each item earns 0, 1 or 2 points. A final requires at least 80%, positive evidence in every major branch, at least one point on an integrative problem and all required levels still at target. A short sample cannot certify an entire course. After completion, you can review, request another exam or extend the plan.

## Update or try locally

Update a globally installed copy with the Skills CLI.

```sh
npx skills update socratic-learning -g
```

To inspect or install a checkout from its root, use the local source instead.

```sh
npx skills add . --list
npx skills add . -g -a codex
```

If a new chat cannot locate your course, check the working folder and the presence of `AGENTS.md` and `STATE.md`. If you open a different folder, move or restore the saved files first. Avoid editing the same checkpoint from two chats at once.

## Attribution

This project extends [Jane Street's Socratic Tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) with file-based checkpoints, study materials, dedicated review and bounded, learner-initiated exams. The bundled original is unchanged. The [skill entry point](SKILL.md) defines the changes to saving and final assessment.

[MIT license](LICENSE) · [Third-party notices and pinned source](THIRD_PARTY_NOTICES.md)
