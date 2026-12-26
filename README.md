# know-your-code

An agent skill that walks you through a codebase or a git diff with short questions, so you understand what your AI agent built.

## Why

AI agents can change 30 files in two minutes, and skimming the diff doesn't build a mental model.

In a 2026 [Anthropic study](https://www.anthropic.com/research/AI-assistance-coding-skills), developers who learned a new library with AI help averaged 50% on a follow-up quiz, against 67% for those who coded by hand. Participants who used AI to check their own understanding did better than those who relied on it to write the code.

## How It Works

1. **Orient:** the agent reads the code and gives you a short briefing, with 6–10 stops in execution order.
2. **Walk through:** you go through the stops in 2–4 parts, one question at a time. If the code is new to you, the agent explains first. If you know it, you predict first.
3. **Drill:** you trace a failure, recall the flow from memory, or write a small edit by hand. You can skip this.
4. **Wrap up:** you get a recap of what you covered, what you didn't, and the problems found. You can also ask for 1–3 Anki cards.

A session takes 10–15 minutes and covers one module or one part of a diff.

## Example

```text
You:   Walk me through what the AI changed since main. I know this code.

Agent: Briefing (14 files changed, 3 legs)
       - What it does: moves webhook retries from setTimeout to a DB queue.
       - Flow: routes/webhooks.ts:28 → jobs/queue.ts:61 → workers/retry.ts:19
       - Problems: workers/retry.ts:84 catches all errors and hides them.
       - Tour: .tours/webhook-retry-debrief.tour (7 stops)

       Leg 1, stops 1–2 (routes/webhooks.ts:28, jobs/queue.ts:61)
       If the same webhook arrives twice within 200 ms, what happens
       at jobs/queue.ts:68?

You:   It inserts two rows, unless there's a unique constraint.

Agent: Right, and the migration doesn't add one. Any questions about
       leg 1, or shall we move to leg 2?
```

## Install

With [Node.js](https://nodejs.org/) installed, run this and pick your agents:

```bash
npx skills add samimenouar/know-your-code -g
```

Leave out `-g` to install it in the current repo only. To update it later:

```bash
npx skills update know-your-code -g
```

Without Node.js, clone it into your agent's skills folder. For Claude Code:

```bash
git clone https://github.com/samimenouar/know-your-code.git ~/.claude/skills/know-your-code
```

For other agents, clone it into their skills folder instead:

- **Codex:** `~/.agents/skills/know-your-code`
- **Cursor:** `~/.cursor/skills/know-your-code`
- **GitHub Copilot (per repo):** `.github/skills/know-your-code`

### Optional companions

The skill works without these.

| Companion | What it adds |
| :--- | :--- |
| [`code-tour`](https://github.com/github/awesome-copilot/tree/main/skills/code-tour) | Clickable `.tours/*.tour` walkthroughs in VS Code, with the [CodeTour extension](https://marketplace.visualstudio.com/items?itemName=vsls-contrib.codetour) |
| [`socratic-tutor`](https://github.com/janestreet/agent_skills) | Jane Street's Socratic questioning |
| [Anki](https://apps.ankiweb.net/) | Spaced repetition for the cards you ask for |

```bash
npx skills add github/awesome-copilot --skill code-tour -g
```

```bash
npx skills add janestreet/agent_skills --skill socratic-tutor -g
```

## Usage

Ask in any repo:

- **Whole repo:** *"Teach me this codebase"*
- **Diff or PR:** *"Walk me through what changed since main"*
- **Feature:** *"Teach me how authentication works here"*

Say whether you already know the code, or the agent will ask.

Type any of these during a session:

| Command | Effect |
| :--- | :--- |
| `explain` | Stop the questions and explain directly |
| `strict` | Always ask you to predict first |
| `skip` | Skip the current question or drill |
| `deeper` | Go through the exact lines |
| `zoom out` | Return to the big picture |
| `diagram` | Draw the current flow |
| `wrap up` | Finish with a recap |

Anki cards are saved in `.learning/anki-cards.tsv` in the repo you are studying. Add `.learning/` to `.gitignore` if you don't want to commit them.

## License

[MIT](LICENSE)
