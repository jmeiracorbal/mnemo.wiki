# mnemo documentation

> **PERSISTENT MEMORY FOR AI CODING AGENTS**
>
> A local-first memory layer for Claude Code, Codex, Cursor, OpenCode and Pi.

[Get started with installation](Installation) · [Explore the CLI](CLI-Reference) · [View the project on GitHub](https://github.com/jmeiracorbal/mnemo)

---

mnemo is local, project-scoped memory for AI coding agents. Claude Code, Codex, Cursor, OpenCode and Pi share one memory store. Their lifecycle events and memory commands pass through a durable local controller; agent processes do not write SQLite directly.

```text
agent hooks / MCP tools  →  durable controller  →  SQLite + FTS5
         any agent       ←  shared project memory  ←  .mnemo id
```

## Start here

- [Installation](Installation): install the binary and controller, then activate a project.
- [Agent Integrations](Agent-Integrations): supported agents, native execution identity and memory tools.
- [CLI Reference](CLI-Reference): commands, tool surfaces and retired manual-session commands.

## How it works

- [Durable Events](Durable-Events): JetStream controller, event types, idempotency and failure behavior.
- [Storage and Migrations](Storage-and-Migrations): SQLite, FTS5 and schema maintenance.
- [Troubleshooting](Troubleshooting): diagnostics, controller service and common fixes.

The [repository README](https://github.com/jmeiracorbal/mnemo) gives a brief overview. Maintainer implementation guides remain in the repository under [`docs/maintainers`](https://github.com/jmeiracorbal/mnemo/tree/main/docs/maintainers).

---

*One project identity. Every supported agent. Durable context across sessions.*
