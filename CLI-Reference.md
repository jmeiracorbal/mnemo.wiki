# CLI reference

> **REFERENCE / 02** — The primary commands and memory tool surfaces.

Run `mnemo --help` or `mnemo <command> --help` for the exact flags supported by your installed version. The commands below are the primary user-facing surfaces.

| Command | Purpose |
|---|---|
| `mnemo init --agent=all` | Activate a project and write its `.mnemo` marker |
| `mnemo doctor --agent=all --path=.` | Read-only project and setup diagnostics |
| `mnemo setup status --agent=all` | Inspect installed global integrations |
| `mnemo setup refresh --agent=all` | Refresh integrations and controller service |
| `mnemo update [--prerelease]` | Confirm and install a released mnemo update; opt into alphas and betas with the flag |
| `mnemo search "query" --project=ID` | Search project memories through the controller |
| `mnemo context ID` | Format previous-session context through the controller |
| `mnemo stats` | Show memory statistics |
| `mnemo projects list` | Inspect project identities |
| `mnemo memories review --project=ID` | Inspect possible conflicts |
| `mnemo db migrate --check` | Validate database schema without applying changes |
| `mnemo export backup.json` | Export memories to JSON |

`mnemo events publish` and `mnemo events invoke` are integration surfaces for agents that have a genuine native execution ID. `mnemo controller serve` is normally started by the per-user service manager. Do not use retired `mnemo save`, `mnemo capture`, or `mnemo session start/compact/end` commands; agent writes use memory tools and controller commands. The `session exists`, `obs-count`, and `project-obs-count` subcommands remain read-only checks.

## Memory tools

MCP agents can call `mem_save`, `mem_search`, `mem_context`, `mem_session_summary`, `mem_get_observation`, `mem_capture_passive`, `mem_update`, tag tools and `mem_doctor`. Pi exposes equivalent native tools through its extension. Memory-writing calls require the canonical `project` ID from `.mnemo` and the session-workspace `directory`; callers do not provide a mnemo session ID.

`mem_search` can use full-text `query`, hard filters `tags`, `topic_key`, `type`, `project`, and ranking hint `prefer_tags`. `mem_context` supports the same tag/topic filtering for recent observations. Admin MCP tools `mem_delete`, `mem_stats`, and `mem_timeline` are available with `mnemo mcp --tools=admin`.

For manual maintenance, `mnemo projects merge`, `mnemo projects rename`, and `mnemo memories mark-reviewed`, `mark-stale`, `supersede`, or `consolidate-topic` offer explicit curation workflows. Inspect their `--help` and preview changes with `--dry-run` where offered. [Durable Events](Durable-Events) explains why integrations never write SQLite directly.
