# The DIY Wrapped prompt

Fill in the two lines at the top, then paste everything into your coding agent, opened in an empty folder. The agent sets up the workspace, asks you to restart it once, and then builds (see the [README](README.md)).

Raw version for copying: [`prompt.txt`](prompt.txt)

```text
Build and deploy my 2026 Christmas Wrapped interactive data app on dltHub.

My data source: [FILL IN — e.g. "my Strava activities (API)", "my GitHub account", "my Spotify extended history export at ~/Downloads/spotify", "my local Claude Code logs under ~/.claude/projects/**/*.jsonl". Add "demo" to use emulated data.]
My dltHub workspace: wrapped-[YOURNAME]

====================================================================
STEP 0 — SET UP THE WORKSPACE (run this first, every time)
====================================================================
Skills, rules and the workspace MCP server load only when you (the agent) start. So setup happens in one session and the build in the next.

1. Run `uv run dlthub ai status` in this folder. If the skills `setup-secrets`, `annotate-sources`, `build-notebook` and `setup-runtime` are available to you, setup is done: skip to HOW TO WORK and STEP 1.
2. Otherwise set it up. Work in the current folder; if it isn't empty or sits inside a git repo, stop and ask me to open you in an empty folder.
   - If `uv` is missing, tell me how to install it (https://docs.astral.sh/uv/) and stop.
   - `uvx dlthub-init@latest --agent <you>`, where `<you>` is `claude`, `cursor`, `codex` or `cortex`, whichever you are. If you are none of these, use the closest one and tell me.
   - `uv run dlthub --non-interactive ai toolkit install transformations`
   - `uv run dlthub --non-interactive ai toolkit install data-exploration`
   - `uv run dlthub --non-interactive ai toolkit install dlthub-platform`
   - Plus ONE ingest toolkit for my source: `rest-api-pipeline` (APIs: Strava, GitHub, Spotify...), `filesystem-pipeline` (files and exports: Garmin export, Takeout, Claude Code logs, CSV) or `sql-database-pipeline`.
3. Then STOP and tell me, in one short message: "Setup done. Quit me, start me again in this folder, and paste the same prompt." If you are Cursor, add: "Also enable the dlt-workspace-mcp server in Cursor Settings → MCP." Do not start STEP 1 in this session.

====================================================================
HOW TO WORK (READ FIRST)
====================================================================
- Use the dltHub AI Workbench toolkits and their skills for every stage. Each toolkit's workflow rule says which skill comes next. Follow it, using the skill names below.
- Do NOT read SKILL.md files and imitate them by hand. If a skill you need isn't available to you, go back to STEP 0.
- Run with as few stops as possible. Skills ask for confirmation at several points (plans, sample runs, ontology, CDM, transformation summary). The answers are in this prompt: make the call, write it down in the file the skill produces (plan, ontology, CDM notes) as "decided from prompt", and continue. Stop and ask me ONLY for:
  1. credentials I have to enter myself,
  2. picking or creating the dltHub workspace/organization,
  3. anything that changes job resources or spends budget,
  4. a privacy call this prompt doesn't cover.
- Dependencies: every package you import (pandas, numpy, altair, marimo, beautifulsoup4, ...) goes into `pyproject.toml` via `uv add`. The platform installs only from `pyproject.toml`.

====================================================================
SECRETS (NON-NEGOTIABLE)
====================================================================
- Before touching any credential, load the `setup-secrets` skill and follow it. Write and inspect secrets only with the workspace secrets tools (`secrets_list`, `secrets_view_redacted`, `secrets_update_fragment`) or their `uv run dlthub ai secrets ...` CLI equivalents.
- Never read a `*.secrets.toml` file directly. Never edit one with sed/Write/Edit.
- NEVER print, log or echo a secret. That includes connection strings, credential objects, `to_native_representation()`, `str()`/`repr()` of credentials, decoded tokens and headers. Debug scripts print only booleans, lengths, status codes and outcomes.
- Secrets that must never leave my laptop (browser cookies, personal tokens used only for local ingestion) go in `.dlt/dev.secrets.toml`, never in the shared `.dlt/secrets.toml`.
- If a placeholder you wrote earlier shadows a real value, fix it with `secrets_update_fragment`, not by hand.
- Never ask me to paste a secret into chat.

====================================================================
STEP 1 — INGEST (ingest toolkit + destination rule)
====================================================================
1. Pick the ingest toolkit and entry skill:
   - REST / SaaS API: `rest-api-pipeline`: `find-source` → `create-rest-api-pipeline` → `validate-data`. Use the provider's official developer docs. If the docs page needs JavaScript, use the provider's official client library or OpenAPI file instead. Prefer one bulk/summary endpoint over many per-metric calls when a year of data is requested.
   - Local files / exports (Claude Code logs, Takeout, CSV/JSON/Parquet, HTML exports): `filesystem-pipeline`: `create-filesystem-pipeline` → `add-incremental-loading`. For formats without a built-in reader (e.g. Takeout HTML), write a custom `@dlt.transformer` inside that pipeline. Delete any scaffolded demo resources you don't use.
   - SQL database: `sql-database-pipeline`: `find-sql-database-source`.
   - No API at all (logged-in web pages): build a custom dlt resource with requests/BeautifulSoup inside the rest-api-pipeline project, and use `debug-pipeline` and `validate-data` from that toolkit. Credentials (e.g. cookies) go in `.dlt/dev.secrets.toml`.
2. Load up to the last 12 months (or the full available window), incrementally.
3. DESTINATION RULE (applies to every pipeline, transformation and notebook in this workspace):
   - Use ONE named destination called `playground` everywhere: `dlt.pipeline(..., destination="playground", dataset_name=...)`. Never `destination="duckdb"`: each pipeline would get its own DuckDB file, and the CDM couldn't see the raw data.
   - On dltHub, `playground` is the hosted destination. Local disk on the platform is wiped after every run, so a DuckDB file would not survive.
   - Locally, define the stand-in in `.dlt/dev.config.toml` (config, not a secret):
       [destination.playground]
       destination_type = "duckdb"
       credentials = "<ABSOLUTE path to this folder>/wrapped.duckdb"
     Use an absolute path; relative paths resolve under `.dlt/data/dev/`.
   - Dataset names must differ from the database file name (e.g. file `wrapped.duckdb`, datasets `<source>_raw` and `<topic>_wrapped`). Otherwise DuckDB reports "ambiguous reference to catalog or schema".
   - If you load Arrow/Parquet data, set `[normalize.parquet_normalizer] add_dlt_id = true` in `.dlt/config.toml`. The hosted destination needs `_dlt_id`.
4. Sources that can only be read from my laptop (local files, browser-bound cookies) can't run on the platform. Choose one:
   a. preferred: I upload the files to my own S3/GCS bucket and the filesystem pipeline reads from there; or
   b. ingest locally, write a firewall-cleaned Parquet snapshot to `snapshot/`, and deploy a `load_<source>_snapshot` job that loads it into `playground`. `.gitignore` also controls what gets deployed, so do NOT gitignore `snapshot/`. The snapshot must already be privacy-clean, because it ships with the code.
5. Demo mode: if I say "demo" or "emulate" (no credentials), read the official API docs, generate a realistic 1-year dataset matching the official endpoint schemas, and load it through dlt. A demo Wrapped is fine for fun but NOT eligible for the competition. Stamp `DEMO DATA · NOT A COMPETITION ENTRY` on slides 1, 2 and 16 and in the share card PNG.
6. Privacy firewall (enforced BEFORE data lands in the destination, inside the resource/transformer):
   - NEVER ingest raw message/prompt text, emails, tool inputs/outputs, file paths, GPS coordinates, home/work addresses, real client/repo names, or secrets. Anonymize project/repo identifiers to `Project 1, Project 2...` ranked by volume.
   - Places: named venues (gyms, studios, cafés, stores) together reveal where I live or work. Show at most the city or a venue category (e.g. "your #1 yoga studio") unless my source line says "show venue names".
   - Health data: trends and aggregates only. Nothing medical on any slide (no diagnoses, conditions, medication, or heart-rate/sleep "problems"), not even as a joke.
   - Deduplicate by primary key (`message.id`, `log_id`, event id...). Create an `ingest_quality` audit table in the raw dataset recording anomalies caught & cleaned (duplicates merged, nulls healed, skipped lines, API retries).
   - Claude Code logs (`~/.claude/projects/**/*.jsonl`, incl. subagents): keep ONLY `timestamp`, `sessionId`, `type`, `isSidechain`, `message.id`, `message.model`, `message.usage` (input, output, cache_creation, cache_read), and the anonymized project label. Never read `~/.claude/history.jsonl`. Look up current official Anthropic API pricing, cite the URL, and label cost as an estimate. These logs keep about 30 days by default: use the real window and say so.
   - Timestamps: store local wall-clock times with the column hint `timezone: False`, or convert to my local timezone in SQL before computing hours or AM/PM labels. Never display UTC as local time.
7. After loading, show me the dataset name, table names, row counts and date range.

====================================================================
STEP 2 — QUESTIONS → ONTOLOGY → CDM (transformations toolkit)
====================================================================
Every slide queries the canonical model, never the raw tables.

1. Write 6–8 Wrapped questions for my data to `wrapped_questions.md`, e.g.:
   - When am I most active (hour × weekday, local time)?
   - Biggest day, biggest drop?
   - Longest streak, longest break?
   - My mix (models / activity types / projects / genres)?
   - How efficient or consistent was I?
   - First half vs second half of the year?
   These are the use cases for `annotate-sources`: don't ask me for others.
2. Run `annotate-sources` → `create-ontology` → `generate-cdm` → `create-transformation`. Entities e.g. Subject, Session, Event/Activity, Day, Project/Category, Model/Device; a fact table at event grain; daily and hourly summaries; dimensions for day, hour, category. Local time in every time dimension.
3. The CDM is written to the same `playground` destination as the raw data, in its own dataset (e.g. `<topic>_wrapped`), by attaching to the ingest pipeline as `create-transformation` does. Do not create a second pipeline with another destination.
4. SQL rules for `@dlt.hub.transformation`:
   - A query must start with SELECT. Wrap any top-level `UNION` / `UNION ALL` as `SELECT * FROM ( ... )`.
   - Add `columns=` hints for every computed column, as the skill requires.
5. Copy `ingest_quality` into the CDM dataset (or reference it), because it feeds the data-quality slide.
6. Show me the ontology (entities + relationships), the CDM tables with row counts, and which question each table answers.

====================================================================
STEP 3 — ROLL 1 OF 4 NARRATORS (DO NOT ASK ME TO PICK)
====================================================================
Run `python3 -c "import random; print(random.randint(1, 4))"` and commit to that narrator from slide 1 to 17.

The narrator controls voice, palette, stamps, verdict banner and advice. The slide arc, layout, 4-part slide hierarchy and typography below are the same for every narrator. Map the visual metaphors to the narrator (e.g. the corkboard becomes a case-file board for Noir, a workshop pinboard for the Elf) without changing what the slide shows.

- PATH 1 — LAWFUL GOOD: Santa's Naughty-or-Nice Auditor
  Voice: warm, meticulous North Pole auditor; polite, fair, mildly astonished by odd metrics.
  Palette: `#07110D` bg, `#0D1A15` surface, `#F4EFE2` text, `#E6B84C` gold, `#7CD4B5` mint, `#E54856` crimson. Gentle snow, muted sleigh chime.
  Stamps: ON FILE / NAUGHTY / NICE / SHOCKING / FUNNY / CERTIFIED NICE. Verdict: NICE LIST (or NAUGHTY LIST) + Gift Allocation. Advice: practical, tied to a real metric.

- PATH 2 — CHAOTIC GOOD: The Over-Caffeinated Head Elf
  Voice: hyper-supportive workshop engineer turning every spike into heroic folklore.
  Palette: `#080D18` bg, `#101829` surface, `#F3F6FC` text, `#F5B73B` gold, `#5CE1E6` cyan, `#FF5A6E` coral. Warm sparkles, muted workshop bell.
  Stamps: ON FILE / CHAOTIC / HEROIC / PLOT TWIST / COMEDY / HONORARY ELF. Verdict: ELF OF THE YEAR + Tinkerer's Trophy. Advice: useful workflow upgrades framed as workshop hacks.

- PATH 3 — LAWFUL EVIL: The Ghost of Christmas Compliance
  Voice: bone-dry Big-4 winter auditor citing imaginary North Pole policies ("Policy 4.2b: Unapproved Nocturnal Output"), filing in triplicate.
  Palette: `#090B0E` bg, `#12161C` panel, `#ECEFF4` text, `#E03E52` crimson, `#63B3ED` teal, `#EAB308` amber. Subtle grid, muted rubber-stamp click.
  Stamps: LOGGED / NON-COMPLIANT / COMPLIANT / ANOMALY / AUDIT NOTE / EXEMPT (BARELY). Verdict: AUDIT FINDING + Harmless Absurd Remediation Order. Advice: deadpan bureaucratic metric-gaming, harmless if followed.

- PATH 4 — CHAOTIC EVIL: Noir Krampus (Case File Detective)
  Voice: 1940s noir investigator under a desk lamp calling me "the subject", reading the tables like a confiscated case file.
  Palette: `#08080B` bg, `#0F0F15` slate, `#ECE7DA` text, `#EF3340` red, `#8FBAD8` frost, `#E5A93C` amber. Venetian-blind slashes, quiet sleet, muted bronze bell.
  Stamps: ON FILE / NAUGHTY / NICE / SHOCKING / FUNNY / CONDEMNED. Verdict: WANTED + Coal Bounty (kg). Advice: absurd villain directives, harmless if followed.

HUMOR & SAFETY (ALL PATHS)
- Deadpan "wrong answers only": mildly shocked by a strange metric, blame an absurd external culprit (the postman, DNS, a municipal pigeon, keyboard physics, Pope Gregory XIII), then politely roll with it. Dry, clever, never cruel.
- Jokes target the data, timestamps and quirks, never me.
- Advice must be harmless if followed: nothing on eating, sleep deprivation, medication, risky finance, medical issues, or other people.
- Light 2026 event layer (Inspect drawer only): for big spikes/drops, link a verified light 2026 event (weather, sports, DST, astronomy, launches, festivals) or official API docs. Never deaths, disasters, violence, crime, elections or politics.

====================================================================
STEP 4 — THE 17-SLIDE APP (data-exploration toolkit)
====================================================================
1. Run `explore-data` on the CDM dataset to write the analysis plan (one chart spec per evidence slide), then `build-notebook` to assemble the marimo app. Every number comes from live SQL on the CDM tables via `dlt.pipeline(...).dataset()` on the `playground` destination.
2. The visuals below (corkboard, radial clock, calendar grid, seismograph, receipt...) are hand-built SVG/HTML/JS. Render them inside the marimo app (one full-screen deck in `mo.iframe` / `mo.Html`). That is allowed and expected. The app itself must be a marimo notebook served on dltHub.
3. marimo rules:
   - Every cell-local name used in more than one cell gets a `_` prefix (avoids "multiple definitions").
   - If you embed Vega yourself, Altair 6 needs vega@6, vega-lite@6, vega-embed@7.
   - Use a `css_file` to remove default padding/white frame.
   - Iframe height: never `height="94vh"` (parsed as 94px). Use `height="820"`, remove `onload="__resizeIframe(this)"`, and style `.wrapped-deck-host iframe { width:100%!important; height:calc(100vh - 20px)!important; min-height:680px!important; border:0!important; }`.

Every evidence slide has this 4-part hierarchy:
  1. Big hero number + unit (Naughty = crimson, Nice = mint/frost, Shock/Funny = gold/amber)
  2. Big claim (one punchy headline)
  3. Plain-English explainer (1–2 sentences, no unexplained jargon)
  4. Deadpan quip (one short italic blockquote with a left accent bar)

Slides:
  01. The Setup (cinema): the narrator opens your data on today's date to judge naughty or nice.
  02. Datasets & Tables (evidence, corkboard SVG): the REAL dataset name, raw table names, row counts and date span pinned on a board connected by string, with a full-window sparkline underneath.
  03. The Model (evidence, questions → ontology → CDM SVG): left, the questions from `wrapped_questions.md`; middle, the ontology as an entity graph with labelled relationships; right, the CDM tables with live row counts, each linked to its questions, plus a lineage line from the raw tables. Hero: number of CDM tables. Explainer: "We turned raw data into a clean model first, so every number in this Wrapped comes from a documented table." Drawer: ontology file, CDM docs, transformation SQL.
  04. The Twist (cinema): the narrator reviewed the tables and the verdict is NOT what they expected.
  05. Naughty #3 (evidence, bar/monolith SVG).
  06. Naughty #2 (evidence, lineup/cliff SVG).
  07. Naughty #1 (evidence, REQUIRED 24-hour radial clock SVG): 00:00 top, 06:00 right, 12:00 bottom, 18:00 left; peak hour and late-night wedge from live hourly SQL.
  08. Transition to Nice (cinema): "But you were also nice, we hear. Let's see." Folder-flip visual.
  09. Nice #3 (evidence, e.g. privacy shield card or improvement curve).
  10. Nice #2 (evidence, REQUIRED calendar streak/blackout tile grid SVG): tiles over the real data window, best streak or break outlined in accent.
  11. Nice #1 (evidence, e.g. efficiency receipt or annual odometer).
  12. Something Shocking (evidence, seismograph SVG): biggest single-day spike and overnight cliff.
  13. Something Funny (evidence, highlighted JSON evidence slip SVG): funniest anomaly + data-quality quirks from `ingest_quality`.
  14. Final Verdict (poster): full-stage banner, auditable 0–10 SQL score, top 3 exhibits, gift/bounty.
  15. Christmas Wish (cinema): a warm, playful wish for 2027.
  16. Your Wrapped Card (share, 2 columns): left, headline, privacy guarantee, quip, `Download 1080×1920 PNG` button + `Inspect SQL`; right, a 9:16 canvas preview at `height: min(630px, 73vh)`. The card is a collectible pixel-art game card, simple and flat:
      - Top row: two chips. Left `#<total rows or events, live SQL> · 2026`. Right, a rarity from the slide 14 score: 0–4 `common`, 5–7 `rare`, 8–9 `epic`, 10 `legendary`.
      - Hero: one original 8-bit Christmas character in a framed box, drawn on the canvas as a 16×16 pixel grid with `fillRect` (no images, no emoji, `imageSmoothingEnabled = false`, integer scale). Pick the character from the data's personality: an elf, a snowman, a reindeer, a gingerbread figure, a penguin in a Santa hat or a tiny Krampus. Blocky and chunky, at most 5 flat narrator-palette colours plus a dark outline, a flat shadow under its feet and a few pixel snowflakes. Blocky pixel style only; don't copy characters or textures from any existing game.
      - Title block: the card name `dltHub <Source> Wrapped 2026` with the source's real name (e.g. `dltHub Spotify Wrapped 2026`, `dltHub Garmin Wrapped 2026`), then a 2–4 word archetype in `Inter 900` uppercase that the data earns, e.g. `THE MIDNIGHT REPEAT OFFENDER` or `THE AFTERNOON QUERY WHISPERER`.
      - Three `+ trait` lines, each backed by a query (e.g. `+ Streak keeper`, `+ Night owl`, `+ Curious mind`).
      - Stat line in `JetBrains Mono`: three live numbers, e.g. `17,818 plays · 9 PM peak · 54-day streak`.
      - Footer: the live app link + `tag dltHub to enter`. Auto-size the footer text so a ~95-character link fits.
      - Background: one vertical gradient in the narrator palette. No photos, no clutter. Readable as a phone screenshot.
  17. Enter the Competition (cinema, open-door visual):
      - Headline: `Enter the dltHub Wrapped competition`
      - Intro line (above the steps): `Optional. Your Wrapped is yours, and keeping it private is fine. To enter, you post it publicly: you help us spread the word, we give away credits.`
      - Steps:
        1. Post your Wrapped app link publicly. Only the live dltHub app link counts as an entry.
        2. Tag dltHub on LinkedIn, X or Reddit, so we can see it.
        3. Posting somewhere else? Flag it to us in the dltHub community Slack or email community@dlthub.com.
      - Small print: `Open Dec 15 – Jan 6. 1,000 in dltHub credits: 500 for the winner, 100 each for 5 runner-ups. Entries are reviewed by the dltHub team. Demo data is not eligible.`
      - Demo mode: replace the steps with `This is a demo Wrapped and can't enter. Run it on your own data to compete.`
      - Primary button: `Start on dltHub →` → https://app.dlthub.com
      - Secondary link: `Want to read more? Here's how to build your own, plus more funny moments from our team →` → https://dlthub.com/blog/2027-wrapped

Design guardrails:
- Fonts: `Inter` 400–900 for copy, `JetBrains Mono` for data/SQL. No blackletter, gothic or script fonts. Slide 14 banner in `Inter 900` uppercase, `letter-spacing: 0.28em`.
- Inspect drawer (`Inspect Exhibit` button + `I` key): full case note with tap-to-reveal `[[REDACTED:...]]` spans, event/API link, advice, a running joke, a live Altair chart, and the exact copyable SQL against the CDM.
- No SVG/SQL drift: every number in an SVG comes from a live query (incl. slide 3). Never hardcode numbers.
- Controls: 17-segment progress bar, arrows + keyboard (←/→/Space/I/Esc) + swipe, muted-by-default Web Audio chime toggle.

====================================================================
STEP 5 — CHECK, THEN DEPLOY (dlthub-platform toolkit)
====================================================================
1. Pre-deploy check:
   - `uv run marimo check <app>.py`, then run the app headlessly. All 17 slides render, zero SQL errors, every slide reads CDM tables.
   - Zero privacy leaks: no `/Users/`, usernames, raw prompts, real repo names, GPS, addresses or anything medical. Zero UTC/local bugs. Zero SVG/SQL drift.
   - Screenshots at 1440×900 of slides 1, 2, 3, 7, 8, 10, 14, 16, 17; fix clipping or unreadable text. On slide 16 the sprite must be crisp (no blur) and every number on the card must match its query.
   - Demo mode: stamps on slides 1, 2, 16 and the PNG; slide 17 shows the demo message.
   - Slide 17 shows the "optional, public post to enter" intro line, the three entry steps, dates, prize and community@dlthub.com.
2. Deploy with `setup-runtime` → `prepare-deployment` → `deploy-workspace`:
   - Workspace: `wrapped-[YOURNAME]`. Run `uv run dlthub workspace list` and show me the workspaces by name AND organization before connecting or creating. Many orgs have a workspace called `playground`, and `--create` uses whatever `[runtime] organization_id` points at.
   - Destination: the code already uses `playground`, which the platform provides. Do not add MotherDuck or other credentials, and do not copy write credentials into the `access` profile. With `playground` the app needs no credentials. If the toolkit suggests a production destination, keep `playground`.
   - Deploy jobs: (a) ingest (or `load_<source>_snapshot`), (b) the CDM transformation triggered on (a) success, (c) the marimo app as an interactive job. Never schedule a job that reads files from my laptop. Run (a) and (b) on the platform and confirm the CDM tables have rows in `playground` before serving the app.
   - Serve with `dlthub serve <app>.py`. If it says the job "already has an active run", run `dlthub job cancel <app_job>` first, then serve again.
   - Make it public with `dlthub job publish <app_job>` (job name, no `.py`).
   - Normal, not errors: a config-only redeploy reports "0 added, 0 updated"; `.gitignore` also decides which files are uploaded.
3. Return the public dltHub app link and a short report: rolled narrator, toolkits and skills used (and any you couldn't use), raw and CDM row counts, ontology entities, demo or real data, retries/workarounds, and any decision you made where a skill wanted confirmation.
```
