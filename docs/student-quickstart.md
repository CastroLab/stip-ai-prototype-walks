# Student Quickstart

## First setup

```bash
git clone https://github.com/CastroLab/stip-ai-prototype-walks.git
cd stip-ai-prototype-walks
claude
```

Or for a phone-based walking session:

```bash
cd stip-ai-prototype-walks
claude remote-control
```

Follow the connection instructions, then talk to Claude from Claude.ai or the Claude mobile app.

## The three commands

```text
/trailhead
/spaziergang @briefs/team1-trailhead.md
/stress-test @specs/team1-soft-spec.md
```

## The main rule

Use `@` before filenames when you want Claude to read them.

Good:

```text
/spaziergang @briefs/team1-trailhead.md
```

Weak sauce:

```text
/spaziergang briefs/team1-trailhead.md
```
