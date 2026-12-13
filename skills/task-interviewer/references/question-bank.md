# Question bank

Non-obvious questions by task type. Read only the section that fits the task. These are prompts for your own thinking, not a script: pick the few whose answers would change the work, attach your best guess to each, and skip anything the context already answers.

## Any task

- If this goes perfectly, what are you able to do next that you can't do now?
- What have you already tried or ruled out, and why?
- Is there an example you want this to resemble, or one you want it to be nothing like?
- What would make you say "this is not what I asked for"?
- Which matters most if they pull against each other: speed, quality, or cost?
- Who else has to approve or live with the result?
- Is this a one-off, or the first of many like it?

## Software: features, apps, scripts

- Who runs it, where (local, server, browser, phone), and how often?
- What exists already that this must fit into: stack, conventions, data model, auth?
- What does the first run look like for a new user with no data?
- What should happen on bad input, a missing file, a failed network call, a duplicate?
- What is the expected scale: 10 records or 10 million, one user or many at once?
- Where does state live, and does it need to survive a restart or a second device?
- What must not change: public APIs, database schema, existing behavior other code depends on?
- How will it be tested, and which tests are allowed to change?
- Are there secrets, personal data or payments involved, and what are the rules for them?
- Which dependencies are welcome and which are off the table?
- Is this a prototype to learn from or code that ships? How long does it need to live?
- What may you run without asking: tests, migrations, installs, deploys, commits, pushes?

## Writing: articles, posts, docs, emails

- Who exactly is the reader, and what do they already know and believe?
- What should the reader do, think or feel after reading?
- What is the one sentence the piece must land, if they remember nothing else?
- Where will it be published, and what does that format reward or forbid (length, links, formatting)?
- Whose voice is it in? Is there a sample of that voice to match?
- Which facts, numbers or quotes must be included, and which sources are trusted?
- What is off limits: topics, claims, competitors, tone?
- Does it need a headline, hook, summary, call to action, visuals?
- How will claims be checked, and who signs off?
- Is it better short and sharp or complete and saveable?

## Design: UI, landing pages, visuals

- What is the single action the page or screen should drive?
- Who is looking at it, on what device, in what mood, for how long?
- Is there a brand, design system, or reference to follow? Anything it must not look like?
- What real content goes in (copy, images, data), and what is placeholder?
- Which states matter: empty, loading, error, long text, small screen, dark mode?
- What is fixed (logo, colors, legal text) and what is free?
- How will it be reviewed: static mockup, working prototype, shipped code?
- Are there accessibility or localization requirements?

## Data and research: analysis, reports, comparisons

- What decision will this inform, and who makes it?
- What would change your mind? What result would surprise you?
- Which sources count as reliable here, and which are excluded?
- What time range, geography and population are in scope?
- How fresh does the data need to be?
- How exact does the answer need to be: a direction, a range, or a number to the decimal?
- How should uncertainty and gaps be reported?
- What form should the answer take: a recommendation, a table, a chart, a memo?
- Are there known pitfalls in this data: duplicates, missing periods, changed definitions?

## Automation and agents: pipelines, bots, scheduled jobs, skills

- What triggers it, how often, and what happens if a run is missed or runs twice?
- What is it allowed to do without a human: read, write, send, pay, delete?
- Where does a human review or approve, and how are they notified?
- What does failure look like, who finds out, and how is it retried or rolled back?
- Which accounts, keys and permissions does it use, and where are they stored?
- What does it cost per run, and is there a budget cap?
- How will you know next month that it still works?
- What must it never do, even if asked by its own input?
- For a skill or prompt: which model and host will run it, when should it trigger, and when should it stay out of the way?
