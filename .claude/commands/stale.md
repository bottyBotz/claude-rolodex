---
description: List contacts you haven't logged in N days (default 90)
argument-hint: [days]
---

N = $ARGUMENTS, defaulting to **90** if no argument is supplied.

Scan `people/*.md` (excluding `people/_archive/`). For each file, compute days since `last_contact` (today − last_contact). Filter to files where days ≥ N. Group output by `relationship` (family / friend / colleague / other), sorted by `last_contact` ascending within each group.

Output format:

```
## Stale ≥ <N> days

### Family
- Pat Lee (pat-cousin) — 142d ago

### Colleagues
- ...
```

End with a one-liner: `Archive candidates: move manually to people/_archive/ when you've actually fallen out of touch.`

Read-only. Never auto-move files. Never commit.
