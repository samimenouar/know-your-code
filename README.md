# know-your-code

An agent-agnostic skill (`SKILL.md`) for understanding a codebase—or debriefing a big AI-generated diff—without passively skimming walls of text.

## Why

AI coding agents can edit 30 files in two minutes. Reading raw diffs alphabetically doesn't build a mental model, and passively accepting explanations doesn't stick (a 2026 Anthropic RCT found developers who delegated passively to AI scored 17% lower on comprehension and debugging than those who stayed actively engaged).

`know-your-code` turns your coding agent into an interactive walkthrough partner: it maps the code first, walks you through it in small pieces with two-way Q&A, finishes with one short active drill, and tracks what you've already reviewed so you can debrief only new commits next time.

## What It Does

1. **Orient** — Scans the repo (or `git diff` since your last reviewed commit) and creates a short, verified 6–10 stop walkthrough in execution order (via `code-tour` if installed, or a file/line stop list in chat).
2. **Walkthrough & Q&A** — Goes through 2–4 logical legs, one question at a time:
   - On unfamiliar code: explains briefly first, then asks one check question.
   - On diffs or familiar areas: asks you to predict what happens before explaining.
   - Flags dead code, bloat, or risky assumptions the AI made.
3. **One Short Drill (2–5 min, skippable)** — Pick one: trace a realistic failure mode, recall the flow from memory, or write one small 5–15 line edit by hand.
4. **Save Progress (+ Optional Anki)** — Updates `.learning/progress.md` with your mastery map and `last_reviewed_sha`. If you opt in, exports 1–3 repo-independent engineering concepts to `.learning/anki-cards.tsv`.

## Example Session

```text
You:  Walk me through what the AI just changed since main.

Agent: Briefing (14 files changed, grouped into 3 legs):
       - Purpose: Moves webhook retries from in-memory setTimeout to a DB queue.
       - Flow: routes/webhooks.ts:28 → jobs/queue.ts:61 → workers/retry.ts:19
       - Audit: workers/retry.ts:84 catches all errors and swallows them silently.
       - Tour saved: .tours/webhook-retry-debrief.tour (7 stops)

       Leg 1 — Stops 1–2 (routes/webhooks.ts:28, jobs/queue.ts:61):
       Before I explain: if the same webhook arrives twice within 200ms,
       what happens at jobs/queue.ts:68?

You:  Looks like it inserts two rows unless there's a unique constraint.

Agent: Exactly—and right now there isn't one in the migration. Want to note
       that as tech debt, ask anything about Leg 1, or move to Leg 2?
```

## What You Need

| Requirement | Status | Purpose |
| :--- | :--- | :--- |
| Any coding agent supporting `SKILL.md` (Claude Code, Cursor, Codex, Copilot, etc.) | **Required** | Runs the skill |
| [`code-tour`](https://github.com/github/awesome-copilot/tree/main/skills/code-tour) + [VS Code CodeTour extension](https://marketplace.visualstudio.com/items?itemName=vsls-contrib.codetour) | Optional (recommended) | Clickable inline `.tours/*.tour` walkthroughs in your editor |
| [`socratic-tutor`](https://github.com/janestreet/agent_skills) | Optional (recommended) | Jane Street's Socratic questioning loop |
| [Anki](https://apps.ankiweb.net/) | Optional | Import `.learning/anki-cards.tsv` if you opt in to cards |

Everything works standalone if you don't install the optional companions—built-in fallbacks handle both the stop list and the questioning loop.

## Install

Copy this folder into your agent's skills directory:

```bash
# Claude Code (global)
cp -r know-your-code ~/.claude/skills/know-your-code

# Cursor (global)
cp -r know-your-code ~/.cursor/skills/know-your-code

# Codex CLI (global)
cp -r know-your-code ~/.codex/skills/know-your-code

# GitHub Copilot / repo-local
cp -r know-your-code /path/to/your-repo/.github/skills/know-your-code
```

Optional companions:

```bash
# code-tour (via GitHub CLI)
gh skills install github/awesome-copilot code-tour

# socratic-tutor (clone and copy into the same skills folder)
git clone https://github.com/janestreet/agent_skills.git
cp -r agent_skills/socratic-tutor ~/.claude/skills/socratic-tutor
```

## Usage

Just ask naturally inside any repo:
- **Cold start:** *"Teach me this codebase"*
- **After heavy AI edits:** *"Walk me through what changed since main"*
- **Single feature:** *"Teach me how authentication works here"*
- **Resume:** *"Continue where we left off"*

**Escape hatches (type anytime):** `explain` · `strict` · `skip` · `deeper` · `zoom out` · `diagram` · `wrap up`

> **Tip:** Add `.learning/` to your global or repo `.gitignore` if you don't want personal progress notes committed to git.

## License

MIT — see [LICENSE](LICENSE).
