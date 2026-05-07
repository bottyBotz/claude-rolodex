---
description: Birthdays and anniversaries in the next N days (default 30)
argument-hint: [days]
---

N = $ARGUMENTS, defaulting to **30** if no argument is supplied.

Scan `people/*.md` (exclude `people/_archive/` by default). For each file with a `birthday` or `anniversary` frontmatter field, compute days until the next occurrence — this year if not yet passed, otherwise next year. Filter to ≤ N days away. Sort ascending by days remaining.

Output format:

```
## Upcoming ≤ <N> days

- 2026-05-16 — Alex Rivera's birthday (in 9 days, turning 37)
- 2026-05-22 — Pat & Jordan anniversary (in 15 days, 8 years)
```

For ages, compute from the original `birthday` year. For anniversary durations, compute from the `anniversary` year.

Read-only. Never commit.
