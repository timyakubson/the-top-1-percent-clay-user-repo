# The Top 1% Clay.com User Repo

Use Clay the way the top 1% of users do now: through the Clay CLI inside Claude Code, with workflows instead of tables and Audiences as your own database.

## What is inside

- `.claude/skills/clay-cli/SKILL.md`: one skill that covers the whole thing in five modes.
  1. **Setup:** install the Clay CLI and sign in.
  2. **Train:** teach it how you build (your naming, providers, own API keys, saved Claygents and functions) and check your data costs.
  3. **Build:** describe a job in one prompt, plan it, test 5 rows, then run it as a workflow.
  4. **Audiences:** keep your companies and people in one place and stop paying twice for the same data.
  5. **Improve:** make your Claygents more accurate and turn the winners into reusable functions.
- `context/clay-preferences.example.md`: the template for your personal preferences file.

## Get started

1. Install Claude Code, then clone this repo and open Claude Code inside it.
2. Say: "Set up Clay."
3. Then: "Train the CLI on how I build."
4. Then dictate your first job, for example: "Find chief marketing officers at banks with 50 to 200 employees and find their work emails."

## The rules it follows

- Never more than 5 rows on a test without your OK.
- Shows the credit cost before every run and checks your balance before and after.
- No new tables. Every new build is a workflow. (New to Clay? Building a table or two in the Clay app is a fine way to learn how it works first.)

## Credits

Method from Eric Nowoslawski (Clay) and Tim Yakubson's Unlock GTME cohort sessions. Clay changes fast: if a command fails, run `clay --help`.
