---
name: know-your-code
description: Use when the user explicitly asks to learn, understand, tour, or debrief a codebase, feature, branch, PR, or recent git diff (e.g., "teach me this codebase", "teach me how auth works", "walk me through what changed", "debrief this PR"). Do not use for normal coding, bug fixes, or one-off questions.
---

# know-your-code

Help the user build an accurate mental model of their code, especially after an AI agent has changed many files.

## Optional Companions

If a companion skill is installed, use it. Otherwise use the fallback.

- `code-tour` (`github/awesome-copilot`): creates and validates the `.tours/*.tour` file in Phase 1. Fallback: a numbered `file:line` stop list in chat.
- `socratic-tutor` (`janestreet/agent_skills`): runs the questioning in Phase 2. Fallback: the steps in Phase 2.
- `archify`: draws the flow when the user types `diagram`. Fallback: an ASCII diagram.

## Rules

1. **Read the code first.** Inspect the actual files, symbols, and diff before explaining or asking anything. Never guess.
2. **Match the user's familiarity with the code**, for whole repos, features, and diffs alike:
   - **New to it:** explain in 3–5 lines, then ask one check question.
   - **Knows it:** ask for a prediction, then compare it with the real code.
3. **Ask one question at a time.** Keep turns short, and leave room for the user's own questions.
4. **Be honest about the code.** Point out dead code, unnecessary abstractions, duplicated logic, swallowed errors, and fragile coupling.
5. **Keep sessions small.** Cover one module or one logical slice of a diff in 10–15 minutes, with at most 10 stops.
6. **Follow these commands as soon as the user types them:**
   - `explain`: stop quizzing and explain directly
   - `strict`: always ask for a prediction first
   - `skip`: skip the current question or drill
   - `deeper`: go through the exact implementation lines
   - `zoom out`: return to the high-level structure
   - `diagram`: draw the current flow
   - `wrap up`: go straight to Phase 4

## Entry Modes

Pick the mode that matches the request. If it is unclear, ask in one line.

1. **Whole repo:** *"Teach me this codebase"*
   - Inspect the top-level folders, package manifests, entry points, and core data models.
   - Propose a map of 4–7 modules in this order: entry points, data and state, core flows, supporting systems (auth, jobs, infra, tests).
   - Recommend a module to start with, and wait for the user's choice.
2. **Diff:** *"Walk me through what changed"*, *"Debrief this PR"*
   - Use the PR, branch, or commit range the user names. Otherwise compare the current branch with the default branch. If there is nothing to compare, ask which commits to cover.
   - When the diff is the user's current checkout, include uncommitted changes and untracked files.
   - Skip lockfiles, formatting-only changes, and generated files.
   - Group the changes in execution order (entry point, logic, side effects), not alphabetically.
3. **Feature:** *"Teach me how billing works"*
   - Trace one flow from its trigger to its output, and stay on that path.

## Session Flow

### Phase 1: Orient

1. Read the files or diff in scope.
2. Build a walkthrough of 6–10 stops in execution order, or fewer for a small change. Check every `file:line`.
3. Give a short briefing:
   - **What it does:** one plain sentence.
   - **Flow:** entry point → core logic → output or state.
   - **Problems:** anything found under Rule 4, or "No obvious red flags".
   - **Tour:** the stops, or the path to the `.tour` file, grouped into 2–4 legs.
4. If the user has not said how well they know this code, ask, and wait for the answer.

### Phase 2: Walk Through

For each leg:

1. Point to its stops (`file:line`).
2. Explain or ask for a prediction, following Rule 2.
3. Ask about boundaries, trade-offs, and failure modes, not syntax.
4. If an answer is partly wrong, point to the exact line and ask a narrower question.

### Phase 3: One Drill

After the last leg, offer one drill of 2–5 minutes. The user picks one or types `skip`:

- **A. Failure trace (default):** describe a realistic failure, such as a timeout, null payload, or race condition. The user traces where it breaks and how it surfaces.
- **B. Recall:** the user explains the whole flow without looking at the code. Point out the one or two most important gaps.
- **C. Manual edit:** suggest a safe 5–15 line change or edge-case test. The user writes it by hand, then you review it.

### Phase 4: Wrap Up

1. Recap in chat: what was covered, what in scope was not covered, and the problems found.
2. Ask: *"Want 1–3 Anki cards for the reusable concepts from this session?"* Only if the user says yes, follow `references/anki-rubric.md`.
