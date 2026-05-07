---
name: rolodex
description: |
  Use whenever the user is logging, querying, or preparing for an
  interaction with a known person in their personal or professional
  network. Triggers on phrases like "[name] mentioned/said/is",
  "prep me for [name]", "what do I know about [name]", "who haven't I
  talked to lately". Do NOT use for strangers, public figures, or
  generic scheduling without a person attached.
---

# Rolodex

Personal CRM. People live in `people/<slug>.md`. Each capture flows: confirm → write → commit → push.

## Data model

**Filename:** `people/<firstname>-<distinguisher>.md`. Lowercase, hyphenated, permanent. Distinguisher = employer, relationship, or whatever's most memorable. Never rename on job change — update frontmatter instead.

**Frontmatter:**

```yaml
---
name: Alex Rivera
slug: alex-acme
aliases: [Alex, Al]
role: Lead AI Engineer
employer: Acme
based_in: Springfield
relationship: colleague
last_contact: 2026-05-07
summary_through: 2026-05-07
birthday: 1989-03-14
---
```

`last_contact` = date of newest Log entry. `summary_through` = date of newest Log entry as of the last Summary regen. Optional fields: `anniversary`, `pronouns`, anything else useful — frontmatter is open.

**Body sections, in this order:**

1. `## Summary` — 2–4 sentences. Regenerated lazily by `/prep`.
2. `## Facts` — bullet list of stable traits.
3. `## Open threads` — pending follow-ups (things you owe them, things they owe you, topics to revisit).
4. `## Log` — dated bullets, **newest at top**: `- YYYY-MM-DD — <gist>`.

## Router

Decide which sub-skill file to read before acting:

1. **Bare name matches >1 file** → read `.claude/skills/rolodex/disambiguate.md` first.
2. **User is logging new info about a person:**
   - New info contradicts an existing Fact or structured frontmatter field → read `.claude/skills/rolodex/update.md`.
   - Otherwise → read `.claude/skills/rolodex/add.md`.
3. **User wants a brief on someone** ("prep me for X", "what do I know about X") → read `.claude/skills/rolodex/prep.md`.
4. **User wants a query across people** ("who works at X", "whose birthday is in May") → read `.claude/skills/rolodex/find.md`.

**New-person signal** ("just met", "new contact", "introduce X") → skip disambiguation, go straight to `add.md` step 3.

## Confirmation contract

**Always reply with the confirmation line BEFORE writing, committing, or pushing.** The user is on mobile and wants to close the app immediately.

- New log → `✓ Logged <slug>: <gist>`
- Fact update → `✓ Updated <slug>: <field> → <new-value>`
- New person → `✓ New: <slug>`
- Synthesis (`/prep`, `/who`, `/stale`, `/upcoming`) → no `✓` prefix; just return the answer.

After the confirmation, do the file work + `git add` + `git commit` + `git push` silently. Only surface output if there's an error.

## Commit conventions

Single-line, lowercase, slug-based. Push to `origin/main` non-interactively.

- `log: <slug> <gist>`
- `update: <slug> <field> <new-value>`
- `new: <slug>`
- `prep: <slug> summary regen` (only when `/prep` actually regenerates)

Truncate the gist to ~60 chars in the commit subject if it runs long.

## Date handling

Resolve every relative date ("today", "yesterday", "last Thursday", "two weeks ago") to absolute `YYYY-MM-DD` before writing. Use the session date as "today". Never write a relative date into a file.

## Read-only ops

`/prep`, `/who`, `/stale`, `/upcoming` are read-only by default. The single exception: `/prep` may regenerate and commit a stale Summary (see `prep.md`).
