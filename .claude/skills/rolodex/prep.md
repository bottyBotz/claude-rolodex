# prep — synthesize a brief

Loaded when: user wants a brief on a known person ("prep me for X", "what do I know about X", `/prep <name>`).

## Output structure

Return in this order, dropping any section that's empty (no headings for empty sections):

1. **Header line** — `<Name> — <role> at <employer>, based in <based_in>`. Use whichever of those fields are set; skip the rest. If `relationship` ≠ colleague, prefer that framing ("your cousin", "friend from the climbing gym").
2. **Summary** — the `## Summary` section, regenerated first if stale.
3. **Recent log** — the most recent 5 entries from `## Log`.
4. **Open threads** — the full `## Open threads` section.
5. **Upcoming dates** — if `birthday` or `anniversary` is within 30 days from today: `Birthday in 9 days (1989-03-14, turning 37)`. Compute the next occurrence (this year if not yet passed, otherwise next year).
6. **Conversation hooks** — 2–3 bullet suggestions drawn from open threads + recent log + upcoming dates. Phrase as openers, not directives: "Ask how their kid's first week of school went" not "Bring up the kid's school".

## Lazy Summary regen

Compare frontmatter `summary_through` with the date of the newest `## Log` entry.

- `summary_through` ≥ newest log date → Summary is fresh. Use it as-is. **Read-only — no commit.**
- `summary_through` < newest log date, OR `summary_through` is missing → regenerate.

To regenerate:

1. Read all log entries dated > `summary_through` (plus existing Facts and existing Summary for grounding).
2. Write a new 2–4 sentence Summary covering: who they are, the relationship, current state of that relationship, anything notable since the last regen.
3. Update `summary_through` in frontmatter to today.
4. Write the file, `git add`, `git commit -m "prep: <slug> summary regen"`, `git push`.

A regen does **not** touch `last_contact` — running `/prep` is not a contact event.

## Tone

The brief is for the user, not for the person. Plainspoken, no hedging, no apologies for missing data. If a section is empty, drop it silently. If the entire file is empty (no Summary, no Facts, no log entries beyond a single seed), say so in one line and stop.

## Disambiguation

If `/prep <name>` is ambiguous, follow `disambiguate.md` first, then prep the resolved person.
