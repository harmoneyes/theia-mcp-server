# Theia MCP server

> **First draft.** The server wheel is in [`server/`](server/); the knowledgebase it ships with is inside it. Separate knowledgebase bundles are not published here yet.

The Theia MCP server lets an AI agent work with running Theia SDK instances. It connects to an SDK's RPC control surface (JSON-RPC 2.0 over HTTPS, events over SSE) and gives the agent tools to:

- connect to one or more SDK endpoints;
- discover the methods and events each endpoint offers, with their full schemas;
- call any method;
- subscribe to events such as cognitive load, fatigue, attention and mental readiness, and wait for them;
- read the Theia knowledgebase.

The server knows nothing about individual SDK methods. Everything it shows the agent comes from the endpoint's own discovery document, so an app that wraps the SDK can add, replace or remove methods, and the agent sees and uses them the same way. See [Extending the SDK's RPC](docs/extending-the-sdk-rpc.md).

## What this repository holds

| Folder | Contents |
|---|---|
| [`server/`](server/) | The MCP server wheels, served through the package index in [`simple/`](simple/) |
| [`knowledgebase/`](knowledgebase/) | Knowledgebase bundles, one per Theia SDK version, and how they are released |
| [`docs/`](docs/) | Developer documentation: how the server works, the RPC protocol, extending the SDK's RPC |

## How it fits together

```
 AI agent (MCP client)
        │  MCP: stdio, or Streamable HTTP at /mcp
        ▼
 Theia MCP server ──── knowledgebase bundles
        │  HTTPS: JSON-RPC 2.0 on POST, replies as JSON, SSE streams or files
        ▼
 Theia SDK RPC endpoint
   either the SDK's own RPC server,
   or an app's endpoint that wraps it and adds its own methods
```

## Give this to your AI agent

Paste this into a coding agent that can run commands on your machine, such as Claude Code, Cursor or Codex. A chat-only client (Claude Desktop, for one) cannot follow it: register the server by hand instead, as in [Quick start](#quick-start). The install link works once this repository is public with GitHub Pages serving its `main` branch, which serves the package index in [`simple/`](simple/). It names no version: a release changes nothing here.

The prompt is the `prompt` field of [`agent-prompt.json`](agent-prompt.json), served at https://harmoneyes.github.io/theia-mcp-server/agent-prompt.json.

The HarmonEyes dashboard offers the same prompt under Integrations ▸ Developer access, with that one license sentence pointing at the reader's API keys instead. Keep the two in step.

## Quick start

1. **Requirements:** Python 3.10 or later, and a running app with the Theia SDK's RPC server enabled.
2. **Install** the latest version of the server into its own virtual environment, with [uv](https://docs.astral.sh/uv/):
   ```bash
   python3 -m venv ~/.venvs/theia_native_mcp
   uv pip install --python ~/.venvs/theia_native_mcp/bin/python --upgrade --index https://harmoneyes.github.io/theia-mcp-server/simple/ theia-native-mcp
   ```
   This is a regular install: re-run it to pick up a new version. Or skip the environment and run it with `uvx`, as in [Give this to your AI agent](#give-this-to-your-ai-agent).
3. **Register** it with your MCP client. For Claude Code:
   ```bash
   claude mcp add --scope user theia -- "$HOME/.venvs/theia_native_mcp/bin/theia-native-mcp"
   ```
   Add `--settings <path>` at the end to pass a settings file, which can hold a token.
4. **Connect:** ask the agent to connect. With no endpoint given, the server looks for an SDK on this machine on ports 17420, 19420, 21420, 23420 and 25420.

Details: [docs/configuration.md](docs/configuration.md).

## The tools

| Tool | What it does |
|---|---|
| `connect` | Connects to an SDK endpoint (or finds the local one), opens an RPC session and reads its methods and events |
| `disconnect` | Ends the connection's RPC session and subscriptions |
| `list_connections` | Lists open connections and their state |
| `list_methods` | Lists a connection's methods and events with one-line summaries |
| `describe_method` | Gives a method's or event's full description and schemas |
| `call_method` | Calls a method with params by name |
| `get_events` | Reads buffered events from subscriptions |
| `wait_for_event` | Waits for the next matching event |
| `get_knowledgebase_index` | Lists knowledgebase pages and headings |
| `read_knowledgebase` | Reads a knowledgebase page, heading or text block |

How each works: [docs/how-the-mcp-server-works.md](docs/how-the-mcp-server-works.md).

## Access and security

- **What a token reaches is set by the SDK host.** By default a token reaches only the connection and status methods, the readiness settings and `get_rules`. User state (outputs, transitions, the methods that return them) and session reports must be granted per token in the SDK's RPC config, because they describe a person's eye movement and physiological state.
- **Each SDK has its own default token.** The SDK generates it on its first start and keeps it beside its certificate, readable by its OS user only. The server reads it from there. It has the default access only.
- **Each SDK has its own RPC certificate.** On its first start the SDK generates a certificate and private key for its OS user in `~/.theia/rpc_tls` (`$THEIA_RPC_TLS_DIR` if set); no build carries a private key. The server reads the certificate from `~/.theia/rpc_tls`, or from the path configured for the endpoint, and connects only to a server that proves it holds the matching private key, so a token is never sent to another program on the port.
- **HTTP mode requires a secret.** `--http` serves the MCP at `/mcp` and needs `--http-secret <secret>`; clients send it as a bearer token.

## Documentation

- [How the MCP server works](docs/how-the-mcp-server-works.md)
- [Configuration](docs/configuration.md)
- [The SDK RPC protocol](docs/sdk-rpc-protocol.md)
- [Extending the SDK's RPC](docs/extending-the-sdk-rpc.md)
- [Knowledgebase bundles](knowledgebase/README.md)

## License

Proprietary: © 2026 HarmonEyes, all rights reserved. Install and run it only to use the Theia SDK under a license agreement with HarmonEyes. See [LICENSE](LICENSE).
