# Installation

> **GET STARTED / 04** — Install mnemo, activate a project and connect your agents.

mnemo runs locally: one binary, one per-user event controller, and opt-in project integrations. Supported agents are Claude Code, Codex, Cursor, OpenCode and Pi.

## Install

To install the `v1.0.0-alpha.2` prerelease after its assets are published:

```bash
curl -sSf https://raw.githubusercontent.com/jmeiracorbal/mnemo/main/install.sh | MNEMO_VERSION=v1.0.0-alpha.2 bash
```

Omit `MNEMO_VERSION` to install the latest stable release. `mnemo update` follows stable releases by default; use `mnemo update --prerelease` to opt into published alphas and betas.
The `--prerelease` flag first ships in `v1.0.0-alpha.2`. Older binaries, including `alpha.1`, must use the pinned installer command above to reach this version.

The installer detects agents (`--agent=auto`). To prepare one or all explicitly:

```bash
curl -sSf https://raw.githubusercontent.com/jmeiracorbal/mnemo/main/install.sh | bash -s -- --agent=codex
curl -sSf https://raw.githubusercontent.com/jmeiracorbal/mnemo/main/install.sh | bash -s -- --agent=all
```

Keep `mnemo` on the PATH visible to your agent application. The binary runs the MCP server, publisher commands, and the local controller. `mnemo setup refresh --agent=all` installs or refreshes the controller as a per-user service; macOS uses launchd, Linux uses systemd user services, and Windows uses Task Scheduler. No separate NATS installation is needed. Restart the agent after installation or updates.

Claude Code users can also install the plugin with `claude plugin marketplace add jmeiracorbal/mnemo` and `claude plugin install mnemo@mnemo`. The plugin does not replace the `mnemo` binary or its controller.

## Activate a project

```bash
cd your-project
mnemo init --agent=all
mnemo doctor --agent=all --path=.
mnemo setup status --agent=all
```

Use `--agent=claudecode`, `codex`, `cursor`, `opencode` or `pi` to select one integration. `mnemo init --no-project-rules` creates only the project marker. The `.mnemo` file contains the canonical project ID; global integrations are inert without a valid marker. Do not derive the ID from the path or share a marker between unrelated clones.

Open an agent session in that project. Its integration publishes lifecycle events and exposes memory tools. Ask the agent to save a decision with `mem_save` and search with `mem_search`; do not create a manual CLI session. [Agent Integrations](Agent-Integrations) explains each transport.

## Update and remove

```bash
mnemo update --check
mnemo update
mnemo update --prerelease --check
mnemo update --prerelease
mnemo setup refresh --agent=all
mnemo setup uninstall --agent=codex
```

`mnemo update` updates mnemo and refreshes its integration files, not the agent applications. Restart active sessions afterwards. `mnemo setup uninstall` removes selected global integration files and the controller service according to the setup flow; check `mnemo setup uninstall --help` before removing a shared setup.

For a source build, run `go build -o ~/.local/bin/mnemo ./cmd/mnemo/` and then `mnemo setup refresh --agent=all`. See [Troubleshooting](Troubleshooting) when the controller is unavailable.
