# mnemo documentation

mnemo is local, project-scoped memory for AI coding agents. Claude Code, Codex, Cursor, OpenCode and Pi share one memory store. Their lifecycle events and memory commands pass through a durable local controller; agent processes do not write SQLite directly.

## Start here

- [Installation](Installation): install the binary and controller, then activate a project.
- [Agent Integrations](Agent-Integrations): supported agents, native execution identity and memory tools.
- [CLI Reference](CLI-Reference): commands, tool surfaces and retired manual-session commands.

## How it works

- [Durable Events](Durable-Events): JetStream controller, event types, idempotency and failure behavior.
- [Storage and Migrations](Storage-and-Migrations): SQLite, FTS5 and schema maintenance.
- [Troubleshooting](Troubleshooting): diagnostics, controller service and common fixes.

The [repository README](https://github.com/jmeiracorbal/mnemo) gives a brief overview. Maintainer implementation guides remain in the repository under [`docs/maintainers`](https://github.com/jmeiracorbal/mnemo/tree/main/docs/maintainers).

## Community

- [Contributing](https://github.com/jmeiracorbal/mnemo/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/jmeiracorbal/mnemo/blob/main/CODE_OF_CONDUCT.md)
- [Security](https://github.com/jmeiracorbal/mnemo/blob/main/SECURITY.md)
- [Site](https://jmeiracorbal.github.io/mnemo/) · [Roadmap](https://github.com/jmeiracorbal/mnemo/blob/main/ROADMAP.md)
