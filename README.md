# maia-skills

Agent skills from [@maiacreate](https://x.com/maiacreate). Plain Markdown, no dependencies. They work in Codex, Claude Code, and any chat where you can paste text.

## task-interviewer

Makes the agent ask its questions **before** it starts, agree on a short written brief with you, and then work to the finish without interrupting.

Why: most rework comes from gaps the model filled in silently. Newer models ask more clarifying questions, but they ask them mid-task, one at a time. This skill moves all of it to the start.

What it does:

1. **Reads first.** The request, the repo, AGENTS.md / CLAUDE.md. It never asks what the context already answers.
2. **Picks a depth.** Skip, Quick (3 to 5 questions), Standard (6 to 12), or Deep (rounds until it can predict your answers). Clear tasks get no interview at all.
3. **Asks only what changes the result.** Every question comes with the agent's best guess, so you can reply "ok" or "2 no, use Postgres".
4. **Goes past the obvious.** Edge cases, failure modes, tradeoffs, first-run behavior. A question bank by task type (software, writing, design, data, automation) loads only when needed.
5. **Writes a brief.** Outcome, audience, done-when, in scope, out of scope, assumptions. Saved as `BRIEF.md` for bigger work.
6. **Finishes the job.** After your "yes" it works autonomously, verifies against the brief, and stops only for actions you marked as needing approval.

It also knows when to stay out of the way: no user available (CI, scheduled runs, subagents) means no interview, just a list of assumptions.

### Install

**Codex** (all projects):

```bash
git clone https://github.com/maiacreate/maia-skills && mkdir -p ~/.agents/skills && cp -r maia-skills/skills/task-interviewer ~/.agents/skills/
```

Use it with `$task-interviewer`, or let Codex pick it up when a request is underspecified. For one repo only, copy the folder into `.agents/skills/` in that repo.

**Claude Code** (all projects):

```bash
git clone https://github.com/maiacreate/maia-skills && mkdir -p ~/.claude/skills && cp -r maia-skills/skills/task-interviewer ~/.claude/skills/
```

Use it with `/task-interviewer`.

**ChatGPT, Claude, or any chat:** paste the contents of [`skills/task-interviewer/SKILL.md`](skills/task-interviewer/SKILL.md) at the start of the conversation, then describe your task.

### Example

> **You:** add a weekly digest to the telegram bot
>
> **Agent:** I think you want the bot to send one summary message a week of what the pipeline did. Missing: what goes in it and when it's sent. Depth: Quick.
>
> 1. What should the digest cover? [posts published that week with views and bookmarks, since those are already in the database]
> 2. When should it arrive? [Monday 10:00 your time, before the week's first run]
> 3. Should it send anything on a week with no posts? [yes, one line saying so, so silence always means "broken"]
>
> Assumptions: same chat as existing notifications; plain text, no images; no new dependencies.

### Files

```
skills/task-interviewer/
├── SKILL.md                      the skill (short on purpose)
├── references/question-bank.md   non-obvious questions by task type
├── references/brief-template.md  the brief format
└── agents/openai.yaml            display name for Codex / ChatGPT
```

### Design notes

Built against the official guidance for current models:

- Short description that says when to trigger and when not to, so it doesn't fire on every request.
- A small root file that routes to reference docs, instead of one long recipe.
- User instructions always beat the skill.
- "Done" is defined before work starts, and verification is part of the task.
- Approval only for destructive, irreversible, public or paid actions.

Sources: OpenAI's [Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model) prompting guide, [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra), and the Codex [skills docs](https://developers.openai.com/codex/skills). The interview-first idea was popularized for Claude Code by Thariq's "let it interview you" spec workflow.

## License

MIT
