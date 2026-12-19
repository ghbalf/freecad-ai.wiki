# MCP Integration

## Overview

FreeCAD AI supports the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) for integrating external tools and exposing its own tools to external clients. Messages are JSON-RPC 2.0, carried over several transports: **STDIO** (newline-delimited JSON over a subprocess's stdin/stdout) and, since v0.20.0-alpha, **HTTP-based** transports for connecting to remote servers by URL — see [Connecting by URL](#connecting-by-url-httpsse).

The implementation has **zero external dependencies** -- it uses only Python stdlib (`json`, `subprocess`, `threading`, `sys`). The full source lives in `freecad_ai/mcp/`:

| File | Role |
|------|------|
| `protocol.py` | JSON-RPC 2.0 encode/decode helpers and message constructors |
| `transport.py` | Client transports — `StdioClientTransport` (subprocess), `SSEClientTransport` (HTTP+SSE), `StreamableHTTPClientTransport` (Streamable HTTP) — plus server transports `StdioServerTransport` and `HTTPServerTransport`, which serves Streamable HTTP at `/mcp` and the legacy HTTP+SSE endpoints alongside it. `SSEServerTransport` remains as an alias for the old name. |
| `client.py` | `MCPClient` -- connects to one external server, discovers tools, calls them; supports deferred schema loading and tool search |
| `manager.py` | `MCPManager` singleton -- connects all configured servers, registers tools into the registry with optional deferred parameter loading |
| `server.py` | `MCPServer` -- exposes built-in tools to external clients |

Four protocol revisions are supported, and the two sides reach that decision
differently: the server serves all four from one endpoint and picks per
*request*, while the client negotiates one per *connection*. See
[Protocol revisions](#protocol-revisions) and
[Protocol Era Negotiation](#protocol-era-negotiation)
([#64](https://github.com/ghbalf/freecad-ai/issues/64),
[#86](https://github.com/ghbalf/freecad-ai/issues/86)). Server and client info
are reported as `FreeCAD AI <addon version>`.

After a legacy `initialize` handshake, the client latches whatever
`protocolVersion` the server negotiated and sends it back as an
`MCP-Protocol-Version` header on every subsequent HTTP request, as the spec
requires (v0.23.1-alpha).

## MCP Client (Using External Tools)

FreeCAD AI can connect to external MCP servers to gain additional tools -- filesystem access, database queries, web APIs, or any capability provided by an MCP-compatible server.

### Configuration

Add MCP servers in the **Settings dialog > MCP Servers** section, or directly in `<FreeCADAI dir>/config.json`:

```json
{
  "mcp_servers": [
    {
      "name": "filesystem",
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-filesystem-server", "/home/user/projects"],
      "env": {},
      "enabled": true,
      "deferred": true
    },
    {
      "name": "my-database",
      "command": "python3",
      "args": ["/path/to/db-mcp-server.py"],
      "env": {"DB_URL": "postgresql://localhost/parts"},
      "enabled": true,
      "deferred": false
    }
  ]
}
```

Each server entry requires:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | string | | Unique identifier used for tool namespacing |
| `command` | string | | Executable to launch (e.g., `npx`, `python3`, `node`) |
| `args` | list | `[]` | Command-line arguments |
| `env` | dict | `{}` | Additional environment variables (merged into process env) |
| `enabled` | bool | `true` | Set to `false` to disable without removing the config |
| `deferred` | bool | `true` | When `true`, tool schemas are loaded lazily on first use instead of eagerly on connect. Faster startup for servers with many tools. |
| `transport` | string | `"stdio"` | Which transport to use: `"stdio"` (launch a local subprocess — the default), `"sse"`, or `"http"` (connect to a remote server by URL). URL transports use `url`/`headers`/TLS fields instead of `command`/`args`/`env` — see [Connecting by URL](#connecting-by-url-httpsse). |
| `timeout` | number | `600` | Per-server tool-call timeout in seconds (applies to `tools/call`). The connect/`initialize` and `tools/list` handshake uses a fixed 30s. |

### Connecting by URL (HTTP/SSE)

*Since v0.20.0-alpha.* Instead of launching a local subprocess, FreeCAD AI can connect to a **remote** MCP server over HTTP. Set `transport` to one of:

- **`"http"`** — the newer **Streamable HTTP** transport: a single endpoint where responses come back inline (as JSON or a `text/event-stream`), with an `Mcp-Session-Id` header returned at `initialize` and echoed on later requests. This is the current MCP standard — try it first.
- **`"sse"`** — the legacy **HTTP+SSE** transport: `GET` an SSE stream for server→client messages plus a `POST` message endpoint for client→server. Use it for older servers that don't speak Streamable HTTP.

URL-transport entries replace `command`/`args`/`env` with `url` and optional `headers` / TLS fields:

```json
{
  "mcp_servers": [
    {
      "name": "remote-tools",
      "transport": "http",
      "url": "https://mcp.example.com/mcp",
      "headers": {"Authorization": "Bearer YOUR_TOKEN"},
      "enabled": true,
      "deferred": true
    },
    {
      "name": "legacy-sse",
      "transport": "sse",
      "url": "https://mcp.example.com/sse",
      "headers": {"X-API-Key": "..."},
      "timeout": 120
    },
    {
      "name": "local-dev",
      "transport": "http",
      "url": "http://localhost:3000/mcp"
    }
  ]
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `url` | string | | Server endpoint. Required for `sse`/`http`. Must be `https://` — **except** plaintext `http://` is allowed only to loopback hosts (`127.0.0.1`, `localhost`, `::1`). |
| `headers` | dict | `{}` | Extra HTTP headers sent on every request — typically `Authorization` or API-key headers. |
| `ca_bundle` | string | | Path to a custom CA bundle (PEM) for verifying the server's certificate. Omit to use the system trust store. |
| `client_cert` | string | | Path to a client certificate (PEM) for **mutual TLS**. |
| `client_key` | string | | Path to the client certificate's private key, if kept separate from `client_cert`. |

**Security.** URLs are validated before connecting: non-`http(s)` schemes are rejected, and plaintext `http://` is refused for any non-loopback host — use `https://` for remote servers so tokens in `headers` are never sent in the clear. A custom TLS context is built only when you set `ca_bundle` and/or `client_cert`; otherwise the system CA store is used.

Like the rest of the MCP stack, these transports are **zero-dependency** — they are built on `urllib` from the stdlib. They are the client-side counterpart to the HTTP/SSE **server** transport (v0.17.0-alpha), which lets other MCP clients connect *to* FreeCAD AI (see [MCP Server](#mcp-server-exposing-freecad-tools) below).

### Tool Namespacing

MCP tools are registered into the main `ToolRegistry` with a **double-underscore** namespace prefix: `servername__toolname`. For example, if you connect a server named `filesystem` that exposes a tool called `read_file`, it becomes available as `filesystem__read_file`.

This namespacing is handled in `MCPManager.register_tools_into()`:

```python
namespaced = f"{server_name}__{tool_info.name}"
```

The LLM sees these as regular tools alongside the 56 built-in FreeCAD tools. From the agentic loop's perspective, MCP tools are indistinguishable from built-in tools -- they are all `ToolDefinition` objects with a handler function.

### Connection Lifecycle

- **Lazy connect**: MCP servers are **not** started when FreeCAD launches. They connect on the first Act-mode message, controlled by the `_mcp_connected` flag in `ChatDockWidget`. This avoids spawning subprocesses that may never be used.
- **Handshake**: Each client opens with an `initialize` request carrying `protocolVersion` and `clientInfo`, then a `notifications/initialized` notification, then `tools/list` to discover the available tools. The version the server answers with is remembered and sent as `MCP-Protocol-Version` on later HTTP requests. A server that has no `initialize` is handled by [era negotiation](#protocol-era-negotiation) instead.
- **Disconnect**: All MCP clients are disconnected when the chat dock widget is closed (`ChatDockWidget.closeEvent()`), which calls `MCPManager.disconnect_all()`.

### Protocol Era Negotiation

The client used to announce `2025-03-26` on every connection and never asked
whether the server spoke anything newer. A stateless `2026-07-28` server has no
`initialize` at all, so it could not be used. The client now works it out:

1. Open with `initialize`, announcing `2025-11-25` — the newest legacy revision
   this client understands.
2. If the server answers, stay in the legacy era. Nothing else changes.
3. **Only** if the server answers `-32601` (method not found), probe
   `server/discover`, intersect the `supportedVersions` it reports against the
   modern revisions this client speaks, and switch to the modern era.

Any other `initialize` error is raised, exactly as before. A rejected token or
an expired session is not an invitation to retry differently, and treating one
as an era mismatch would turn an auth failure into a confusing protocol error.

**Why legacy first.** Under `2025-03-26` a client must not send anything ahead
of the handshake, so probing `server/discover` first would be a spec violation.
It would also be a wasted round-trip on approximately every server in the wild,
since the modern era is new. Paying one extra request on the rare modern server
is the cheaper trade.

**What a legacy server sees.** Exactly the bytes it saw before, apart from the
requested version string. No `_meta`, no extra headers, no extra requests. (One
derived difference: a non-conformant server whose `initialize` result omits the
required `protocolVersion` field now falls back to `2025-11-25` rather than
`2025-03-26`, so the `MCP-Protocol-Version` header on later requests moves with
it.)

Once settled, the era is applied in exactly one place. `MCPClient._send` is the
single funnel every outgoing request passes through, and it calls:

```python
params, headers = self._era.decorate(method, params)
```

`LegacyEra` returns the params untouched and no headers. `ModernEra` adds the
`_meta` block and the mirrored `MCP-Protocol-Version`, `Mcp-Method` and — on
`tools/call` — `Mcp-Name` headers. No call site anywhere else knows which era is
in force. The header names live in `protocol.py` beside the `_meta` keys they
mirror, so the code that builds them and the code that validates them cannot
drift apart.

STDIO servers negotiate the same way — the era is a protocol decision, not a
transport one. What differs is only the header half: mirrored headers are an
HTTP routing concern, so `StdioClientTransport` accepts the `headers` argument
and ignores it. The `_meta` block still travels in the body, which is what
actually identifies the era to the server.

**Freshness hints.** A modern `tools/list` returns `ttlMs` and `cacheScope`,
which the client stores as `MCPClient.tools_cache_hints`. Nothing acts on them
yet — tools are listed once per connection and never re-listed. They are read by
key presence rather than truthiness, because `ttlMs: 0` is a real instruction
("do not cache") that a truthiness test would silently discard.

### Deferred Tool Loading

By default (`"deferred": true`), MCP clients store only tool **names and descriptions** from the initial `tools/list` response. Full input schemas (parameter definitions) are loaded lazily on demand:

- **On tool execution**: `ToolRegistry.execute()` calls `ToolDefinition.resolve_params()` before running the handler, which triggers `MCPClient.get_tool_schema()` if the schema hasn't been loaded yet.
- **On schema generation**: `to_openai_schema()`, `to_anthropic_schema()`, and `to_mcp_schema()` all call `resolve_params()` for each tool, loading any deferred schemas.
- **On tool search**: `ToolRegistry.search_tools()` and `MCPClient.search_tools()` resolve schemas only for matching tools.

Schemas are cached after the first load, so subsequent accesses are free. The raw tool list from the initial `tools/list` response is kept in memory, so resolving a deferred schema does **not** require a second server round-trip — it simply extracts the `inputSchema` from the cached response.

Set `"deferred": false` to eagerly load all schemas on connect (legacy behaviour). This is useful if you want all tool schemas available immediately for schema export or if the server has only a handful of tools.

### Tool Search

Both `MCPClient` and `MCPManager` expose a `search_tools(query)` method for keyword-based tool discovery:

```python
from freecad_ai.mcp.manager import get_mcp_manager

manager = get_mcp_manager()

# Search across all connected servers
results = manager.search_tools("file")
# Returns: {"filesystem": [MCPToolInfo("read_file", ...), MCPToolInfo("write_file", ...)]}

# Search on a single client
client = manager._clients["filesystem"]
matches = client.search_tools("read")
# Returns: [MCPToolInfo("read_file", "Read a file from disk")]
```

The `ToolRegistry` also has a `search_tools()` method that searches across all registered tools (built-in and MCP):

```python
registry.search_tools("file")  # Matches by name or description
```

Search is case-insensitive substring matching. Deferred schemas are resolved only for matching tools.

### How Tool Calls Work

1. The LLM returns a tool call for `filesystem__read_file` with arguments.
2. The agentic loop in `chat_widget.py` dispatches this to `ToolRegistry.execute()`.
3. The registry finds the `ToolDefinition` whose handler was created by `MCPManager`.
4. The handler calls `MCPClient.call_tool("read_file", arguments)`.
5. The client sends a `tools/call` JSON-RPC request to the subprocess.
6. The subprocess responds with the tool result.
7. The result is converted to a `ToolResult` and fed back to the LLM for the next turn.

### Schema Conversion

MCP tool schemas (JSON Schema) are converted to `ToolParam` objects by `_json_schema_to_tool_params()` in `manager.py`. This handles `type`, `description`, `required`, `enum`, `default`, and `items` fields. When deferred loading is enabled, this conversion happens lazily via `ToolDefinition.lazy_params` — a callable that is invoked on first access and then discarded.

## MCP Server (Exposing FreeCAD Tools)

FreeCAD AI can also act as an MCP server, exposing all 56 built-in tools to external clients such as Claude Code (`claude` CLI), Claude Desktop, Cursor, or any MCP-compatible application.

This is worth knowing about even if you already use the addon's own chat panel: driving FreeCAD from an agent you *already* use -- on its own subscription, a free tier or a local model -- means no provider API key and no per-token cost on top of it. See [Using FreeCAD AI from an external agent](#using-freecad-ai-from-an-external-agent) for the one-copy-paste setup. Thanks to @s-light for working out the recipes below ([#55](https://github.com/ghbalf/freecad-ai/issues/55)).

### Entry Points

Two entry points live in the repository root. They differ in **who owns the FreeCAD process**, which is the thing to pick on:

| | `mcp_server_http.py` | `mcp_server_entry.py` |
|---|---|---|
| Transport | HTTP + SSE | STDIO |
| FreeCAD process | **Already running, with your document open** -- you attach to it | Spawned by the client; lives and dies with the session |
| GUI | Yes -- watch the model change live in the viewport | No, headless |
| Good for | Interactive work on a real document | Batch/scripted runs, no display needed |

Both serve the same set of tools. `mcp_server_entry.py` additionally:

1. Handles the FreeCAD banner output redirection (see [FD 3 Workaround](#fd-3-workaround))
2. Imports FreeCAD and creates a default empty document
3. Creates a `ToolRegistry` with built-in tools (no MCP client tools, since it *is* the server)
4. Starts the `MCPServer` blocking loop

> **Gotcha, both modes:** Claude Code loads MCP tools **at session start**. A server registered mid-session will not surface its tools until you start a new `claude` session.

### HTTP/SSE Mode (watch FreeCAD update live)

Start FreeCAD with the script as an argument -- it launches normally, opens the GUI, and starts the server in a background thread:

```bash
# AppImage
/path/to/FreeCAD.AppImage /path/to/freecad-ai/mcp_server_http.py

# Flatpak
flatpak run org.freecad.FreeCAD \
  ~/.var/app/org.freecad.FreeCAD/data/FreeCAD/v1-1/Mod/freecad-ai/mcp_server_http.py
```

It prints its address once the listener is up:

```
MCP server running on http://127.0.0.1:3000/mcp
```

The listener serves **two transports on one port**, so a client can use
whichever it speaks:

| Endpoint | Transport | Use it when |
|---|---|---|
| `POST /mcp` | **Streamable HTTP** — the current MCP standard. Responses come back inline as JSON or `text/event-stream`; an `Mcp-Session-Id` header is issued at `initialize` and echoed afterwards. | Always, unless your client cannot. Added in v0.23.0-alpha ([#65](https://github.com/ghbalf/freecad-ai/issues/65)). |
| `GET /sse` + `POST /messages` | Legacy **HTTP+SSE** — an SSE stream for server→client plus a separate POST endpoint for client→server. | Older clients that predate Streamable HTTP. |

**From the toolbar.** The simplest route needs no path and no command line:
switch to the **FreeCAD AI** workbench and click **MCP Server** on the toolbar
(also in the FreeCAD AI menu). It starts the server in the running FreeCAD and
prints the URL to the Report view; click again to stop it. Host and port are
under **AI Settings → MCP Servers**.

The button reflects reality rather than its own state, so a server started by
either method below shows as already running and can be stopped from the same
button.

> **The MCP server is unauthenticated by default.** Anything that can reach
> the address it is bound to can run FreeCAD tools, including arbitrary
> Python. On the `127.0.0.1` default that means any process on your machine.

**Requiring a bearer token.** Set one under **AI Settings → MCP Servers →
Bearer token** (the **Generate** button makes a random one), or in the
environment as `MCP_AUTH_TOKEN`. Every request must then carry it:

```bash
claude mcp add --transport http freecad http://127.0.0.1:3000/mcp \
  -H "Authorization: Bearer <token>"
```

A missing *or* wrong token gets `401` plus a `WWW-Authenticate: Bearer`
challenge, so a client knows to present a credential and retry. `403` means
something else: the `Host` or `Origin` header was rejected outright, which no
credential will fix. The token must be ASCII, and a non-ASCII one stops the
server from starting rather than failing on every request. Set it *before*
binding anywhere other than loopback
([#59](https://github.com/ghbalf/freecad-ai/issues/59)).

**Token from a keyring or a file.** Like provider API keys, the token field
and `MCP_AUTH_TOKEN` accept `file:/path` (read the token from a file; `~` and
`$VARS` are expanded) and `cmd:command` (run a command and use what it
prints). With GNOME Keyring / KWallet via `secret-tool`:

```bash
# store it once (prompts for the value)
secret-tool store --label="FreeCAD AI MCP token" service freecad-ai-mcp
```

then set the field to `cmd:secret-tool lookup service freecad-ai-mcp`.
`pass show freecad-ai/mcp`, `op read op://…` or macOS
`security find-generic-password -w -s freecad-ai` work the same way. The
source is read when the server starts. If it fails, takes longer than 10
seconds or prints nothing, the server does not start and the Report view
says why; it never falls back to running without a token. A locked keyring
can hold FreeCAD at autostart until you answer its unlock prompt. This
keeps the token out of `config.json`; the agent you connect still stores
the copy you give it
([#141](https://github.com/ghbalf/freecad-ai/issues/141); agent-side
helpers: [#146](https://github.com/ghbalf/freecad-ai/issues/146)).

**Reachability from other machines** is a second, separate switch. By
default the server listens on `127.0.0.1` only, so another computer gets
"connection refused". It also answers only requests whose `Host` header it
recognises: loopback names plus the **Server host** address itself, plus
anything listed under **Allowed Host headers**. List the addresses and names
of the **FreeCAD machine** as agents dial it, separated by commas; the agent
machine's own address does nothing there. (Up to v0.36.0-alpha, a filled-in
list *replaced* loopback and the Server host instead of adding to them, so
list the Server host too on those versions.) A refused request logs one
Report-view line naming the `Host` that arrived and the list it was compared
with, and Settings marks entries that can never match, such as two addresses
joined by a dot instead of a comma (both after v0.36.0-alpha).

| Server host | Allowed Host headers | An agent on another machine … |
|---|---|---|
| empty (`127.0.0.1`) | empty | gets "connection refused" |
| the LAN IP, e.g. `192.168.1.50` | empty | works when it dials that IP; gets `403` when it dials a hostname |
| the LAN IP | the hostnames it dials | works with the IP and those names |
| `0.0.0.0` | empty | nothing: the server refuses to start and says why in the Report view |
| `0.0.0.0` | every IP and name agents dial | works with those; anything else gets `403` |

The same settings exist as `MCP_HOST` and `MCP_ALLOWED_HOSTS`. **When set
(and not empty), they replace the Server host and Allowed Host headers
fields at server start; the Settings dialog keeps showing the field values,
so the table above applies to the variables, not to what the dialog shows.**
`*` is refused
rather than honoured: without a token, that list is the only thing limiting
who can reach the server
([#60](https://github.com/ghbalf/freecad-ai/issues/60)). Set a token before
opening the server to a network, and allow the port through the FreeCAD
machine's firewall.

To check the connection from the agent's machine:

```bash
curl -i -X POST http://192.168.1.50:3000/mcp -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" -d '{"jsonrpc":"2.0","id":1,"method":"ping"}'
```

"Connection refused" means the server isn't listening on that address,
`403` that the `Host` header isn't allowed, `401` that the token is missing
or wrong, and `200` that the connection works.

Host, port, allowed hosts and the token are all read when the server starts,
so changing them does not reconfigure a server that is already running — stop
and restart it.

Set `MCP_HOST` / `MCP_PORT` to change the bind address or port if 3000 is taken. **They override the Server host and Server port fields in Settings, which keep showing their own values.** You can also start it inside an already-running FreeCAD from the Python console, which is handy when your document is already open:

```python
exec(open("/path/to/freecad-ai/mcp_server_http.py").read())
```

> **Don't guess at `/path/to/freecad-ai` -- ask the addon.** Paste this into FreeCAD's Python
> console (**View -> Panels -> Python console**) to print the directory the scripts live in:
>
> ```python
> import os, freecad_ai
> print(os.path.normpath(os.path.dirname(os.path.dirname(freecad_ai.__file__))))
> ```
> ```
> /home/you/.local/share/FreeCAD/v1-1/Mod/freecad-ai
> ```
>
> `freecad_ai.__file__` points at `.../freecad-ai/./freecad_ai/__init__.py`, so the addon
> directory is **two** levels up -- and `normpath` is what removes the stray `/./` that
> FreeCAD's addon loader leaves in the path. The result is the same value both the STDIO
> recipe below and the Claude Desktop JSON want.
>
> Better still, skip the path entirely and let the snippet locate itself:
>
> ```python
> import os, freecad_ai
> exec(open(os.path.join(os.path.dirname(os.path.dirname(freecad_ai.__file__)),
>                        "mcp_server_http.py")).read())
> ```
>
> That line is copy-pasteable on any install -- AppImage, Flatpak, or a git checkout
> symlinked into `Mod`. (Suggested by @s-light on
> [#55](https://github.com/ghbalf/freecad-ai/issues/55).)

Register it with Claude Code, then start a **new** session:

```bash
claude mcp add --transport http freecad http://127.0.0.1:3000/mcp
claude mcp list        # should show: freecad ... Connected
```

Add `-H "Authorization: Bearer <token>"` if you configured one. For a client
that only speaks the legacy transport, use
`--transport sse http://127.0.0.1:3000/sse` instead.

For Claude Desktop and other clients that take JSON:

```json
{
  "freecad": {
    "type": "remote",
    "url": "http://127.0.0.1:3000/mcp"
  }
}
```

**Flatpak note.** Flatpak's default `shared=network` permission puts the sandbox on the host network namespace, so `127.0.0.1:3000` is reachable from the host with no sandbox workarounds at all. (Reported by @s-light on a KDE/Wayland Flatpak build of FreeCAD 1.1.1; the maintainer tests on the AppImage, so the Flatpak invocation above is contributor-verified rather than maintainer-verified.)

### STDIO Mode (headless)

For Claude Code:

```bash
claude mcp add freecad -- bash -c \
  'exec 3>&1 1>&2 && /path/to/FreeCAD.AppImage -c /path/to/freecad-ai/mcp_server_entry.py'
```

The `bash -c` wrapper is required -- it redirects FreeCAD's C++ startup banner away from stdout so it cannot corrupt the JSON-RPC stream. See [FD 3 Workaround](#fd-3-workaround) for why.

Because this mode is headless, `list_documents` reports every document as unmodified: the dirty flag lives on the Gui document, which does not exist here. See [`list_documents`](Tool-Reference#list_documents).

### Claude Desktop Configuration

```json
{
  "mcpServers": {
    "freecad": {
      "command": "bash",
      "args": [
        "-c",
        "exec 3>&1 1>&2 && /path/to/FreeCAD.AppImage -c /path/to/freecad-ai/mcp_server_entry.py"
      ]
    }
  }
}
```

### FD 3 Workaround

FreeCAD's C++ runtime prints a banner to fd 1 (stdout) before any Python code runs. This contaminates the JSON-RPC stream. The solution uses a bash wrapper:

```bash
exec 3>&1 1>&2 && FreeCAD.AppImage -c mcp_server_entry.py
```

This saves the original stdout on fd 3 and redirects fd 1 to stderr. The Python entry point then detects fd 3 and restores it:

```python
_have_saved_fd = True
try:
    os.fstat(3)
except OSError:
    _have_saved_fd = False

if _have_saved_fd:
    os.dup2(3, 1)    # Restore real stdout from fd 3
    os.close(3)
```

If the script is invoked without the bash wrapper, it falls back to redirecting fd 1 to stderr and restoring from a saved copy after initialization.

### AppImage Environment Cleanup

FreeCAD's AppImage sets `PYTHONHOME` and prepends its internal bin directories to `PATH`. This breaks any subprocess that uses system Python (e.g., `npx` calling Node.js, or a Python-based MCP server):

```
ModuleNotFoundError: No module named 'encodings'
```

The `StdioClientTransport.start()` method strips these before spawning subprocesses:

```python
for key in ("PYTHONHOME", "PYTHONPATH"):
    env.pop(key, None)

path = env.get("PATH", "")
clean_parts = [p for p in path.split(os.pathsep)
               if ".mount_FreeCA" not in p]
if clean_parts:
    env["PATH"] = os.pathsep.join(clean_parts)
```

The `.mount_FreeCA` check catches the AppImage's FUSE mount directory (which is named something like `/tmp/.mount_FreeCAD_XXXX/usr/bin`).

### Supported MCP Methods

The server handles these JSON-RPC methods:

| Method | Description | Era |
|--------|-------------|-----|
| `initialize` | Returns protocol version, capabilities, and server info. Echoes the revision the client asked for when we speak it; `2025-03-26` when it names none, `2025-11-25` when it names one we do not | legacy only |
| `notifications/initialized` | Acknowledged silently (no response) | legacy only |
| `server/discover` | Returns the revisions served, capabilities, and server identity | both |
| `tools/list` | Returns all registered tools in MCP schema format, sorted by name | both |
| `tools/call` | Executes a tool by name with arguments, returns result | both |
| `ping` | Returns empty response (health check) | legacy only |

Unknown methods with an `id` get a `METHOD_NOT_FOUND` error. Unknown
notifications are silently ignored. In the modern (`2026-07-28`) era, an
unknown method also gets HTTP 404; the same error in the legacy era stays
HTTP 200 with the error in the response body. See [Protocol
revisions](#protocol-revisions) below.

### Tool Result Format

Tool results are returned as MCP content arrays:

```json
{
  "content": [
    {"type": "text", "text": "Created body 'EnclosureBase'"}
  ],
  "isError": false
}
```

If the tool has structured data in `ToolResult.data`, it is appended as a second text content block.

### One Call at a Time

FreeCAD changes its documents only on its main thread, so the server runs tool calls one at a time there. Calls that overlap queue up, and each waits for its own result.

- A call that waits more than **30 s** for the main thread is answered at once with an error and is **not run later**. The error names the call that is still running, e.g. `FreeCAD is still running 'execute_code' (started 95 s ago); this call ('list_documents') was not run. Try again when it has finished.` If no call is running, the main thread is busy with something else, such as a dialog open in the FreeCAD window.
- A call that has started runs to the end, however long it takes. If the client gives up waiting (its own timeout), the call still finishes and its changes stay in the document. Reconnect, check the document, and don't simply repeat the call.
- A client hanging up no longer ends FreeCAD. Before the fix, the reply written to the closed connection killed FreeCAD with unsaved documents.

The busy answer and the hang-up fix arrived in v0.36.0-alpha.

## Using FreeCAD AI from an external agent

You can drive FreeCAD from an agent you already run in a terminal or
editor: Claude Code, Gemini CLI, Qwen Code, Codex, Cursor, Cline, or
anything else that speaks MCP. The agent signs in and bills through its
own vendor -- a subscription, a free tier, or your own GPU -- entirely
outside this add-on. FreeCAD AI never sees or stores the agent's
credentials; it only runs the MCP server the agent connects to.

Every client that connects receives FreeCAD tool guidance in the MCP
`initialize` result: the same tool-strategy rules the built-in chat gives
its model (which tool for what, keep the parametric history, first-class
tools before `execute_code`, `create_body` before sketch workflows). So an
external agent is as good at FreeCAD as our own chat, without you pasting
a prompt.

### 1. Start the server

Click the MCP server button on the FreeCAD AI toolbar, or tick
**AI Settings → MCP Servers → Built-in MCP Server → Start the MCP server
when FreeCAD starts** so it is up before the agent starts. The option is
off by default. A failed start (port taken, a bearer token with non-ASCII
characters) is one warning line in the Report view, never a dialog, and
the toolbar button always shows whether the server is really running.

### 2. Copy the connection from Settings

**AI Settings → MCP Servers → Connect an external agent** shows, each with
a Copy button:

- the endpoint URL, `http://HOST:PORT/mcp`
- the header line `Authorization: Bearer <token>`, only when a bearer
  token is set
- a generic JSON config block (`mcpServers` → `freecad`) for clients
  configured by file
- a dropdown with a ready-made command for one agent at a time

The values follow the host, port, allowed-hosts and token fields above as
you edit them. With **Server host** `0.0.0.0` (or `::`), the URL uses the
first **Allowed Host headers** entry that isn't a loopback name, the address
agents on other machines dial; with only loopback names or none, it shows
`127.0.0.1` (after v0.36.0-alpha; v0.36.0-alpha and earlier always
show `127.0.0.1` for `0.0.0.0`).

**The box reads only the Settings fields. If `MCP_HOST`, `MCP_PORT`,
`MCP_ALLOWED_HOSTS` or `MCP_AUTH_TOKEN` is set in the environment FreeCAD
was started from, the server uses that value instead of the field, and the
URL, header and commands in the box can be wrong for the running server.
Build the URL from the variables in that case.**

A `cmd:`/`file:` token shows as `<token from cmd:>` (or `file:`); it is read
only when you press a Copy button whose text contains it, so the clipboard
gets the real token while the dialog never displays it.
They apply the next time the server starts; saving does not reconfigure a
server that is already running.

With a `cmd:`/`file:` token, the Claude Code command does not contain the
token at all (#146). It stores `Authorization: Bearer ${FREECAD_MCP_TOKEN}`,
which Claude Code fills in from the environment each time it connects, so
`~/.claude.json` holds no plain-text copy. A **Launch** row appears below the
command with a line that sets the variable from your source when you start
the agent, for example:

```sh
FREECAD_MCP_TOKEN="$(secret-tool lookup service freecad-ai-mcp)" claude
```

Use it in a POSIX shell such as bash or zsh, as an alias, a function or a
wrapper script (tested on Linux only). Only the agent and what it starts see
the variable, but that includes the shell commands the agent runs for you, so the model could read the token
if it went looking. Without the variable, Claude Code warns "Missing
environment variables" and the server refuses the connection. Gemini CLI and
Qwen Code document variable expansion only for local servers, so for them the
box keeps the literal token and says their config will contain it in plain
text. On Windows there is no launch line; set the variable before starting
the agent (untested). An unedited Claude Code entry from an older version is
updated automatically; if you edited yours, "Reset to defaults" brings the
new form.

| Agent | Command (as shown with a token set) | Tested |
|---|---|---|
| Claude Code | `claude mcp add --transport http freecad <url> -H 'Authorization: Bearer <token>'` | Yes, by the maintainer |
| Gemini CLI | `gemini mcp add --transport http --header 'Authorization: Bearer <token>' freecad <url>` | No, from [its docs](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md) |
| Qwen Code | `qwen mcp add --transport http freecad <url> --header 'Authorization: Bearer <token>'` | No, from [its docs](https://github.com/QwenLM/qwen-code/blob/main/docs/users/features/mcp.md) |
| Anything else | the URL, header or JSON block above, in that tool's own MCP settings | -- |

Codex is not in the dropdown: `codex mcp add` has no header option and
takes a bearer token only as the name of an environment variable. Add the
server to `~/.codex/config.toml` instead (from Codex's config schema, not
tested by the maintainer):

```toml
[mcp_servers.freecad]
url = "http://127.0.0.1:3000/mcp"
bearer_token_env_var = "FREECAD_MCP_TOKEN"
```

and start Codex from a shell where `FREECAD_MCP_TOKEN` holds the token
(`export FREECAD_MCP_TOKEN=…`, or read it from your keyring, e.g.
`export FREECAD_MCP_TOKEN=$(secret-tool lookup service freecad-ai-mcp)`).
This is the way Codex prefers: it refuses a literal `bearer_token` in
`config.toml`. If you accept the token sitting in that file in plain text,
a static header works too:

```toml
[mcp_servers.freecad]
url = "http://127.0.0.1:3000/mcp"
http_headers = { "Authorization" = "Bearer <token>" }
```

Without a token on a loopback-only server, the `url` line is all you need.

> **Gotcha:** most agents load MCP tools at session start. Register the
> server, then start a new agent session.

### 3. Fixing or adding an agent command

The dropdown entries live in your `config.json`, under
`mcp_agent_recipes`, not in the add-on. They are added to an existing
`config.json` once (on a fresh install, at the first Settings save), and a
release never overwrites them, so when an agent CLI changes its syntax you
can fix the entry yourself. **Edit the file while FreeCAD is closed:**
FreeCAD keeps the config in memory and writes its own copy back on the
next save, which would undo an edit made while it runs. Each entry has:

```json
{
  "name": "Claude Code",
  "template": "claude mcp add --transport http freecad {url}{header_args}",
  "header_arg": " -H {header}",
  "docs_url": "https://code.claude.com/docs/en/mcp",
  "tested": true
}
```

`{url}` and `{header_args}` are the only placeholders in `template`, and
`{header}` the only one in `header_arg`; the header is shell-quoted for
you. An entry with a missing field or an unknown placeholder is skipped
with a Report-view warning, and left as-is in the file. An empty list
stays empty.

**Reset to defaults** (next to the dropdown) restores the shipped entries.
It first writes your current list to
`mcp_agent_recipes.<YYYYMMDD-HHMMSS>.json` in the config directory and
names that file; if the backup can't be written, nothing changes. Nothing
is written when the list already equals the defaults. The reset is saved
when you press OK in the dialog. The CHANGELOG says when a default command
changes, so you know to click Reset.

### Check your agent vendor's terms

Using an agent's subscription with a local MCP server is a matter between
you and that vendor. Read their terms -- for example, Anthropic's
[legal and compliance page](https://code.claude.com/docs/en/legal-and-compliance)
for Claude subscriptions.

## Protocol Details

### Protocol revisions

The server speaks two eras from one endpoint:

| Revision | Era | How a client addresses it |
|---|---|---|
| `2026-07-28` | modern | `params._meta["io.modelcontextprotocol/protocolVersion"]` on every request, mirrored in the `MCP-Protocol-Version` header |
| `2025-11-25`, `2025-06-18`, `2025-03-26` | legacy | the `initialize` handshake |

A request with no `_meta` is served the legacy way, so existing
configurations need no change. Modern clients start with `server/discover`,
which reports the revisions we serve, our capabilities and our identity —
there is no handshake in that era to learn it from.

The table above describes the **server**. Our own client speaks both eras too,
and picks one per connection — see [Protocol Era Negotiation](#protocol-era-negotiation).
Note the asymmetry: the server decides per *request*, by whether `_meta` carries
the modern keys, while the client decides once per *connection*. The server has
to, because a stateless era has no connection to hang the decision on.

Modern requests mirror `method` into `Mcp-Method`, and `params.name` into
`Mcp-Name` on `tools/call`. The server rejects a request whose headers
disagree with its body with `-32020` and HTTP 400: the headers exist so
something in front of the server can route on them, which only holds while
the two agree. An unknown method in the modern era is HTTP 404; in the
legacy era it stays HTTP 200 with the error in the body.

### JSON-RPC 2.0 Message Types

All messages follow JSON-RPC 2.0 over newline-delimited JSON (one message per line, no framing headers).

**Request** (has `id`, expects response):
```json
{"jsonrpc": "2.0", "method": "tools/call", "params": {"name": "create_body", "arguments": {"name": "Box"}}, "id": 1}
```

**Response** (matches request `id`):
```json
{"jsonrpc": "2.0", "id": 1, "result": {"content": [{"type": "text", "text": "Created body 'Box'"}], "isError": false}}
```

**Notification** (no `id`, no response):
```json
{"jsonrpc": "2.0", "method": "notifications/initialized"}
```

**Error response**:
```json
{"jsonrpc": "2.0", "id": 1, "error": {"code": -32601, "message": "Method not found: unknown/method"}}
```

### Error Codes

Standard JSON-RPC 2.0 error codes defined in `protocol.py`:

| Code | Name | Meaning |
|------|------|---------|
| -32700 | `PARSE_ERROR` | Invalid JSON |
| -32600 | `INVALID_REQUEST` | Not a valid JSON-RPC request |
| -32601 | `METHOD_NOT_FOUND` | Unknown method |
| -32602 | `INVALID_PARAMS` | Invalid method parameters |
| -32603 | `INTERNAL_ERROR` | Internal server error |
| -32020 | `HEADER_MISMATCH` | A modern request's `Mcp-Method`/`Mcp-Name` header disagrees with its body |
| -32021 | `MISSING_REQUIRED_CLIENT_CAPABILITY` | Defined for the modern era; never raised today (we require no client capability) |
| -32022 | `UNSUPPORTED_PROTOCOL_VERSION` | The requested revision is not one this server serves |

### Transport Internals

The `StdioClientTransport` manages a subprocess with:

- **Threaded reader**: a background daemon thread reads stdout line-by-line and matches responses to pending requests by `id`.
- **Synchronous send**: `send_request()` blocks the calling thread (with configurable timeout, default 30s) until the matching response arrives.
- **Graceful shutdown**: `stop()` terminates the subprocess, waits 5 seconds, then kills if needed. All pending requests receive an `INTERNAL_ERROR` response.
- **Monotonic IDs**: request IDs are sequential integers starting from 1.

## Singleton Pattern

The `MCPManager` follows the singleton pattern:

```python
from freecad_ai.mcp.manager import get_mcp_manager

manager = get_mcp_manager()        # Get or create the global instance
manager.connect_all(server_configs) # Connect to configured servers
manager.register_tools_into(registry) # Register MCP tools
manager.disconnect_all()            # Clean up on exit
```

The registry factory in `tools/setup.py` integrates MCP automatically:

```python
def create_default_registry(include_mcp: bool = True) -> ToolRegistry:
    registry = ToolRegistry()
    for tool in ALL_TOOLS:
        registry.register(tool)

    if include_mcp:
        manager = get_mcp_manager()
        manager.register_tools_into(registry)

    return registry
```

When the MCP server entry point creates its registry, it passes `include_mcp=False` to avoid circular connections.
