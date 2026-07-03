# MCP Server

> **Added in v1.20.0.**

`jamf-cli mcp serve` exposes the entire CLI command tree to any [Model Context Protocol](https://modelcontextprotocol.io) (MCP) client — Claude Desktop, Cursor, IDE assistants, and custom agents. Instead of hand-mapping 200+ commands to 200+ typed tools, the server ships **two generic tools** and lets the connecting model compose CLI invocations from the live command catalog.

This is the protocol-level counterpart to the [[Claude Code Skills]] plugin: the skills plugin is the curated, opinionated agent experience for Claude Code; `mcp serve` is the open transport that lets *any* MCP-capable client drive jamf-cli.

## Requirements

- jamf-cli **v1.20.0+** installed and on your `PATH`
- At least one profile configured (see [[Setup Guide]])
- An MCP-capable client (Claude Desktop, Cursor, etc.)

## How It Works

The server speaks JSON-RPC over stdio and registers two tools:

| Tool | What it does |
|---|---|
| `list_commands` | Returns the full command catalog (names, descriptions, flags, and — since v1.22.0 — `destructive`/`privileges` markers) as JSON. The model calls this first to discover what it can run. Equivalent to `jamf-cli commands -o json`. |
| `run_command` | Executes any jamf-cli command. The model passes the command and flags as an `args` array, e.g. `["pro","computers","list"]` or `["pro","policies","get","--name","My Policy"]`. Output defaults to JSON. |

Each `run_command` call **re-invokes the same binary as a child process**. Auth, output formatting, gateway routing, and version checks all run in the child's normal startup path — there is no duplicated logic and no shared command state between calls.

## Security Model

- **Credentials never cross the protocol.** The server captures the profile it was launched with (`-p/--profile` or `JAMF_PROFILE`) and injects it into every child invocation. The connecting model only sees command output, never tokens or secrets.
- **The server is pinned to its launch profile (hardened in v1.21.0).** `run_command` rejects any model-supplied instance/credential/output-destination flag in `args` — `--profile`/`-p` (including clustered short forms like `-pProd`), `--url`, `--token-file`, `--tenant-id`, and `--out-file` — rather than forwarding it to the child. A rejected call fails with an explicit error naming the disallowed flag, instead of silently redirecting the child to a different tenant or credential.
- **Children run with `--no-input`.** Commands that would prompt — `setup`, unconfirmed destructive operations — fail fast instead of hanging. Any model-supplied `--no-input` override in `args` is stripped and re-enforced server-side.
- **Destructive commands require explicit `--yes`.** The model must pass `--yes` in the args array to confirm a `delete` or other destructive operation, or it will refuse to run. Since v1.22.0, `list_commands` marks each destructive command with `"destructive": true` in the catalog, so the model can tell in advance which commands will need `--yes` instead of discovering it via a runtime failure.

> **Note:** because the server runs against a single profile, scope what the connecting client can touch by pointing it at a profile with appropriately limited API privileges.

## Configuration

### Claude Desktop

Add jamf-cli to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "jamf-cli": {
      "command": "jamf-cli",
      "args": ["-p", "my-profile", "mcp", "serve"]
    }
  }
}
```

Replace `my-profile` with the profile name you want the client to target. Restart the client to pick up the new server.

### Other MCP clients

Any client that supports stdio MCP servers works the same way — configure it to run:

```bash
jamf-cli -p my-profile mcp serve
```

The `-p/--profile` flag (or the `JAMF_PROFILE` environment variable) selects the instance. If you omit it, the server uses the default profile resolution from [[Configuration & Profiles]].

## Example Session

Once connected, the client typically:

1. Calls `list_commands` to discover the catalog
2. Calls `run_command` with `["pro","computers","list"]` to list computers
3. Calls `run_command` with `["pro","policies","get","--name","My Policy"]` to fetch a policy by name
4. For a destructive change, calls `run_command` with `["pro","buildings","delete","--name","HQ","--yes"]`

Output is returned as text (JSON by default). A non-zero exit is reported back to the model as an error result with the captured output, so the model can see and react to failures.

## Troubleshooting

**Client can't find the server** — Make sure `jamf-cli` is on the `PATH` of the environment the client launches from. Use an absolute path in `command` if needed (e.g. `/opt/homebrew/bin/jamf-cli`).

**Commands fail with an auth error** — The profile passed in `args` must exist and be valid. Test it in your terminal first: `jamf-cli -p my-profile pro computers list`.

**A command "refuses to run"** — Destructive commands need an explicit `--yes` in the args array. Setup commands cannot run over MCP (they require interactive prompts by design — see the [Credential Input Policy](https://github.com/Jamf-Concepts/jamf-cli)).

**Model passes a command as one string** — Each command and flag must be a separate array element: `["pro","computers","list"]`, not `["pro computers list"]`.

## See Also

- [[Claude Code Skills]] — the curated Claude Code agent experience
- [[Configuration & Profiles]] — profile and auth setup
- [[CLI Patterns]] — apply, scaffold, name lookup, destructive ops
- `jamf-cli agent-context` — a static operating guide covering the same auth/output/exit-code/destructive/MCP ground for any agent driving the CLI directly (not just over MCP); see [[CLI Patterns#Agent operating guide (v1.22.0+)]]
