# Anki Card Rubric (Opt-In)

Generate Anki cards **only** when the user explicitly opts in at the end of a session. Cap at **1–3 cards** per session.

## Output Format (`.learning/anki-cards.tsv`)
- Plain tab-separated values (`TSV`), UTF-8, **no header row** (import in Anki via File → Import → Tab-separated).
- Columns: `Front<TAB>Back<TAB>Tags`
- Replace literal tabs or newlines inside a field with spaces or `<br>`.
- Tags: space-separated lowercase words (e.g., `debugging async databases`).

## What to Include (Portable Engineering Knowledge)
- **Failure modes & debugging:** *"Why can fire-and-forget async work inside an HTTP handler drop errors silently, and how do you prevent it?"*
- **Trade-offs:** *"When should webhook idempotency be enforced in the database vs. an in-memory cache?"*
- **Patterns & invariants:** *"Why does separating domain types from API DTOs reduce blast radius during schema changes?"*

## What to Exclude (Fragile Repo Trivia)
- File paths, line numbers, or variable names (*"Which file defines `verifyToken`?"*).
- Syntax trivia or implementation details likely to change next week.
- Broad essay prompts (*"Explain how auth works."*).

## Quick Filter
1. Would this card still be useful **2 years from now on a different codebase**? If no, cut or generalize it.
2. Can you recall the answer in **under 15 seconds** (2–4 concise lines)? If no, tighten or split it.
