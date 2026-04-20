# MCP Stdio Bridge

A gateway that bridges [Model Context Protocol](https://modelcontextprotocol.io/) (MCP)
servers between **SSE (Server-Sent Events)** and **Stdio** transports.

---

## Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Architecture](#architecture)
- [Configuration](#configuration)
- [Security](#security)
- [Deployment](#deployment)
- [MCP Server Integration](#mcp-server-integration)
- [Operational Workflows](#operational-workflows)
- [Roadmap](#roadmap)

---

## Overview

`mcp-stdio-bridge` solves the problem of connecting MCP clients that speak SSE (e.g. remote HTTP
clients) to MCP servers that speak stdio (local processes), and vice-versa. It also ships a
**command-wrapper mode** that turns any CLI tool directly into an MCP server without writing
extra code.

**Key features**

| Feature | Detail |
|---|---|
| Dual transport | SSE (HTTP/HTTPS) and raw stdio |
| Dual mode | Proxy (forwards to subprocess) and Command-Wrapper (hosts internal MCP server) |
| API key auth | Timing-safe header or query-param key check |
| SSL/TLS | Full cert/key support including mTLS and CRL validation |
| Argument sandboxing | Per-tool allowlist/denylist regex — no `shell=True` anywhere |
| Environment scrubbing | Strips API keys and cloud credentials from subprocess environments |
| Idle timeouts | Auto-terminates stalled sessions |
| Dynamic config reload | `--watch-config` hot-reloads settings without dropping connections |
| 100% test coverage | All transports, modes, and failure paths are covered |

---

## Quick Start

```bash
pip install mcp-stdio-bridge

# Proxy mode — bridge an existing MCP stdio server over SSE
mcp-stdio-bridge --command "python my_mcp_server.py" --transport sse --port 8000

# Command-wrapper mode — wrap a CLI tool as an MCP server
mcp-stdio-bridge --mode command-wrapper --config config.yaml
```

Minimal `config.yaml`:

```yaml
host: "127.0.0.1"
port: 8000
command: "python your_mcp_server.py"
api_key: "your-secret-key"
```

---

## Architecture

The bridge has two independent axes that combine orthogonally:

```
MCP Client
├── transport/
│   ├── sse.py    — Starlette + Uvicorn, API key auth, connection limits, SSL/TLS
│   └── stdio.py  — raw stdin/stdout (logging forced to stderr)
└── mode/
    ├── proxy.py    — spawns one subprocess per connection, bridges streams bidirectionally
    │                 ActivityMonitor handles idle-timeout auto-termination
    └── wrapper.py  — internal MCP server; each wrapped_commands entry becomes an MCP tool
                      argument allowlist/denylist + shlex parsing (no shell=True)
```

`main.py` loads config, initialises logging, optionally starts a config file watcher, then
dispatches to the appropriate transport.

See [`docs/architecture.md`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/docs/architecture.md) for the full design document.

---

## Configuration

Settings are merged in this order (later wins):

1. Hardcoded defaults
2. `~/.mcp-stdio-bridge.yaml`
3. Local `config.yaml`
4. Explicit `--config` path
5. `MCP_*` environment variables
6. CLI flags

See [`docs/configuration.md`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/docs/configuration.md) for the full settings reference and JSON Schema.

---

## Security

- **API key authentication** — timing-safe comparison via `APIKeyMiddleware`
- **Security headers** — CSP, HSTS, X-Frame-Options via `SecurityHeadersMiddleware`
- **Argument sandboxing** — per-tool `allowed_args`, `allowed_patterns`, `forbidden_args`,
  `forbidden_patterns`; allowlist and denylist rules are mutually exclusive
- **Path traversal protection** — blocks `..` segments and absolute paths outside `cwd`
- **Environment scrubbing** — sensitive variables stripped by default; `env_allowlist` for
  explicit pass-through
- **No shell injection** — `shlex.split` + list-form `anyio.run_process`; `shell=True` is
  never used

See [`docs/security.md`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/docs/security.md) for the full security model.

---

## Deployment

Supports local execution, Docker, and Docker Compose.

```bash
# Docker
docker build -t mcp-stdio-bridge .
docker run -p 8000:8000 -v $(pwd)/config.yaml:/app/config.yaml mcp-stdio-bridge
```

See [`docs/deployment.md`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/docs/deployment.md) for detailed deployment guides.

---

## MCP Server Integration

Any executable that reads JSON-RPC from stdin and writes to stdout is compatible. See
[`docs/mcp-servers.md`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/docs/mcp-servers.md)
for integration requirements and tested server list.

---

## Operational Workflows

Step-by-step flows for SSE proxy, stdio proxy, and command-wrapper sessions are documented in
[`docs/workflows.md`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/docs/workflows.md).

---

## Roadmap

Planned features and future considerations are tracked in
[`docs/roadmap.md`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/docs/roadmap.md).

---

## Examples

Ready-to-use configuration templates are in the
[`examples/`](https://github.com/hackagadget/mcp-stdio-bridge/tree/main/examples) directory:

| File | Description |
|---|---|
| [`wp-cli-wrapper.yaml`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/examples/wp-cli-wrapper.yaml) | Manage WordPress via MCP using a mix of allowlist and denylist rules |
| [`git-wrapper.yaml`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/examples/git-wrapper.yaml) | Expose Git operations to local clients (allowlist-only) |
| [`sqlite-proxy.yaml`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/examples/sqlite-proxy.yaml) | Bridge an existing SQLite MCP server to SSE |
| [`security-patterns.yaml`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/examples/security-patterns.yaml) | Advanced regex-based security filtering |
| [`docker-tool-wrapper.yaml`](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/examples/docker-tool-wrapper.yaml) | Per-tool custom environment variables with Docker |

---

## Links

- [GitHub Repository](https://github.com/hackagadget/mcp-stdio-bridge)
- [PyPI Package](https://pypi.org/project/mcp-stdio-bridge/)
- [Issue Tracker](https://github.com/hackagadget/mcp-stdio-bridge/issues)
- [Changelog](https://github.com/hackagadget/mcp-stdio-bridge/blob/main/CHANGELOG.md)
