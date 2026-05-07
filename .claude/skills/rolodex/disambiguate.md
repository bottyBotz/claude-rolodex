# disambiguate — resolve ambiguous names

Loaded when: a bare name in the user's input matches more than one `people/<slug>.md` file (by `name` or `aliases`).

## Resolution order

Try each step in order. Stop at the first that resolves to one person.

1. **Context clues in the current message.** Employer ("Joe at Acme"), location ("Joe in Springfield"), role ("Joe the designer"), hobby ("Joe from the climbing gym"), relationship ("my cousin Joe"). Match against frontmatter and Facts.
2. **Recency in this conversation.** Was one of the candidates already mentioned in the last few turns? Default to that one.
3. **Frequency.** The candidate with the most `## Log` entries wins as the implicit default.
4. **Ask.** One-line clarifying question. Surface candidates by their distinguisher, not by slug.

## Clarifying question template

```
Two Joes — which one?
1. Joe Lee — designer at Acme
2. Joe Park — your cousin in Springfield
```

Pick the most-distinguishing field per candidate (employer + role for colleagues; relationship + location for family/friends; hobby for someone met in a hobby context).

For three or more candidates, same template, longer list. If there are >5 candidates with the same first name, lead with: `<N> Joes in your rolodex — top by recency:` and list the 3 most-recently-logged.

## After resolution

Once disambiguated, hand off to the appropriate sub-skill (`add.md`, `update.md`, `prep.md`) with the resolved slug. Do not re-ask within the same turn.

## New-person signal trumps disambiguation

If the message contains "just met", "new contact", "introduce", treat it as a new person and route to `add.md` step 3 (create new file). Don't try to match existing candidates.

## Implicit default fallback

If steps 1–3 all fail and the user's message is mid-flow (a stray name with no context), prefer asking once over guessing wrong. A wrong silent default writes to the wrong file and pollutes the rolodex.
