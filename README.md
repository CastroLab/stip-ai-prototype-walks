# STIP AI Prototype Walks

Project-local Claude Code commands for the STIP AI-in-education prototype workflow.

This repo gives each student team the same three conversational rituals:

1. `/trailhead` — create a rough markdown starting brief from messy spoken thinking or faculty-client notes.
2. `/spaziergang @briefs/team-trailhead.md` — take a literal walk with an LLM and expand the idea into a more imaginative, concrete prototype concept.
3. `/stress-test @specs/team-soft-spec.md` — pressure-test the first build-shaped commitment before implementation.

The point is not to make students write polished specs early. The point is to use conversation, walking, and markdown artifacts to move from vague faculty-client needs toward a demoable prototype slice.

## What students clone

Clone this repository once per team or once per student:

```bash
git clone https://github.com/CastroLab/stip-ai-prototype-walks.git
cd stip-ai-prototype-walks
```

If SSH is already configured for GitHub, this also works:

```bash
git clone git@github.com:CastroLab/stip-ai-prototype-walks.git
cd stip-ai-prototype-walks
```

## Prerequisites

You need Claude Code installed and logged in.

Check:

```bash
claude --version
claude auth status
```

If Claude Code is not installed yet, install it with:

```bash
npm install -g @anthropic-ai/claude-code
```

Then run:

```bash
claude
```

and follow the login prompts.

## Why you must `cd` into this repo

The three rituals live in:

```text
.claude/commands/
```

Claude Code only sees project-local slash commands when it is launched from inside this repository. If `/trailhead`, `/spaziergang`, or `/stress-test` do not appear, you are probably in the wrong folder.

Run:

```bash
pwd
```

You should see something ending in:

```text
stip-ai-prototype-walks
```

## Option A: Use Claude Code directly in the terminal

From inside the repo:

```bash
claude
```

Then use the commands:

```text
/trailhead
/spaziergang @briefs/team1-trailhead.md
/stress-test @specs/team1-soft-spec.md
```

Use `@filename.md` when passing files. The `@` matters: it tells Claude Code to load that file as context.

## Option B: Use Claude Remote Control

Claude Remote Control lets you talk to the Claude Code session from claude.ai or the Claude mobile app while Claude Code runs in the project folder on your computer.

From inside this repo, start Remote Control:

```bash
cd stip-ai-prototype-walks
claude remote-control
```

Keep that terminal window open. Claude Code will print connection instructions. Follow those instructions in Claude.ai or the Claude mobile app.

Once connected, you can walk around campus with your phone and invoke the same project-local commands:

```text
/trailhead
/spaziergang @briefs/team1-trailhead.md
/stress-test @specs/team1-soft-spec.md
```

Important practical notes:

- Start `claude remote-control` while your terminal is already inside this repo.
- Keep your laptop awake and connected to the internet.
- Use headphones if you are doing the walking conversation by voice.
- If the slash commands do not show up, stop Remote Control, `cd` back into this repo, and restart it.

## Recommended STIP workflow

### 1. Trailhead: rough starting brief

Start Claude Code or Remote Control and run:

```text
/trailhead
```

If you have faculty notes, include them:

```text
/trailhead @notes/faculty-interview.md
```

At the end, ask Claude to save the result as something like:

```text
briefs/team1-trailhead.md
```

This file should be rough. It is a trailhead, not a polished spec.

### 2. Spaziergang: walking ideation

Take a 20–30 minute walk around campus. Start with:

```text
/spaziergang @briefs/team1-trailhead.md
```

Talk out loud. Let the idea change. The goal is to find a more situated, concrete, and demoable prototype concept.

When you return, say:

```text
wrap the walk
```

Save the wrap in:

```text
wraps/team1-spaziergang-wrap.md
```

### 3. Partner walk: explain it to a human

Explain the idea to a partner without reading from the wrap. Notice where the idea gets clearer and where it gets mushy.

Then write a soft spec in:

```text
specs/team1-soft-spec.md
```

Use `templates/soft-spec-template.md` if helpful.

### 4. Stress Test: principled critique

Run:

```text
/stress-test @specs/team1-soft-spec.md @wraps/team1-spaziergang-wrap.md @briefs/team1-trailhead.md
```

The soft spec is the main object of critique. The earlier files are context.

After the stress test, revise your spec and build the smallest credible prototype slice.

## Repository layout

```text
.claude/commands/       Project-local slash commands
briefs/                 Trailhead outputs
wraps/                  Spaziergang wrap outputs
specs/                  Soft specs and revised specs
templates/              Optional markdown templates
docs/                   Student and instructor guides
```

## Troubleshooting

### “Claude says command not found”

You probably launched Claude from the wrong directory.

```bash
cd path/to/stip-ai-prototype-walks
claude
```

### “Claude cannot see my file”

Use `@` file references:

```text
/spaziergang @briefs/team1-trailhead.md
```

Not just:

```text
/spaziergang briefs/team1-trailhead.md
```

### “Remote Control connected, but commands are missing”

Restart Remote Control from inside the repo:

```bash
cd path/to/stip-ai-prototype-walks
claude remote-control
```

### “I’m not sure what to save”

Use these filenames:

```text
briefs/team-name-trailhead.md
wraps/team-name-spaziergang-wrap.md
specs/team-name-soft-spec.md
```

Boring filenames are good. The magic should be in the thinking, not in the folder archaeology.
