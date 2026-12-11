# DIY Wrapped

Build your own 2026 Wrapped from your own data: Strava, a Garmin export, your Spotify history, GitHub, your coding-agent logs, or anything else you can load.

One prompt, pasted into Claude Code with the [dltHub AI Workbench](https://github.com/dlt-hub/dlthub-ai-harness), takes you from raw data to a 17-slide app deployed on dltHub with a link you can share:

1. **Ingest** your source with dlt, with a privacy filter that runs before anything is stored.
2. **Model** it: questions → ontology → a canonical data model.
3. **Narrate** it: one of 4 narrators is rolled at random and judges your year, naughty or nice.
4. **Build** a 17-slide marimo app where every number is a live SQL query you can inspect.
5. **Deploy** it on dltHub and get a public link.

Read how our team built theirs, and the funniest results: https://dlthub.com/blog/2027-wrapped

## The 4 narrators

| Roll | Narrator |
|---|---|
| 1 | Santa's Naughty-or-Nice Auditor (lawful good) |
| 2 | The Over-Caffeinated Head Elf (chaotic good) |
| 3 | The Ghost of Christmas Compliance (lawful evil) |
| 4 | Noir Krampus, case file detective (chaotic evil) |

You don't get to pick.

## What you need

- Python with [uv](https://docs.astral.sh/uv/)
- [Claude Code](https://docs.claude.com/en/docs/claude-code)
- A free [dltHub](https://app.dlthub.com) account
- Your data: API access or an export file. No data? Add "demo" to the prompt for emulated data (fun, but not eligible for the competition).

## Setup

Set up the workspace in your terminal **before** you start Claude. Skills and the workspace MCP server load only when Claude starts, so anything installed mid-session is invisible until a restart.

```bash
mkdir wrapped && cd wrapped
uvx dlthub-init@latest --agent claude
uv run dlthub --non-interactive ai toolkit install transformations
uv run dlthub --non-interactive ai toolkit install data-exploration
uv run dlthub --non-interactive ai toolkit install dlthub-platform
# plus ONE ingest toolkit:
uv run dlthub --non-interactive ai toolkit install rest-api-pipeline      # APIs (Strava, GitHub, Spotify...)
# uv run dlthub --non-interactive ai toolkit install filesystem-pipeline  # files/exports (Garmin export, Takeout, Claude Code logs, CSV)
# uv run dlthub --non-interactive ai toolkit install sql-database-pipeline
```

Then:

1. Start Claude **inside** that folder (`claude` in `wrapped/`), not in a parent folder.
2. Open [`PROMPT.md`](PROMPT.md) (or the raw [`prompt.txt`](prompt.txt)), fill in the two lines at the top, and paste it.
3. When Claude asks for credentials, it tells you which file to put them in. **Never paste credentials into the chat.**

Expect an afternoon. The agent stops at a few points to ask you to confirm a decision.

## Privacy

The prompt tells the agent to filter data **before** it lands in the database: no message or prompt text, no file paths, no GPS, no addresses, no real repo or client names, no secrets. Places show at most a city or a category. Health data shows only as trends, and nothing medical goes on a slide. Check what your app shows before you share the link.

## The competition

Open Dec 15, 2026 – Jan 6, 2027. Share your live dltHub app link publicly and tag dltHub on LinkedIn, X or Reddit (or flag it in the dltHub community Slack, or at community@dlthub.com). 1,000 in dltHub credits for the best entries, reviewed by the dltHub team. Only real data is eligible. Full rules: https://dlthub.com/blog/2027-wrapped

## Something broke?

Open an issue with the **Friction report** template: what you asked, what the agent did, and where it went wrong. We fix the prompt and the Workbench skills from these reports. Prompt changes are listed in [`CHANGELOG.md`](CHANGELOG.md).
