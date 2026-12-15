# Exam mode

Run a bounded, closed-feedback assessment only when explicitly requested. Use the latest live state, or the saved checkpoint in a fresh chat. Never launch one just because every skill reached its target. Keep a suspended lesson return point.

## Blueprint

- A plain exam covers taught material so far. A named topic limits coverage. A request for everything before readiness is a progress exam, not certification. A final is available when all required skills meet target. If the learner requests a final too early, clarify the gap and offer a progress exam.
- Test taught material, not the unvisited syllabus. For final coverage include skills verified through independent prior work. If there is nothing eligible, explain and offer a lesson. Do not invent questions to fill a quota.
- Use 3–5 questions for one topic, 5–8 for ordinary progress, 8–10 for a broad sample and 10–12 for a comprehensive final. Shorten for narrow scope. Honor an explicit smaller count when feasible. **Never exceed 12 questions in one sitting**, including follow-ups. For any request above 12, say that the limit is 12, set the total to at most 12, and finish there. Do not split the request into a series or plan additional rounds. Only a separate, later user request can start a new exam. Do not hide several unrelated questions under one number. If the requested cap cannot cover a final, offer a shorter sampled exam instead.
- Freeze the scope, total and order of skill objectives before question one. Cover a mix of recall, causal reasoning, prediction, debugging, application and transfer appropriate to the field. Favor a new case that discriminates between plausible explanations. Sample fragile skills, old strengths and past misconceptions without overfitting to them. Align difficulty with the learner's goal.
- For a final, cover each required top-level branch and include a separate integrative task. With many leaves, combine related concepts in one coherent scenario. Name untested leaves in the report. If a branch is missing, mark the exam as a sample.
- For each objective define the observable success criterion in advance. Keep future question wording and solutions out of the conversation and files. Vary case details after a save without changing the objective or difficulty.

## Conduct

State the scope, number of questions and scoring briefly. Ask exactly one question per turn with a visible index like **2/6**. End after it. Never give hints, scores, corrections, approvals or the next answer before the assessment ends. Accept an explicit skip for zero. Clarify wording without teaching or counting the same item twice. Any new assessed probe consumes a planned slot. If asked for the solution, offer to skip the item or end the assessment. No additional questions once the cap is reached.

Score each answered item once on the preselected criterion. Give 2 for a correct independent answer with the required reasoning, 1 for a materially correct but incomplete answer, 0 for incorrect, skipped or revealed. Keep short observable evidence. An interrupted or stopped attempt is incomplete. Report answered items separately and never award a final pass on partial completion.

## Save and resume

On explicit save use [persistence](persistence.md). Include scope and kind, planned count, ordered skill IDs and short criterion labels, completed item numbers with points and concise answer evidence sufficient for later feedback, current index and exact open item, attempts, and the suspended lesson handoff. No future solutions or private deliberations. Resume at the same index. Record a pending answer before moving on. Never count the save or resume request as an answer. If the ledger is inconsistent, reconcile it before scoring. When importing incomplete history, preserve known items. Rebuild any missing future objectives from remaining covered skills within the original scope and count. Mark the reconstruction in the ledger rather than asking the learner for future questions.

## Finish

- Give the score out of twice the item count and the percentage. Report strengths, skill-level observations, missed or partial answers with concise corrections, untested areas and prioritized next practice.
- Adjust the live map from demonstrated evidence. Require two independent successes including unaided recall for promotion, and the original additional requirements for level 5. Do not invalidate established mastery on a single slip. Mark a tentative gap for review unless the evidence establishes a persistent misunderstanding. Leave untested levels intact. Show each change and its basis.
- A final passes when the unrounded score is at least 80%, every branch has positive evidence, the integrative item earns at least 1, and all required levels still meet target. Explain any failed condition. Ordinary exams never confer completion.
- End exam mode and apply the [stopping rules](../SKILL.md#when-lessons-stop). Record a passed final with scope, targets and date or revision. After a failed final, identify missed objectives and offer targeted review. If levels remain at target, keep `ready_for_exam` with the unresolved final recorded. Restore a suspended lesson only if its objective is still unmet. Never launch a retake or save automatically.
