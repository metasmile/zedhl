# Zedhl

[![Zed](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/zed-industries/zed/main/assets/badge/v0.json)](https://github.com/zed-industries/zed)
[![CI](https://github.com/metasmile/zedhl/actions/workflows/ci.yml/badge.svg)](https://github.com/metasmile/zedhl/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](./LICENSE)
[![Rust](https://img.shields.io/badge/rust-1.97.1-orange.svg)](./rust-toolchain.toml)
[![GHCR](https://img.shields.io/badge/ghcr.io-metasmile%2Fzedhl-2496ED?logo=docker&logoColor=white)](https://github.com/metasmile/zedhl/pkgs/container/zedhl)
[![GitHub stars](https://img.shields.io/github/stars/metasmile/zedhl?style=social)](https://github.com/metasmile/zedhl/stargazers)

Zedhl is a standalone headless CLI for the Zed agent. It isolates the agent
execution graph and its supporting services from the Zed application and runs
on a headless fork of GPUI's application and entity runtime, without the
editor, workspace, or visual UI/windowing layer.

It is derived from Zed's agent machinery and GPUI runtime. Zedhl is licensed
under GPL-3.0-or-later, with Apache-2.0 components where a crate declares that
license, including the forked `gpui` crate.

## Build

The repository pins Rust 1.97.1 in `rust-toolchain.toml`.

```sh
cargo build --profile zedhl-release -p zedhl
cargo test -p zedhl
```

The binary is written to `target/zedhl-release/zedhl`.

## Configure

Zedhl reads its configuration from `<user-data-dir>/config/settings.json`,
using the same schema as Zed for models, tool permissions, and
`context_servers` MCP entries. The file is watched, so edits apply without a
restart.

Provider API keys come from the environment as `<PROVIDER_ID>_API_KEY` in
upper snake case; for a provider named `my-provider`, set
`MY_PROVIDER_API_KEY`.

Minimal settings example:

```json
{
  "language_models": {
    "openai_compatible": {
      "my-provider": {
        "api_url": "https://api.example.com/v1",
        "available_models": [
          {
            "name": "my-model",
            "display_name": "My Model",
            "max_tokens": 65536,
            "max_output_tokens": 8192
          }
        ]
      }
    }
  },
  "agent": {
    "default_model": {
      "provider": "my-provider",
      "model": "my-model"
    },
    "tool_permissions": {
      "tools": {
        "terminal": { "default": "allow" }
      }
    }
  }
}
```

## Usage

Zedhl is a headless agent process, not an interactive prompt. A host starts it
with a project workdir and drives conversation threads over WebSocket.

```sh
zedhl [OPTIONS] [WORKDIR]
```

| Argument | Description |
|---|---|
| `--user-data-dir <dir>` or `--user-data-dir=<dir>` | Configuration root. Settings are read from `<dir>/config/settings.json`. |
| `<workdir>` | Project directory to open and trust for the session. |
| `--printenv` | Print the captured login-shell environment and exit before app startup. |
| `--headless`, `--allow-multiple-instances` | Accepted for host launch compatibility; ignored. |

### Launch environment

A host enables and configures the control session with `ACPWS_*` variables.
`ZEDHL_*` is accepted as an alias with a warning on stderr.

| Variable | Values | Purpose |
|---|---|---|
| `ACPWS_EXTERNAL_SYNC_ENABLED` | `true` | Enable the external sync layer. |
| `ACPWS_WEBSOCKET_SYNC_ENABLED` | `true` | Enable the WebSocket sync transport. |
| `ACPWS_WS_URL` | `host:port` | WebSocket host address. Defaults to `localhost:8080`. |
| `ACPWS_WS_TOKEN` | token | Bearer token sent on WebSocket upgrade. |
| `ACPWS_WS_TLS` | `true` | Use `wss://` instead of `ws://`. |
| `ACPWS_WS_SKIP_TLS_VERIFY` | `true` | Skip TLS certificate verification. |
| `ACPWS_STATELESS` | `true` | Keep thread storage in memory. |
| `ACPWS_SESSION_ID` | session id | Session identifier appended to the socket URL. Required when sync is enabled. |
| `ACPWS_TOOL_APPROVAL` | `always`, `never`, or anything else | `always` auto-approves tool calls, `never` rejects them, other values ask the host. |

Launch example:

```sh
export MY_PROVIDER_API_KEY="..."
export ACPWS_EXTERNAL_SYNC_ENABLED=true
export ACPWS_WEBSOCKET_SYNC_ENABLED=true
export ACPWS_WS_URL=127.0.0.1:8180
export ACPWS_SESSION_ID=ses_example
export ACPWS_TOOL_APPROVAL=always

target/zedhl-release/zedhl \
  --user-data-dir "$HOME/.local/share/zedhl" \
  /path/to/project
```

On startup, zedhl connects to
`ws://<ACPWS_WS_URL>/api/v1/external-agents/sync?session_id=<ACPWS_SESSION_ID>`
and sends `agent_ready`. The host then sends commands such as:

```json
{
  "type": "chat_message",
  "data": {
    "message": "List the files in this project",
    "request_id": "req-1",
    "acp_thread_id": null
  }
}
```

Zedhl streams `thread_created`, `message_added`, and `message_completed`
events back. The complete protocol is in
`crates/external_websocket_sync/PROTOCOL_SPEC.md`.

For a host or test without an LLM key, set `ZEDHL_STUB_BACKEND=1`; every prompt
then returns the fixed `ZEDHL_STUB_RESPONSE` (default `OK`). Logs go to stderr
and follow `RUST_LOG`.

### Prebuilt container image

Prebuilt images are published to `ghcr.io/metasmile/zedhl` on main pushes and
version tags (`latest`, `main`, and tag names); the package is public. The
binary is at `/workspace/target/zedhl-release/zedhl`:

```sh
docker pull ghcr.io/metasmile/zedhl:latest

docker run --rm \
  -e ACPWS_EXTERNAL_SYNC_ENABLED=true \
  -e ACPWS_WEBSOCKET_SYNC_ENABLED=true \
  -e ACPWS_WS_URL=host.docker.internal:8180 \
  -e ACPWS_SESSION_ID=ses_example \
  -e MY_PROVIDER_API_KEY \
  -v "$HOME/.local/share/zedhl:/data" \
  -v "$PWD:/project" \
  ghcr.io/metasmile/zedhl:latest \
  /workspace/target/zedhl-release/zedhl --user-data-dir /data /project
```

## Layout

- `crates/zedhl`: CLI binary (entry point, launch environment, settings, stub backend)
- `crates/agent`, `crates/acp_thread`, `crates/agent_servers`: agent core
- `crates/gpui`: headless application and entity runtime
- `crates/external_websocket_sync`: WebSocket control layer

## Development

```sh
cargo check --workspace
cargo test -p zedhl
```

## License

Zedhl is licensed under GPL-3.0-or-later, with Apache-2.0 components where
marked in `Cargo.toml`. See `LICENSE`, `LICENSE-APACHE`, and `NOTICE.md`.
