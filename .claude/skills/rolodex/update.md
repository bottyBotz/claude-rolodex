# update — fact mutation with breadcrumb

Loaded when: user is logging new info that **contradicts** an existing entry in the person's `## Facts` or in structured frontmatter (`based_in`, `employer`, `role`, `birthday`, etc.).

## Steps

1. **Detect the contradiction.** Before writing anything, scan frontmatter and `## Facts` for the field being mutated. Examples (placeholder names):
   - "Alex moved to Springfield" vs `based_in: Anytown` → update `based_in`.
   - "Alex switched to Globex" vs `employer: Acme` → update `employer`.
   - "Sam turned 6" vs `Kids: Sam (5), Robin (2)` → update the Facts bullet.

2. **Replace the fact.** Update the frontmatter field, or rewrite the bullet under `## Facts`. Do not silently delete the old value — the breadcrumb in step 3 captures it.

3. **Drop a breadcrumb in Log.** Add a dated entry that names the mutation, suffixed with `(fact updated)`:
   - `- 2026-05-07 — Moved from Anytown to Springfield (fact updated)`
   - `- 2026-05-07 — Now at Globex, was Acme (fact updated)`
   - `- 2026-05-07 — Sam turned 6 (fact updated)`

4. **Bump `last_contact`** to today.

5. **Confirm-then-commit.**
   1. Reply `✓ Updated <slug>: <field> → <new-value>`.
   2. Write the file.
   3. `git add people/<slug>.md`
   4. `git commit -m "update: <slug> <field> <new-value>"`
   5. `git push`.

## Edge cases

- **Soft contradiction** (new info expands rather than overwrites — e.g. "also speaks Spanish" when `Languages: English, Portuguese` already exists). This is **not** an update. Hand off to `add.md` and append to the existing fact.
- **Ambiguous mutation** ("Alex got promoted" — to what?). Log the bare statement to `## Log` only, then ask the user inline for the new role before promoting to `role`.
- **Slug never changes.** If someone leaves their employer, the file's slug keeps its filename. Update `employer` in frontmatter and optionally add an alias if the new context is how the user will refer to them.
- **Multi-field contradiction in one capture** ("Alex moved to Springfield and joined Globex"): two updates, two breadcrumbs, one commit. Commit subject: `update: <slug> based_in springfield, employer globex`.
- **Date of the mutation matters.** If the user says "moved in March", use the actual move date in the breadcrumb's Log entry, but the frontmatter field reflects the current truth as of today.
