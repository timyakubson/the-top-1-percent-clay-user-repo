---
name: clay-cli
description: >
  The one skill for using Clay through the Clay CLI in any AI coding agent
  (Claude Code, Codex, Cursor and others): set it up,
  train it on how you build, build workflows from a spoken prompt, keep your
  data in Audiences, and turn your best Claygents into reusable functions. Use
  when someone says "set up Clay", "connect Clay", "train the CLI", "learn how
  I build", "build a workflow", "find [people] at [companies]", "move my tables
  to audiences", "is this already in my audiences", "improve this Claygent",
  "make this a function", or "check my Clay costs".
---

# Clay CLI

Audiences are where your data comes from. Workflows are the new table. The CLI is how you build both by describing what you want.

Built from Eric Nowoslawski's advice (Clay, Dec 2026) and Tim Yakubson's cohort sessions. Clay ships changes weekly, so this skill describes the method and hands exact command syntax to Clay's own plugin skills and `clay <command> --help`.

## Rules (every mode)

1. **5 rows max on any test.** Never run more than 5 rows without the user typing OK.
2. **Cost before credits.** Before any run, say the expected credit cost per row and in total. Run `clay credits balance` before and after every run and report the difference.
3. **Right workspace.** Before building anything, run `clay workspaces current` and say which workspace you are in. Never build in a client's or employer's workspace unless the user names it. `clay workspaces switch` changes the workspace for every later command, so after any switch, switch back to the build workspace and confirm it.
4. **No new tables.** Every new build is a workflow. Exception: someone who has never used Clay can build one or two tables in the Clay app to learn how it works, and for a Clay certification, which is graded on tables.
5. **Read the preferences file first.** If `context/clay-preferences.md` exists, follow it. If something is built differently from the user's way, ask "Add that to your preferences file?" and write it there when they say yes.
6. **Fix the prompt, not the output.** If a test result is wrong, change the prompt or the preferences file, then rerun the 5 rows. Never hand-edit results to make a test pass.
7. **Exact syntax comes from Clay.** For command details use Clay's own plugin skills (`workflows`, `audiences`, `cli`, `signals`, `schedules`; in Claude Code they are called `clay:workflows` and so on) and `clay <group> <cmd> --help`. If your agent cannot invoke a plugin skill by name, find its `SKILL.md` and follow it like a runbook: `find ~/.codex ~/.cursor ~/.claude ~/.config -type f -path '*/clay/*skills/<name>/SKILL.md' 2>/dev/null`. If a command here fails, check the help text before guessing.
8. **Never print tokens or API keys.** Sign-in happens in the browser.
9. No em dashes or en dashes in anything you write.

## Pick the mode

| The user says | Mode |
|---|---|
| set up / connect Clay, "clay not found", login problems | 1. Setup |
| train the CLI, learn how I build, check my costs | 2. Train |
| build / find / enrich / any dictated job | 3. Build |
| audiences, move my tables, "already in my audiences?" | 4. Audiences |
| improve a Claygent, make a function, reuse this | 5. Improve |

If `context/clay-preferences.md` does not exist and the user asks to build, offer Train first (one time, 20 to 30 minutes). If they are brand new to Clay, skip Train and start with the Rules.

## 1. Setup

1. Check: `clay --version`. If it prints a version, go to step 4.
2. Install Clay's plugin for the agent you are in (source: github.com/clay-run/agent-plugins, GETTING_STARTED.md):
   - **Claude Code** (v2.1.91+): the user types `/plugin marketplace add clay-run/agent-plugins`, then `/plugin install clay@clay-plugins` (choose "Install for you").
   - **Codex:** run `codex plugin marketplace add clay-run/agent-plugins`, then the user opens Plugins and installs **clay**.
   - **Cursor:** clone `https://github.com/clay-run/agent-plugins.git` to a temporary folder and follow `clay/skills/setup/SKILL.md` from it like a runbook (it handles Cursor's plugin policy). Delete the clone afterwards.
   - **Any other agent:** same as Cursor. The setup skill installs the `clay` command on its own, the plugin is optional.
3. Run Clay's `setup` skill (`/clay:setup` in Claude Code; in other agents invoke `clay:setup` or follow its `SKILL.md` as a runbook, see Rule 7). It installs the `clay` command and opens the browser to sign in. If the agent's command timeout is shorter than 5 minutes (common in Codex), ask the user to run `clay login` in their own terminal, then check with `clay whoami`. On a remote machine use `clay login --device`. If `clay` is "not found", add `export PATH="$HOME/.local/bin:$PATH"` to the shell startup file. Windows: use WSL.
4. Run `clay whoami` and say the workspace name. If the user has several, `clay workspaces list` and `clay workspaces switch <id>`.
5. Run `clay credits balance` and tell the user to note it as their baseline.
6. Once a week: `clay update --check` (or update the plugin) and show what changed.
7. No terminal at all? The Clay agent inside the Clay app can do the same builds. The trade-off: this skill and the preferences file do not apply there.

## 2. Train (Eric's method)

1. **Choose the workspaces to learn from.** Most people have built tables in more than one workspace (their own, an agency's, clients'). Learning from all of them gives a better picture of how they build.
   - Run `clay workspaces list` and show what they are signed into.
   - Ask: "Which other workspaces have you built good tables in?" and "Which one workspace should new workflows be built in?" (the build workspace).
   - To add missing ones, the user runs `clay login` again and ticks every workspace they want on the consent screen (up to 10 per sign in, run it again for more; signing in keeps the ones they already have). With `clay login --device` it is one workspace per run. They can only add workspaces they are a member of. For a client workspace they have left, they ask the client to invite them back, or skip it.
   - Confirm the final list with `clay workspaces list`.
2. **Study each workspace, one at a time, read only.** For each workspace on the list:
   - `clay workspaces switch <id>`, then `clay workspaces current` to confirm.
   - Review with read commands only: `clay tables list` and `clay workbooks list` (both page with `--limit 100` and `--cursor`; in shared workspaces add `--filter owner.id=<their user id from clay whoami>` to see only their own tables), `clay functions list`, `clay claygents list`, `clay routines list`. Never create, run or change anything in a workspace you are studying.
   - To study a table in depth, use `clay tables columns get <tableId>`: it returns every column with its provider, inputs, run condition and prompt. (`columns list` only gives names.)
   - **Free workspaces cannot be read.** Table reads need a paid or trial plan (`auth_forbidden` otherwise). Workaround: open the workbook's share link, click "Create workbook using template" and copy it into a paid or trial workspace the user can read, then study the copy there. A share link opened without signing in only shows table names, column counts and credit estimates, not the columns.
   - **Confirm the examples with the user before studying anything.** Show a numbered shortlist of their tables (name, workbook, created date; up to 20 at a time, newest first, tests and copies left out) and ask them to mark each one:
     - **Good:** "this is how I like to build"
     - **Avoid:** "built, but I don't like how" (ask for one line on why: too many columns, wrong provider, messy naming, too expensive, poor results)
     - **Skip:** not relevant (old, test, someone else's style)
     They can answer in one line, for example "good: 1, 4, 7. avoid: 2 (waterfall too expensive), 9. skip the rest". Only study tables marked good or avoid. If nothing is marked good in a workspace, ask whether to skip that workspace.
   - Study the **good** tables for patterns to copy, and the **avoid** tables for patterns never to repeat, using the user's reason as the rule.
   - Write notes to `context/clay-training/<workspace name>.md`: the tables marked good and avoid (with the reasons), naming, structure, enrichments and providers, connections with their own API keys, Claygents and functions worth reusing.
3. **Merge into one preferences file.** Write `context/clay-preferences.md` from `context/clay-preferences.example.md`:
   - patterns that repeat across the good tables become the rules, with the table names listed as examples
   - patterns from the avoid tables go under "Never do this", each with the user's reason
   - if a pattern shows up in both good and avoid tables, ask which way they want it
   - where workspaces disagree (for example two naming styles), show both and ask which wins
   - connections and API keys belong to one workspace and do not carry over, so list them per workspace and mark which ones the build workspace still needs
   - client specific details (their ICP, their messaging) stay in that workspace's notes, not in the general rules
   - the 5-row rule and the cost rule
   Show the file before saving it. Ask: "Anything wrong or missing?"
4. **Switch back** to the build workspace and confirm with `clay workspaces current`.
5. **Carry over what exists.** In each workspace you studied, and in the build workspace, list saved Claygents (`clay claygents list`), functions and routines (`clay functions list`, `clay routines list`). Record them in the preferences file under "Reuse first" so you reuse them instead of rebuilding. Saved Claygents and functions live in the workspace they were made in, so for ones found in another workspace, offer to recreate them in the build workspace (show the plan and cost first). Then look at the enrichments they use most and suggest templates and functions to create. Show the list, build nothing yet.
6. **Check costs (Clay changes its data credit prices, so check the current ones).** For every provider where they use their own key, ask which plan they are on with that vendor directly. Compare their cost per lookup with Clay's current data credit price. Write the cheaper option per provider into the preferences file. Never guess a vendor's price, ask the user or check the vendor's pricing page.
7. **Add their rules.** Offer these examples and write the ones they want:
   - "Scrape websites with my own ZenRows key, not Clay's scrape website action."
   - "Run Claygent first. Keep the answer if confidence is medium or higher. If low or not found, send it to Exa as a backup."
   - "Find emails cheapest first with the finders I already have connected. Stop at the first verified email."
   - "My AI provider is Claude / Gemini / GPT" (whichever keys they have connected in Clay), so every AI step uses it. See `references/model-choice.md`.
   - A naming pattern, for example `Client - ICP - date`.

## 3. Build (a workflow from one prompt)

1. Take the whole job in one prompt, ideally dictated. Example: "Find chief marketing officers at banks with 50 to 200 employees. Find their work emails. Use Claygent to find the last time their company sponsored an event."
2. **Plan with Input, Action, Output before building:**
   - **Input:** where the data starts. Check Audiences first (mode 4). Otherwise a Clay search (`clay searches query-mode reference` for the grammar), a CSV (a CSV upload trigger on the workflow), the CRM or a webhook.
   - **Start from a proven pattern** if one fits: `references/template-patterns.md` (local businesses, competitor or tool followers, job post keywords, new in role, job posts, lookalikes, mobile numbers).
   - **If the job ends in an email or message, work backwards from the copy.** List every `{variable}` in the copy, and for each one: where it comes from, the step number, and the prompt if it needs AI. Show this table. The steps in it are the workflow.
   - **Action:** what Clay does, step by step as a person would do it by hand: enrich (add a data point), qualify (decide if it fits), personalize (write something specific). Reuse anything listed under "Reuse first". Qualify before you pay: cheap checks first, and every paid step gets a run condition on the step before it. Cheapest provider first, one provider per data point unless the user agreed to a waterfall. Pick each AI step's model with `references/model-choice.md`.
   - **Output:** the audience the results go back to, plus any destination (sequencer, CRM, LinkedIn tool).
   - **Cost:** credits per row and for the full list.
   Show the plan. Wait for OK.
3. Build it as a workflow, following `clay:workflows`.
   - **Name every step so a newcomer can follow it:** `Input N -> what`, `Step N -> verb + what`, `Check N -> ICP or not?`, `Output N -> what`. Put instructions for the next person in the name, for example `(change job titles here)`.
   - **Email waterfall:** use the email finders and validators the user **already has connected** (their keys, listed in the preferences file), cheapest first. Check what exists with the workspace's connections before adding any. Validate every found email and stop at the first valid one. If none are found, fall back to the cheapest proven Claygent (Improve mode), then validate its answer too. A final "master email" step takes the first valid email in waterfall order.
   - **Clean names before they reach copy** with `references/normalisation-prompts.md` (full name, first name, company name). Fallback first name: "there".
   - **Personalised first lines:** pick from `references/first-liners.md`, preferring data the workflow already has.
4. **Before any data goes in:** check that auto run is off, or that every paid step is gated. Never let an import trigger a full run.
5. Run 5 rows. Show every column for those rows and ask the user to check them by hand: right people? real emails? is the Claygent answer sourced? Test each filter on one row that should pass and one that should fail.
6. If anything is wrong, change the prompt or preferences (Rule 6) and rerun 5 rows. When 5 rows are right, run 10 rows (with the user's OK) and check again.
7. Full run only after the user says OK. Report credits before and after.
8. Read back what Clay saved for a few rows (`clay workflows runs`, `clay workflows analysis`) and show them.
9. Save results to Audiences with the write to Audiences step (`upsert-audiences-record`), keyed on email or LinkedIn URL for people and domain for companies. Ask first if the records are new (CSV or search). For an `audience_enrichment` workflow, `clay workflows ensure-audience-writeback <workflowId>` adds the step. See `references/audiences.md`.
10. Offer to save the prompt that worked to the preferences file under "Prompts that worked".

## 4. Audiences (your mini database in Clay)

Read `references/audiences.md` first. Short version: Audiences stores every person and company once (deals too, read only). An **audience** (segment) is a saved live filter over people or over companies, nothing is copied into it. The CLI reads, counts and organises. Records are written only by the "write to Audiences" step (`upsert-audiences-record`) inside a workflow.

1. **Ask the database before paying.** `clay audiences records search-count --query 'count from people where ...'` (free). Check the field is filled (`is_not_null`) before trusting a filter on it. Only enrich or search for what is missing.
2. **Get records in** (pick one, show the plan and cost first):
   - CSV: a workflow with a CSV upload trigger and the write step at the end, then `clay workflows triggers csv upload` and `csv run --limit 5`.
   - New people or companies from Clay search: an upsert workflow wrapped in a routine (`clay routines create workflow`), run over the search results.
   - CRM: connected in the Clay app.
   - Old tables with recent data (`clay tables list`, `clay tables rows`, show the counts): a workflow that reads the rows and ends with the write step.
   Always write people with email or LinkedIn URL and companies with a clean domain. Those are the lookup keys that stop duplicates. Store where each record came from in a "List source" field.
3. **Segments** are lists within the list, made because the message changes (CMOs vs directors of paid media, banks vs credit unions). Also make a work queue segment (for example "People with no email") and a do not contact segment. Name every segment so a newcomer knows what is in it, and archive test ones. The four default segments (TAM companies, TAM contacts, ABM tier 1 companies, ABM tier 1 contacts) only apply if you work for one company and use Audiences as your database.
4. **Enrich a segment:** a workflow triggered by the segment, then the write step back onto the same records. For workflows of type `audience_enrichment`, `clay workflows ensure-audience-writeback <workflowId>` adds that step. Test with `clay workflows runs test <workflowId> --audience-segment <segmentId> --limit 5`.
5. **Keep audiences fresh** with signals (`clay signals`) for job changes, new hires, funding and job posts, or a recurring schedule (`clay schedules`). Show the cost before turning anything on.

## 5. Improve and reuse

1. **Write Claygent prompts with the pattern in `references/claygent-prompts.md`** (input, one task, exact output).
2. **Improve a Claygent before scaling it (Eric's bake-off).** The user hand checks 20 to 50 rows so the right answers are known. Then run as many Claygent variants on those same rows as it takes: tighter prompt, fewer web steps, a smaller model, a different provider's model, and a non-Claygent option (a plain AI step, or Exa). Report accuracy and cost per row for every variant, and keep going until accuracy stops going up. **The winner is the cheapest variant that hits the accuracy target, not the most accurate one.** Eric took a "find the owner of this local business" Claygent from about 50% to 88% correct on 1,000 rows this way, at about 0.1p per row, against Exa at 92% for about 0.5p. So he runs Claygent first, keeps answers with medium confidence or higher, and sends only low confidence or not found rows to Exa.
3. **Save the winner** as a saved Claygent (template) and as a function, so every workflow reuses it. Add it to "Reuse first" in the preferences file.
4. **Turn other repeated steps into functions:** the email waterfall, company name to domain, and every HTTP API call they use often (one function per API so the rate limit is shared).

## Troubleshooting

- A run stopped with a credit limit error while the workspace has credits: a per-user credit limit is set. Only a workspace admin can change it.
- A command fails: `clay <group> <cmd> --help`, then `clay support` for the support link. Report bugs with `clay feedback`.
- The build looks nothing like the user's style: the preferences file is missing or stale, rerun Train.
