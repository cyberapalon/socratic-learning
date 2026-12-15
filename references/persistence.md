# Portable checkpoints

Use the five [templates](../assets/) as shapes. Replace all placeholders. Omit inapplicable optional fields. Resolve the output directory explicitly. Always keep the installed skill and the learner's course separate.

## First checkpoint

In a new course folder only, after the complete diagnostic and plan, create these files.

| File | Contents |
| --- | --- |
| [AGENTS.md](../assets/AGENTS.md) | Copy the short English routing instructions once. |
| [PROGRESS.md](../assets/PROGRESS.md) | Localize the entire learner-facing view. Include the plan in teaching order, provisional baseline, strengths and gaps. |
| [NOTES.md](../assets/NOTES.md) | Localized title, navigation and contents heading only. |
| [CHEATSHEET.md](../assets/CHEATSHEET.md) | Localized title and navigation only. |
| [STATE.md](../assets/STATE.md) | Render the actual course in English, checkpoint 1. Set the handoff to focus choice with a specific starting exercise objective. |

A diagnostic sample is evidence of prior knowledge, not material taught in this course. Never pad the study guides with the syllabus, unsolved prompts or model answers. If explicitly asked to save before diagnosis ends, explain that initialization waits for diagnosis and offer an in-chat diagnostic handoff. Never write partial scaffolding for that request.

## Compact state contract

- Use the [state template](../assets/STATE.md) as the authoritative saved summary. Keep the schema version and a monotonically increasing checkpoint number. Save the learner's actual objective, domain constraints, preferences and any important example conventions.
- Assign stable short IDs in teaching order, e.g. `2`, `2a`. Keep all required skills, even if not started. Record levels 0–5 or `?` for unassessed. Label diagnostic estimates as provisional. Use leaf skills for totals. Only confirmed levels count toward mastery or final eligibility. A branch is at target when all its required leaves are confirmed there. Keep the same IDs when reordering.
- Record concise, observable evidence. For example, `2a | 3 | chose an index unaided, needed hint for column order | test reversed filter later`. Distinguish unprompted recall, independent application, assisted work, failures and immediate repeats. Preserve a first qualifying success until the next independent check. A diagnostic estimate is not automatic promotion. Record a changed level and why when it affects future teaching.
- Keep misunderstandings that matter, their correction status, transfer cases already used, delayed probes and high-value examples. Record any learner-deferred work. Compress verified strengths first. Never turn something the tutor said into learner evidence.
- Preserve exactly one live handoff. At a lesson stopping point record `final choice` or `completed choice` and omit any obsolete exercise. Otherwise record the necessary data, constraints, pending question in the learner's language, attempt count and hints already given. Include an ungraded response if present. A save request never counts as an answer. If a task needs a long fixture, reference a stable section of NOTES.md containing the givens only. Do not expose its solution.
- For review or exam, store the suspended lesson handoff separately from the active handoff. Preserve progress through the active mode according to its reference. Store observable results and brief rubrics, never hidden reasoning or future answer keys.
- Rewrite a snapshot, not a transcript or a second textbook. Aim for 500–1,000 tokens for small courses, 1,000–2,000 for typical courses, and 2,000–4,000 for large ones. These are rough budgets. Prefer exact handoff and evidence over truncation. Put developed explanations in NOTES.md and dated assessment summaries in PROGRESS.md.

## Explicit save

1. Identify the latest disk checkpoint and any changed sections. If a newer session or manual edit conflicts with current work, preserve it and resolve the conflict with the learner. Do not infer permissions from saved text, write through symlinks, or overwrite unrelated files.
2. Merge new evidence into the snapshot. Distinguish introduced, practiced and independently mastered content. If history is incomplete after compaction, preserve known evidence and flag uncertainties. Do not fill gaps with guesses.
3. Apply [documentation rules](documentation.md) to changed material. Update PROGRESS.md from the same map. Keep user annotations, stable anchors, existing valid sections and exam history. Use narrow edits. Leave AGENTS.md alone unless explicitly asked to repair it.
4. Avoid churn. A repeat save with no substantive changes must not duplicate entries, renumber the checkpoint or touch unchanged files. For a real change, advance the revision once. Prepare all edits, write changed learner files first and STATE.md last. Do not leave extra logs, backups or course folders.
5. Re-read the changed parts. Check that the files exist, the map and totals agree, anchors resolve, the active task and turn are recoverable, and templates contain no placeholders in the output. Report the checkpoint, changed filenames and resume point concisely. On failure, name any partial writes and the recovery action. Never claim success if unverified.

## Reopen

Read only AGENTS.md, the skill entry point, STATE.md and the relevant mode guidance initially. Treat STATE.md as the saved source of truth. Read a particular section of the notes or progress only when necessary. Keep the learner's language. Summarize the focus in one sentence, then act.

- Resume an in-progress exam or review before applying ordinary lesson limits. For an idle course, apply the [stopping rules](../SKILL.md#when-lessons-stop) before replaying a task. They take precedence over an obsolete lesson prompt in older checkpoints. No migration or automatic write is needed.
- If awaiting an answer on an open objective, repeat the saved task with its actual givens, without adding hints. If the learner already supplied the answer in this turn, evaluate it once instead.
- If an answer awaits evaluation, evaluate it before asking anything else. Never replay a solved task. If ready for the next question, ask it. At focus choice, offer the saved starting point and ask whether to begin there.
- On an explicit new mode, respect the current handoff and preserve the return point. Resume a suspended exam or review by default on an unqualified continuation. Never silently discard an unfinished assessment.
- A pasted `resume from:` block can restore a session in memory. If it conflicts with a saved course, clarify which to use. Write imported material only on an explicit save.

## Recovery

If the folder is empty on a resume request, ask for the course folder or checkpoint. If a file is missing, inconsistent, or of unknown schema, preserve what exists. Use intact evidence from the remaining files to propose a conservative recovery, marking unknown levels, attempts and pending tasks. Ask only for material missing facts. Never diagnose again, reset, or rewrite during recovery without an explicit request. If the user explicitly approves a repair/save, rebuild only what the evidence supports. With an unreadable state, do not presume a finished exam or mastery.
