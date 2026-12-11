# Changelog

## v2 — 2026-12-15

First public version, rewritten after the dltHub team hackathon on 2026-12-10.

- Works with any coding agent the dltHub AI Workbench supports (Claude Code, Cursor, Codex, Cortex Code). The agent sets up the workspace itself in STEP 0, then asks for one restart so skills and the workspace MCP server load.
- The agent must use the installed Workbench skills, not read and imitate SKILL.md files.
- Secrets rules: credentials go in `.dlt/*.secrets.toml`, never into the chat, and the agent never prints connection strings.
- One named `playground` destination for raw data and the model, locally and on dltHub.
- A privacy filter that runs inside the pipeline, before load.
- Narrator rolled with a real random number.
- Slide 16 share card is a collectible pixel-art game card: an original 8-bit Christmas character, the name `dltHub <Source> Wrapped 2026` (e.g. `dltHub Spotify Wrapped 2026`), a data-earned archetype, three traits, three live stats and a rarity from the verdict score.
- Slide 17 says entering is optional and means posting your Wrapped publicly.
- Deploy steps match the dlthub-platform toolkit: `setup-runtime` → `prepare-deployment` → `deploy-workspace`.
