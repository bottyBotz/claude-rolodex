# add — capture new info or new person

Loaded when: user is logging new information about a person and that info does **not** contradict an existing Fact or structured frontmatter field.

## Steps

1. **Resolve the slug.** Match the user's reference (name, alias, or context clue) to a `people/<slug>.md` file. If multiple files could match, stop and read `disambiguate.md`. If the input clearly signals a new person ("just met", "introduce", "new contact"), skip to step 3.

2. **Append to Log.** Insert `- YYYY-MM-DD — <gist>` at the top of the `## Log` section. Date in `YYYY-MM-DD`. Gist = one short clause, the durable nugget — strip filler words.

3. **Create new person file (if new).** Path: `people/<firstname>-<distinguisher>.md`. Distinguisher = employer / relationship / hobby / location — whatever is most memorable. Lowercase, hyphenated. Seed with frontmatter (whatever is known) and the four section headers. Leave Summary / Facts / Open threads empty if there's nothing yet.

4. **Bump `last_contact`** in frontmatter to today.

5. **Auto-promote to Facts** if the captured info matches an explicit category OR reads as a stable trait:
   - **Explicit categories** → always promote: family / partner / kids / location / role / employer / birthday / anniversary / allergies / languages / pets.
     - For categories that are structured frontmatter fields (`based_in`, `employer`, `role`, `birthday`, `anniversary`), update the frontmatter directly.
     - For everything else (Partner, Kids, Allergies, Languages, Pets), add a bullet under `## Facts`.
   - **Judgment clause** → promote anything else that reads as a durable trait: hobby, dietary restriction, sports team, recurring health issue, instrument, etc. When in doubt, log only and promote on a second mention.
   - The Log entry stays as the breadcrumb either way.

6. **Auto-detect Open threads.** If the gist contains any of: "I'll send", "I'll share", "I owe", "they want", "wants me to", "follow up", "ping me", "send them", "promised", "told them I'd" — append a bullet to `## Open threads`. Phrase from the user's perspective: "Send them the eval harness link" not "They want the link".

7. **Confirm-then-commit.**
   1. Reply `✓ Logged <slug>: <gist>` (or `✓ New: <slug>` for new files).
   2. Write the file.
   3. `git add people/<slug>.md`
   4. `git commit -m "log: <slug> <gist>"` (or `new: <slug>` for new files).
   5. `git push`.

## Edge cases

- **Gist is too long for a commit subject.** Truncate to ~60 chars. The full gist still goes into the Log line.
- **Multiple facts in one capture.** Split into multiple Log entries with the same date, in the order they appeared. One commit covers all of them.
- **No date in user input.** Default to today.
- **Past-dated capture** ("met them last Tuesday"): resolve to absolute date, use that for the Log entry. `last_contact` should reflect the actual contact date, not today.
