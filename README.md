# DIY Wrapped

Build your own 2026 Wrapped from your own data: Strava, a Garmin export, your Spotify history, GitHub, your coding-agent logs, or anything else you can load.

One prompt, pasted into your coding agent, sets up the [dltHub AI Workbench](https://github.com/dlt-hub/dlthub-ai-harness) and takes you from raw data to a 17-slide app deployed on dltHub with a link you can share:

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
- A coding agent that can run terminal commands. The dltHub AI Workbench supports Claude Code, Cursor, Codex and Cortex Code; others may work.
- A free [dltHub](https://app.dlthub.com) account
- Your data: API access or an export file. No data? Add "demo" to the prompt for emulated data (fun, but not eligible for the competition).

## Setup

1. Make an empty folder and open your coding agent **inside it** (not in a parent folder):

   ```bash
   mkdir wrapped && cd wrapped
   ```

2. Open [`PROMPT.md`](PROMPT.md) (or the raw [`prompt.txt`](prompt.txt)), fill in the two lines at the top, and paste it into your agent.
3. The agent sets up the workspace itself: it installs the dltHub AI Workbench for your agent and the toolkits your source needs.
4. Skills and the workspace MCP server only load when the agent starts. So after setup the agent asks you to **restart it in the same folder and paste the prompt again**. The second time it sees the setup is done and starts building. (Cursor: also enable the `dlt-workspace-mcp` server in Cursor Settings → MCP.)
5. When the agent needs credentials, it tells you which file to put them in. **Never paste credentials into the chat.**

Expect an afternoon. The agent stops only for credentials, your dltHub workspace, and anything that spends budget.

## Privacy

The prompt tells the agent to filter data **before** it lands in the database: no message or prompt text, no file paths, no GPS, no addresses, no real repo or client names, no secrets. Places show at most a city or a category. Health data shows only as trends, and nothing medical goes on a slide. Check what your app shows before you share the link.

## The competition (optional)

You don't have to share anything. Build your Wrapped, keep it to yourself, delete it after the holidays: that's completely fine, and the prompt and the tools are free to use either way.

The competition is the marketing part, and we'd rather say that plainly. We're a small team, and the best advertising we can get is people showing what they built. So the deal is: **to enter, you post your Wrapped publicly**, and in return we give away dltHub credits. If you don't want your data or your name out there, just skip it.

To enter:

1. Post your live dltHub app link publicly, on LinkedIn, X, Reddit or your own blog. Only the live app link counts as an entry, not a screenshot.
2. Tag dltHub so we see it. Posted somewhere we can't see? Tell us in the dltHub community Slack or at community@dlthub.com.

Open Dec 15, 2026 – Jan 6, 2027. 1,000 in dltHub credits for the best entries, reviewed by the dltHub team. Real data only: demo Wrappeds are fun but can't enter. Full rules: https://dlthub.com/blog/2027-wrapped

Thanks if you do. It genuinely helps.

## Something broke?

Open an issue with the **Friction report** template: what you asked, what the agent did, and where it went wrong. We fix the prompt and the Workbench skills from these reports. Prompt changes are listed in [`CHANGELOG.md`](CHANGELOG.md).
