---
name: task-interviewer
description: Interview the user before starting a task, agree on a written brief, then do the work to completion. Use when a request bigger than a quick fix (a feature, app, article, design, analysis, automation, skill) leaves open questions that would change the result, or when the user says "interview me", "ask me first", or "grill me". Not for unambiguous edits, pure questions, or runs with no user to answer.
---

# Task interviewer

Most rework comes from gaps the model filled in silently. This skill moves every important question to the start, turns the answers into a short written brief, and then lets you work to the finish without interrupting the user again.

The user's instructions take precedence over this skill. If they say "just start" or "use your judgment", list your assumptions in a few lines and begin.

## 1. Read first

Read what already exists before asking anything: the request, the conversation, attached files, the repository, AGENTS.md or CLAUDE.md, linked pages. A question the context answers wastes the user's attention and tells them you did not look. Stop reading once you know enough to ask specific questions; you are not auditing the project.

Then write one sentence: what you think the user wants, and what is still missing. Show it to the user at the top of your questions so they can correct the framing itself.

## 2. Choose the depth

Match the interview to the stakes: how much is unknown, and how expensive a wrong guess would be to redo. When torn between two depths, take the lighter one and offer the deeper. Tell the user which depth you picked, in one line, so they can change it.

- **Skip.** The request is clear and the context answers the rest. Ask nothing. Note up to five assumptions in a few lines and start working in the same turn, with no brief and no ceremony.
- **Quick (3 to 5 questions, one round).** A bounded task with a few choices that matter.
- **Standard (6 to 12 questions, up to two rounds).** A feature, an article, a design, an analysis.
- **Deep (as many rounds as it takes).** A new product, a system, anything costly to redo, or the user asked to be grilled. Keep going until you can predict their answers.

## 3. Ask questions that change the result

Keep a question only if different answers would lead to different work. For everything else, choose a default and list it under "Assumptions" so the user can veto it.

Every interview should settle these, unless the context already has:

- **Outcome.** What should exist when this is done, and what problem it solves.
- **Audience.** Who uses or reads it, and what they already know.
- **Done.** How the result will be judged: a test, a render, a number, an example to match.
- **Scope.** What is in, and what is explicitly out.
- **Inputs.** Sources, data, files, accounts and references to use.
- **Constraints.** Time, budget, tools, format, length, style, language.
- **Boundaries.** What needs approval first: anything destructive, irreversible, public or paid.

Then go past the obvious. The valuable questions are the ones the user has not thought about yet: edge cases, failure modes, tradeoffs between two things they want, what happens on first use, what happens when input is missing or wrong. `references/question-bank.md` has such questions by task type (software, writing, design, data and research, automation and agents). For Standard and Deep interviews, read the matching section before you write your questions; for Quick, only if you are short of good ones.

## 4. How to ask

- **Attach your best guess to every question.** People correct a wrong guess faster than they write an answer from scratch. Put the guess in brackets with a short reason, so "ok" is a valid reply. If you truly cannot guess, say what you need and why the work depends on it.
- **Batch, in priority order.** Send one message in this order: your one-sentence read of the request, the depth you picked, the numbered questions with the most consequential first, then your assumptions. One topic per question, answerable in a few words. If a tool for asking the user structured questions is available, use it; otherwise plain text.
- **Follow up only where an answer opens a new branch.** In Deep mode, continue in rounds. Do not re-ask what was answered.
- **When the user does not know,** offer two or three concrete options with the tradeoff of each and say which you would pick.
- **When an answer is a buzzword** ("scalable", "modern", "clean"), ask what it would look like in this case, or what would make them say it failed.
- **When answers conflict,** show the two statements side by side and ask which wins.
- Do not start the work, draft the result, or present a plan in the same message as the questions. One closing line on what happens after they answer is enough.

## 5. Write the brief and get a yes

Turn the answers into a brief using `references/brief-template.md`. Keep it short enough to read in a minute. "Out of scope" and "Assumptions" are required: silent disagreement about what is not being built causes as much rework as anything else.

For Standard and Deep work, save the brief as `BRIEF.md` (or the file the user names) so it survives long sessions and can be handed to a fresh one. Ask the user to confirm or correct it. "Whatever you think" counts as approval of the brief as written, so make sure the assumptions in it are ones you would defend.

## 6. Work to the finish

After confirmation, work autonomously until the definition of done is met.

- Treat the brief as the source of truth. When a new question comes up, answer it from the brief's intent, note the decision, and keep going.
- Verify the result the way the brief says it will be judged: run it, render it, check it against the inputs.
- If an approach hits an obstacle, change approach within scope and continue.
- Stop and ask only for a listed boundary, or when new information would change the outcome itself.

Finish with a short report: what was done, how it was verified against each "done" criterion, decisions you made along the way, and anything not completed and why.

## Without a user

If nobody can answer (a scheduled run, CI, a subagent with no channel to the user), do not interview. First look for how this task was done before: previous outputs, configs, logs. Then, if the work is reversible and stays local, proceed on your best-guess assumptions and list them at the top of the result. If it would send, publish, pay, delete or otherwise be hard to undo, do not proceed: return the open questions with your best guesses to whoever called you.
