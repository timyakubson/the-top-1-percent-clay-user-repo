# The Top 1% Clay.com User Repo

Use Clay the way the top 1% of users do now: through the Clay CLI inside your AI coding agent (Codex, Claude Code, Cursor or any other), with workflows instead of tables and Audiences as your own database.

## What is inside

- `.agents/skills/clay-cli/SKILL.md`: one skill that covers the whole thing in five modes.
  1. **Setup:** install the Clay CLI and sign in.
  2. **Train:** teach it how you build (your naming, providers, own API keys, saved Claygents and functions) and check your data costs.
  3. **Build:** describe a job in one prompt, plan it, test 5 rows, then run it as a workflow.
  4. **Audiences:** keep your companies and people in one place and stop paying twice for the same data.
  5. **Improve:** make your Claygents more accurate and turn the winners into reusable functions.
- `AGENTS.md`: the instructions every agent reads. `CLAUDE.md` and `GEMINI.md` just point to it.
- `context/clay-preferences.example.md`: the template for your personal preferences file.

## Get started

1. Clone this repo and open your AI coding agent inside it.
2. Say: "Set up Clay."
3. Then: "Train the CLI on how I build." Built tables in more than one Clay workspace? It will help you sign into all of them, learn from each, and merge what it learns into one preferences file.
4. Then dictate your first job, for example: "Find chief marketing officers at banks with 50 to 200 employees and find their work emails."

## Works with any AI coding agent

| Agent | How it finds the skill |
|---|---|
| Codex | Reads `AGENTS.md` and loads skills from `.agents/skills/` |
| Claude Code | Reads `CLAUDE.md` (points to `AGENTS.md`) and loads skills from `.claude/skills/`, a link to the same folder |
| Cursor, GitHub Copilot and others | Read `AGENTS.md`, which points to the skill file |
| Gemini CLI | Reads `GEMINI.md`, which points to `AGENTS.md` |

There is one copy of the skill. Edit it in `.agents/skills/clay-cli/`. On Windows, use WSL so the `.claude/skills` link works.

## The rules it follows

- Never more than 5 rows on a test without your OK.
- Shows the credit cost before every run and checks your balance before and after.
- No new tables. Every new build is a workflow. (New to Clay? Building a table or two in the Clay app is a fine way to learn how it works first.)

## Credits

Method from Eric Nowoslawski (Clay) and Tim Yakubson's Unlock GTME cohort sessions. Clay changes fast: if a command fails, run `clay --help`.
