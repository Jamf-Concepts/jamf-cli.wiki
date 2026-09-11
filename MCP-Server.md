# MCP Server

> **Added in v1.20.0.**

`jamf-cli mcp serve` exposes the entire CLI command tree to any [Model Context Protocol](https://modelcontextprotocol.io) (MCP) client: Claude Desktop, Cursor, IDE assistants, and custom agents. Instead of hand-mapping a tree of 1,700+ commands to as many typed tools, the server ships **two generic tools** and lets the connecting model compose CLI invocations from the live command catalog.

This is the protocol-level counterpart to the [[Claude Code Skills]] plugin: the skills plugin is the curated, opinionated agent experience for Claude Code; `mcp serve` is the open transport that lets *any* MCP-capable client drive jamf-cli.

## Requirements

- jamf-cli **v1.20.0+** installed and on your `PATH`
- At least one profile configured (see [[Setup Guide]])
- An MCP-capable **stdio** client (Claude Desktop, Cursor, OpenAI Codex CLI, etc.). ChatGPT is not a direct fit (see [ChatGPT (not a direct fit)](#chatgpt-not-a-direct-fit) below).

## How It Works

The server speaks JSON-RPC over stdio and registers two tools:

| Tool | What it does |
|---|---|
| `list_commands` | Returns the full command catalog as JSON. The model calls this first to discover what it can run. It shells out to `jamf-cli commands -o json` on the same binary, so the client sees the **entire** catalog record, every field listed below. Takes no arguments. |
| `run_command` | Executes any jamf-cli command. The model passes the command and flags as an `args` array, e.g. `["pro","computers","list"]` or `["pro","classic-policies","get","--name","My Policy"]`. Output defaults to JSON. |

Each `run_command` call **re-invokes the same binary as a child process**. Auth, output formatting, gateway routing, and version checks all run in the child's normal startup path. There is no duplicated logic and no shared command state between calls.

### What the catalog tells the model

Because `list_commands` is `commands -o json` verbatim, an agent can answer several questions *before* running anything:

| Field | What an agent can do with it |
|---|---|
| `command`, `description`, `flags`, `aliases` | Compose a valid invocation |
| `product`, `group` | Scope a search to one product |
| `destructive` | Know in advance that `--yes` will be required, instead of discovering it via a runtime failure |
| `api` | Know which API serves the command: `pro`, `pro-classic`, `platform-gateway`, or `radar`. It matters most under `security`, where the last two sit side by side and take **different credentials** |
| `gateway`, `gatewayBasis`, `gatewayDetail` | Know whether the command is **refused** on the profile the server was launched with. `"gateway": "unserved"` means a platform gateway credential cannot reach it and the CLI refuses it before sending (exit 8); `gatewayBasis` and `gatewayDetail` carry the evidence |
| `privileges` | The Jamf Pro API-role privileges a Pro command needs, or the capability permissions for a Platform command |
| `gatewayPrivileges` | The Jamf Account capability permissions the gateway requires for a Pro or Classic endpoint; a different vocabulary from `privileges`, not a translation of it |
| `gatewayPermissions` | The same requirement in the words Jamf Account's picker prints, e.g. `Inventory > Device groups: Read (device-groups:read)`; the only actionable form, since the picker shows no slugs. Present for Platform commands too, whose own `privileges` are already capability slugs |
| `scopes` | The Jamf Platform API **scope levels** the published spec declares for a Platform command — `environment`, `tenant`, or both. This is the one requirement a 403 cannot teach: the gateway's refusal names a capability permission and says nothing about the level, so a correctly-granted credential at the wrong level gets sent to Jamf Account to tick a box that changes nothing. Reported, never enforced — the gateway does not follow the specs everywhere |

Every one of those is **positive-only**: an absent field means "nothing recorded", never "known not to apply". An absent `gateway` is not a promise the endpoint is served, and an absent `privileges` is not a claim that none are needed. So an agent should treat the fields as a way to *avoid* a doomed call, not as a substitute for reading the error when one comes back.

A refusal is also explained in the command's own `--help` and in the runtime error. Where a replacement command ships, all three name it, and the catalog carries it as `gatewaySuccessor` — read from one curated table so the three cannot disagree. **No row carries it in v1.29.0**: every refused command the binary ships was checked and none has a replacement on the gateway, so the runtime message points at an instance profile instead. An agent should read the refusal message rather than treat an absent `gatewaySuccessor` as meaning anything.

## Security Model

- **Credentials never cross the protocol.** The server captures the profile it was launched with (`-p/--profile` or `JAMF_PROFILE`) and injects it into every child invocation. The connecting model only sees command output, never tokens or secrets.
- **The server is pinned to its launch profile (hardened in v1.21.0).** `run_command` rejects five model-supplied flags in `args` rather than forwarding them to the child: `--profile`/`-p` (and with it any clustered short token carrying `p`, such as `-pProd` or `-np Prod`), `--url`, `--token-file`, `--tenant-id`, and `--out-file`. The first four would redirect the child to a different instance or swap its credentials; `--out-file` would write command output to an arbitrary host path. A rejected call fails with an explicit error naming the disallowed flag. The list is exactly those five — it is not a category rule, so treat the credential layer, not this list, as the security boundary (see [Is there a read-only mode?](#is-there-a-read-only-mode) below).
- **Children run with `--no-input`.** Commands that would prompt (`setup`, unconfirmed destructive operations) fail fast instead of hanging. Any model-supplied `--no-input` override in `args` is stripped and re-enforced server-side.
- **Destructive commands require explicit `--yes`.** The model must pass `--yes` in the args array to confirm a `delete` or other destructive operation, or it will refuse to run. Since v1.22.0, `list_commands` marks each destructive command with `"destructive": true` in the catalog, so the model can tell in advance which commands will need `--yes` instead of discovering it via a runtime failure.

> **Note:** because the server runs against a single profile, scope what the connecting client can touch by pointing it at a profile with limited API privileges.

## Is there a read-only mode?

There is **no dedicated read-only flag** on `mcp serve`. The server exposes the whole command tree, and the built-in guardrails only gate *destructive* operations (`delete`, `erase`, etc.) behind an explicit `--yes`. Non-destructive mutations like `create`, `update`, and `apply` are not blocked by the server itself.

For a read-only session, enforce it at the **credential layer**, which is the real security boundary: point the server at a profile whose Jamf API role / account has read-only privileges. The MCP server inherits the permissions of the profile it was launched with, so a read-only role means every `run_command`, however the model composes it, can only read. Jamf Pro enforces that server-side, so it holds whatever the client or the tool does, which no CLI-side allowlist can match.

```bash
# Launch the server against a profile backed by a read-only API role
jamf-cli -p my-readonly-profile mcp serve
```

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

### OpenAI Codex CLI

Codex CLI is a stdio MCP client, so it drives `jamf-cli mcp serve` the same way Claude Desktop does. Add a server block to `~/.codex/config.toml`:

```toml
[mcp_servers.jamf-cli]
command = "jamf-cli"
args = ["-p", "my-profile", "mcp", "serve"]
```

Or register it from the terminal (Codex writes the same config entry for you):

```bash
codex mcp add jamf-cli -- jamf-cli -p my-profile mcp serve
```

The tokens after `--` are the launch command exactly as you'd type it. Start Codex and it will discover the `list_commands` and `run_command` tools. (Codex distinguishes stdio servers, configured with `command`/`args` as above, from remote `streamable_http` servers configured with a `url`; jamf-cli is a stdio server.)

### Other MCP clients

Any client that supports stdio MCP servers works the same way. Configure it to run:

```bash
jamf-cli -p my-profile mcp serve
```

The `-p/--profile` flag (or the `JAMF_PROFILE` environment variable) selects the instance. If you omit it, the server uses the default profile resolution from [[Configuration & Profiles]].

### ChatGPT (not a direct fit)

ChatGPT's [Developer mode](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt) (available on Pro, Plus, Business, Enterprise, and Education accounts on the web) can use custom MCP servers, but only **remote** ones: the server must be reachable over **HTTPS** using the **Streamable HTTP or SSE** transport. `jamf-cli mcp serve` speaks **stdio only**, so ChatGPT cannot launch or connect to it directly the way Claude Desktop, Cursor, or Codex CLI can.

To use it with ChatGPT you'd have to put a stdio-to-HTTP bridge (e.g. [`mcp-proxy`](https://github.com/sparfenyuk/mcp-proxy)) in front of `mcp serve` and expose that HTTPS endpoint publicly (via a tunnel such as ngrok or Cloudflare Tunnel). **This is not recommended:** it publishes a server holding live Jamf credentials to the public internet, and ChatGPT Developer mode itself warns that write actions "can inadvertently destroy, alter, or share data." If you pursue it anyway, at minimum put the bridge behind authentication and point `mcp serve` at a **read-only** profile (see [Is there a read-only mode?](#is-there-a-read-only-mode) above). For an interactive assistant, a local stdio client (Claude Desktop, Cursor, or Codex CLI) is the safer and simpler path.

## Example Session

Once connected, the client typically:

1. Calls `list_commands` to discover the catalog
2. Calls `run_command` with `["pro","computers","list"]` to list computers
3. Calls `run_command` with `["pro","classic-policies","get","--name","My Policy"]` to fetch a policy by name
4. For a destructive change, calls `run_command` with `["pro","buildings","delete","--name","HQ","--yes"]`

Output is returned as text (JSON by default). A non-zero exit is reported back to the model as an error result with the captured output, so the model can see and react to failures.

When the server is launched against a **platform gateway** profile, a Jamf Pro or Classic command outside the gateway's published API is refused before it is sent, with exit code 8 and a message explaining why (see [[Error Handling & Exit Codes#Refused by Policy (exit 8)]]). The refusal reaches everyday device actions, not only niche endpoints, so a model driving MDM commands over MCP wants either an instance profile or a `list_commands` check on the `gateway` field first:

```
list_commands  →  select rows where gateway == "unserved"  →  don't call those
```

## Troubleshooting

**Client can't find the server.** Make sure `jamf-cli` is on the `PATH` of the environment the client launches from. Use an absolute path in `command` if needed (e.g. `/opt/homebrew/bin/jamf-cli`).

**Commands fail with an auth error.** The profile passed in `args` must exist and be valid. Test it in your terminal first: `jamf-cli -p my-profile pro computers list`.

**A command "refuses to run".** Destructive commands need an explicit `--yes` in the args array. Setup commands cannot run over MCP, since they require interactive prompts by design (see the [Credential Input Policy](https://github.com/Jamf-Concepts/jamf-cli)).

**Model passes a command as one string.** Each command and flag must be a separate array element: `["pro","computers","list"]`, not `["pro computers list"]`.

**A result that will not parse as JSON, with a `warning:` line at the top.** `run_command` returns the child's **combined** stdout and stderr, so anything the CLI writes to stderr is prepended to the output the model gets. The common cause since v1.29.0 is a retired `pro` resource name: 103 of them were renamed, 100 still run, and each prints one line on stderr first.

```
warning: `icons` is a deprecated name for `icon` and stops working after 2027-03-09. Use `pro icon`.
{
  "id": 1,
  ...
}
```

Neither `--quiet` nor `--no-hints` suppresses it — the deadline is the point — so the fix is to use the current name. `list_commands` is the authoritative spelling for every resource, which is one more reason for the model to call it before composing anything. Full tables: [[Pro Command Renames]].

**A command fails with `"exitCodeName": "unsupported"` (exit 8).** The command is refused by policy: the launch profile's credentials cannot reach the API that serves it. Either point the server at a profile that can (an instance profile for Jamf Pro and Classic endpoints outside the gateway's published API; a platform profile for Platform API commands), or have the model skip those commands using the `gateway` and `api` fields from `list_commands`.

## See Also

- [[Claude Code Skills]]: the curated Claude Code agent experience
- [[Configuration & Profiles]]: profile and auth setup
- [[CLI Patterns]]: apply, scaffold, name lookup, destructive ops
- `jamf-cli agent-context`: a static operating guide covering the same auth/output/exit-code/destructive/MCP ground for any agent driving the CLI directly, not only over MCP; see [[CLI Patterns#Agent operating guide (v1.22.0+)]]
