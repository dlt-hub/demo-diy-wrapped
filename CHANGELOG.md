# Changelog

## v2 — 2026-12-15

First public version, rewritten after the dltHub team hackathon on 2026-12-10.

- Setup happens in the terminal before Claude starts, so skills and the workspace MCP server load.
- The agent must use the installed Workbench skills, not read and imitate SKILL.md files.
- Secrets rules: credentials go in `.dlt/*.secrets.toml`, never into the chat, and the agent never prints connection strings.
- One named `playground` destination for raw data and the model, locally and on dltHub.
- A privacy filter that runs inside the pipeline, before load.
- Narrator rolled with a real random number.
- Slide 17 says entering is optional and means posting your Wrapped publicly.
- Deploy steps match the dlthub-platform toolkit: `setup-runtime` → `prepare-deployment` → `deploy-workspace`.
