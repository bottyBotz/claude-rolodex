# find — query across people

Loaded when: the user is asking a question that scans `people/` rather than reading one file. Triggers: "who works at X", "who lives in X", "whose birthday is in May", "who told me about X", "who are my friends in <place>".

## Query patterns

| User says | Strategy |
|---|---|
| "Who works at Acme" | Grep `employer:` in frontmatter across `people/*.md`. |
| "Who lives in Springfield" | Grep `based_in:` (case-insensitive). |
| "Whose birthday is in May" | Grep `birthday:` and filter month == 05. |
| "Who told me about the bouldering gym" | Grep all log lines for "bouldering" — return slug + matching line. |
| "Who haven't I seen in a while" | Hand off to `/stale`. |
| "Who are my colleagues at Acme" | Two-clause: `employer: Acme` AND `relationship: colleague`. |
| "Family birthdays this month" | `relationship: family` AND `birthday` month == current month. |
| "Who speaks Portuguese" | Grep Facts for "Portuguese" + frontmatter `languages` if present. |

## Output format

- **0 matches** — one line: `No matches for <query>.`
- **1 match** — prep-style header (`Name — role at employer, based in city`) + the matched line/fact.
- **2–10 matches** — list of `<Name> (<slug>) — <relevant field>`, sorted by `last_contact` descending (most-recently-engaged first).
- **>10 matches** — list first 10, then `… and N more. Narrow with: <suggested filter>`.

## Scope

Exclude `people/_archive/` from queries by default. Include only when the user explicitly says "including archived" or "all-time".

## No commits

Find is read-only. Never write or commit during a query.

## Multi-clause queries

Combine via grep + filter — straightforward intersection of frontmatter fields and log greps. Don't try to be clever. If the user's query doesn't map cleanly to a field or log pattern, ask them to rephrase rather than guess.
