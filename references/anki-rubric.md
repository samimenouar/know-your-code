# Anki Card Rubric

Write 1–3 cards per session, and only when the user has said yes to cards.

## Output Format

Append the cards to `.learning/anki-cards.tsv` (UTF-8). If the file does not exist, create it with these three lines, which tell Anki how to import it:

```text
#separator:tab
#html:true
#tags column:3
```

When you create the file, tell the user they can add `.learning/` to `.gitignore` to keep their cards out of the repo.

Write one card per line, with three fields separated by real tab characters: front, back, tags.

- Escape `&`, `<`, and `>` as `&amp;`, `&lt;`, and `&gt;`. Otherwise code like `Promise<User>` loses text on the card.
- Use `<br>` for a line break inside a field, and a space in place of a tab.
- Do not start a field with `#` or `"`. Anki drops lines that start with `#` and strips quotes that open a field.
- Write tags as lowercase words separated by spaces, such as `debugging async databases`.

## What to Include

Engineering knowledge that applies in any codebase:

- **Failure modes:** *"Why can fire-and-forget async work in an HTTP handler hide errors, and how do you prevent it?"*
- **Trade-offs:** *"When should webhook idempotency be enforced in the database instead of an in-memory cache?"*
- **Patterns:** *"Why does separating domain types from API DTOs limit the impact of schema changes?"*

## What to Exclude

- File paths, line numbers, and names from this repo (*"Which file defines `verifyToken`?"*).
- Syntax trivia and details likely to change soon.
- Broad prompts (*"Explain how auth works."*).

## Check Each Card

1. Would it still be useful in two years, on a different codebase? If not, generalize it or drop it.
2. Can the answer be recalled in 15 seconds (2–4 short lines)? If not, shorten or split it.
