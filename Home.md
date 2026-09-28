# Linux MCPd documentation

📖 **The documentation lives at https://nucleusv.github.io/linux-mcp-daemon/**

The docs site is built from [`docs/website`](https://github.com/nucleusv/linux-mcp-daemon/tree/main/docs/website) in this repo, so it always matches the code.

## Quick links

- [Introduction](https://nucleusv.github.io/linux-mcp-daemon/intro/)
- [Architecture: ephemeral workers](https://nucleusv.github.io/linux-mcp-daemon/architecture/ephemeral-workers/)
- [AI agent configuration](https://nucleusv.github.io/linux-mcp-daemon/ai-agent-configuration/)
- Configuration: [daemon](https://nucleusv.github.io/linux-mcp-daemon/configuration/daemon/) · [mcp-sudo](https://nucleusv.github.io/linux-mcp-daemon/configuration/mcp-sudo/)
- [MCP API reference](https://nucleusv.github.io/linux-mcp-daemon/category/mcp-api/): every tool and resource, with curl examples
- [linuxctl CLI](https://nucleusv.github.io/linux-mcp-daemon/linuxctl/overview/) · [Command reference](https://nucleusv.github.io/linux-mcp-daemon/linuxctl/command-reference/) · [Shell autocompletion (bash/zsh)](https://nucleusv.github.io/linux-mcp-daemon/linuxctl/autocompletion/)

To fix or improve the docs, open a pull request against [`docs/website/docs/`](https://github.com/nucleusv/linux-mcp-daemon/tree/main/docs/website/docs).



## Tasks

The task tracker - see [backlog/README.md](https://github.com/nucleusv/linux-mcp-daemon/blob/main/backlog/README.md) for what each status means. Generated from [`backlog/`](https://github.com/nucleusv/linux-mcp-daemon/tree/main/backlog) on every push that touches it - edit tickets there, not here.

### 🆕 New

- [FR-001 `linuxctl describe disks <name>`: a readable summary, not raw counters](FR-001-describe-disks-summary)
- [FR-002 Resources and `describe`: say "not authorized" when root is refused, instead of "permission denied"](FR-002-resource-privileged-denial-message)
- [FR-004 Emptying (truncating) a file must not read it into memory](FR-004-empty-file-without-reading-it)
- [FR-005 SSE stream: send keepalives so idle clients don't drop the session](FR-005-sse-keepalive)
- [FR-010 Richer descriptions for the 8 lowest-rated tools (Glama TDQS)](FR-010-tool-descriptions-tdqs)
- [FR-014 docker/run - launch containers from named specs](FR-014-docker-run-launch-specs)
- [FR-015 linuxctl `get <group> <keyword>` silently runs the wrong tool instead of a resource template](FR-015-linuxctl-get-falls-through-to-wrong-tool)

### 🚧 In Progress

- [FR-006 List mcpd in MCP directories](FR-006-list-in-mcp-directories)
- [FR-007 `mcpd stdio`: serve MCP over stdin/stdout, as the invoking user, never root](FR-007-mcpd-stdio-mode)

### ⛔ Blocked

- [FR-003 Live demo for the Habr article: an AI agent resolves an incident through mcpd only](FR-003-ai-incident-demo-for-article)

### 👀 Review

- [FR-008 Release v0.3.5 (stdio mode) and a Release Notes docs page](FR-008-release-0.3.5)
- [FR-009 Docs: plain `linuxctl`, not `./executables/linuxctl`](FR-009-drop-executables-path-from-docs)
- [FR-011 Manage Docker containers: list, inspect, logs, lifecycle, exec](FR-011-docker-container-management)
- [FR-012 Docker prune: remove unused containers, images, volumes, networks, build cache](FR-012-docker-prune)
- [FR-013 Docker networks: read-only listing and inspect](FR-013-docker-networks-readonly)

### ✅ Closed

_none_

### 🗑️ Rejected

_none_

