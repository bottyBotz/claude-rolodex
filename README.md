# Claude Rolodex

A personal CRM that runs as a [Claude Code](https://claude.com/claude-code) skill. Capture notes about the people in your life via voice or text from mobile, retrieve them on demand. Markdown files + git. No runtime, no database, no UI to maintain.

```
> Alex said Sam started school last week
✓ Logged alex-acme: Sam started school last week
```

## Why this exists

Most CRMs are designed for sales pipelines. Your personal network isn't a pipeline — it's *people*. Birthdays, partners' names, the project they were grumbling about, the link you promised them six weeks ago. The data is small, the friction of capturing it is enormous, and any tool with more than two screens loses to "I'll just remember it."

You won't.

Claude Rolodex makes capture nearly free:

- **Voice from mobile.** Open the Claude Code app, dictate one sentence, watch for the ✓, close.
- **No structure to remember.** "Alex said Sam started school" is enough. The skill picks the slug, dates the entry, auto-promotes durable facts, and detects follow-ups.
- **Markdown + git.** Your data lives as plaintext files in a private git repo you own. Greppable, diffable, portable, future-proof.

## What this isn't

Not Notion, not Obsidian, not Monica HQ. Those work if you're willing to open an app and fill in fields. This is a folder of markdown files that an AI reads and writes for you — dictation in, ✓ out, your data sitting in plain git. If you actually use those tools, keep using them. If you've installed three of them and never logged anything past week one, this might fit.

## How it works

```
.claude/
├── skills/rolodex/
│   ├── SKILL.md         # always-loaded router
│   ├── add.md           # capture new info
│   ├── update.md        # mutate existing facts (with breadcrumb)
│   ├── prep.md          # synthesize a brief
│   ├── find.md          # query across people
│   └── disambiguate.md  # the "many Joes" playbook
└── commands/
    ├── prep.md          # /prep <name>
    ├── who.md           # /who <query>
    ├── stale.md         # /stale [days]
    └── upcoming.md      # /upcoming [days]
people/
├── lorem-ipsum.md       # example file — delete when you're ready
└── _archive/            # for people you've fallen out of touch with
```

The router (`SKILL.md`) auto-triggers on phrases like *"[name] said/mentioned/is"*, *"prep me for [name]"*, *"what do I know about [name]"*. It dispatches to a sub-skill, which writes one person file, commits, and pushes — all before you've put your phone down.

## Setup

> ⚠️ This repo is a **template**. Your contacts shouldn't be public — fork or clone into your own *private* repo before logging real people.

1. **Use as template** → click *Use this template* on GitHub and create a **private** copy. (Or fork and flip to private.)
2. Clone the private copy locally and open it in Claude Code.
3. Delete `people/lorem-ipsum.md` when you're ready.
4. Try a capture: type `Just met a designer at the AI meetup` — you should see `✓ New: <slug>` and a fresh commit on `main`.

The skill auto-commits and pushes every capture. That's the design — close the app the moment the ✓ lands, walk away, your data is on GitHub.

## Usage

**Auto-trigger (90% of mobile use):**

```
> Alex said Sam started school last week
✓ Logged alex-acme: Sam started school last week

> Just met a designer named Pat at the AI meetup
✓ New: pat-designer

> Alex moved to Springfield
✓ Updated alex-acme: based_in → Springfield
```

(All names above are placeholders — your real contacts go in your private fork.)

**Slash commands (when you want structure):**

| Command | Does |
|---|---|
| `/prep <name>` | Pre-meeting brief: summary, recent log, open threads, upcoming birthdays, conversation hooks |
| `/who <query>` | Query across people: "who works at Acme", "whose birthday is in May" |
| `/stale [days]` | Contacts not logged in N days (default 90), grouped by relationship |
| `/upcoming [days]` | Birthdays / anniversaries in the next N days (default 30) |

## Person file schema

```markdown
---
name: Lorem Ipsum
slug: lorem-ipsum
aliases: [Lorem]
role: Dolor Sit Amet
employer: Consectetur Adipiscing
based_in: Elit Sed Do
relationship: colleague
last_contact: 2026-05-07
summary_through: 2026-05-07
birthday: 1989-03-14
---

## Summary
2–4 sentences. Regenerated lazily when stale.

## Facts
- Partner: ...
- Kids: ...

## Open threads
- Things you owe them, things they owe you, topics to revisit.

## Log
- 2026-05-07 — newest entry first
- 2026-04-22 — older entries below
```

`last_contact` is the date of the newest log entry. `summary_through` is the date of the newest log as of the last `/prep` regen — old summaries stay until there's new material to fold in.

## Customizing

Every behavior is markdown under `.claude/skills/rolodex/`. Tweak the prompts to fit how you actually talk:

- Add auto-promote categories in `add.md` (dietary restrictions, hometown, instruments, sports teams).
- Tighten or loosen the "judgment clause" — how aggressive the skill is about promoting Log entries to Facts.
- Adjust the disambiguation order in `disambiguate.md` (recency vs. frequency vs. asking).
- Add new slash commands by dropping a markdown file in `.claude/commands/`.

## Design decisions

A few choices baked in, with the reasoning:

- **Auto-merge to `main`, no PRs.** Mobile capture has to feel free. PR review for "the kid started school" would kill the loop.
- **Filenames are permanent.** A slug like `alex-acme` doesn't change when Alex leaves Acme — `employer` updates in frontmatter instead. Stable identifiers across job changes.
- **Lazy summary regen.** `/prep` only regenerates the Summary if there are new logs since the last regen. Saves tokens, saves git noise.
- **Manual archive only.** Nothing moves to `people/_archive/` automatically. The skill suggests candidates via `/stale`; you decide.

## Data is yours

It's plaintext markdown in your private git repo. Move it, grep it, pipe it into another tool, delete it. The skill is the interface, not the data layer.

## License

[MIT](LICENSE).
