# Configuration & Profiles

## Config File

The config file is YAML and lives at an XDG-compliant path (see [[Setup Guide#Config File Location]]). Full annotated example:

```yaml
# The profile to use when --profile / JAMF_PROFILE is not set
default-profile: platform

# Default output format when --output is not set (table, json, csv, yaml, plain).
# Omit this key to let the format auto-resolve by destination (since v1.19.0):
# table when stdout is a terminal, json when piped/redirected.
default-output: table

# Gates the once-a-day "a newer jamf-cli is available" notice (since v1.26.0).
# Omit the key to leave it enabled; set false to silence it for every
# invocation — e.g. on a fleet that upgrades via a deployed package.
update-check: true

profiles:
  # Platform gateway profile (recommended — enables Pro API + Platform API commands)
  platform:
    url: https://us.apigw.jamf.com
    auth-method: platform
    tenant-id: your-tenant-id
    client-id: abc123
    client-secret: keychain:jamf-cli/platform/client-secret
    destructive-cooldown: 30s                      # optional: delay between destructive ops (default: 10s)

  # Jamf Pro direct profiles (product defaults to "pro" when omitted)
  prod:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: abc123
    client-secret: env:JAMF_PROD_SECRET           # resolved from environment

  staging:
    url: https://jamf-staging.company.com
    auth-method: token
    token: env:JAMF_STAGING_TOKEN

  secure:
    url: https://jamf-secure.company.com
    auth-method: oauth2
    client-id: def456
    client-secret: keychain:jamf-cli/secure/client-secret  # resolved from macOS Keychain

  # Jamf Protect profiles require product: protect
  protect:
    product: protect
    url: https://tenant.protect.jamfcloud.com
    auth-method: oauth2
    client-id: ghi789
    client-secret: keychain:jamf-cli/protect/client-secret

  protect-staging:
    product: protect
    url: https://tenant-staging.protect.jamfcloud.com
    auth-method: oauth2
    client-id: env:PROTECT_STAGING_CID
    client-secret: env:PROTECT_STAGING_SECRET

  # Jamf School profiles require product: school
  school:
    product: school
    url: https://tenant.jamfschool.com
    auth-method: apikey
    network-id: keychain:jamf-cli/school/network-id
    api-key: keychain:jamf-cli/school/api-key
    # Optional: Platform API access (blueprints, DDM reports)
    platform-url: https://eu.apigw.jamf.com
    client-id: keychain:jamf-cli/school/client-id
    client-secret: keychain:jamf-cli/school/client-secret
    tenant-id: your-tenant-id

  # Jamf Security Cloud profiles require product: security
  # Each API (Risk, Device Lifecycle, SSE) has its own credential pair;
  # configure only the ones you have — omit the rest.
  security:
    product: security
    auth-method: security
    risk-client-id: keychain:jamf-cli/security/risk-client-id
    risk-client-secret: keychain:jamf-cli/security/risk-client-secret
    lifecycle-client-id: keychain:jamf-cli/security/lifecycle-client-id
    lifecycle-client-secret: keychain:jamf-cli/security/lifecycle-client-secret
    sse-client-id: keychain:jamf-cli/security/sse-client-id
    sse-client-secret: keychain:jamf-cli/security/sse-client-secret
```

> **Note:** The `product` field determines which API the profile connects to. Omit it (or set `product: pro`) for Jamf Pro. Set `product: protect` for Jamf Protect. Set `product: school` for Jamf School. Set `product: security` for Jamf Security Cloud. The CLI uses this field to select the correct auth flow and client. Platform gateway profiles (`auth-method: platform`) enable both Pro API and Platform API commands on a single profile. School profiles with `platform-url` configured also gain access to Platform API commands (blueprints, DDM reports).

## Authentication Methods

### Jamf Pro Authentication

#### `platform` — Platform Gateway (recommended for Jamf Cloud)

Uses OAuth2 client credentials against the Jamf Platform Gateway (e.g., `https://us.apigw.jamf.com/auth/token`). All Pro API traffic is routed through the gateway, and Platform API commands (blueprints, compliance-benchmarks, platform-devices, platform-device-groups, ddm-reports) are unlocked. Requires a `tenant-id` for URL path rewriting.

> **Note:** The Platform API is currently in **beta**. See the [Platform API documentation](https://developer.jamf.com/platform-api/reference/getting-started-with-platform-api) for details.

Required fields: `client-id`, `client-secret`, `tenant-id`

```bash
jamf-cli platform setup
# Guided wizard: region, tenant ID, client credentials
```

Or add a profile manually:

```bash
jamf-cli config add-profile platform \
  --url https://us.apigw.jamf.com \
  --auth-method platform \
  --tenant-id your-tenant-id
# You'll be prompted for client ID and client secret (hidden input)
```

Create API client credentials in the [Jamf Account portal](https://account.jamf.com). See the [Getting started with Platform API](https://developer.jamf.com/platform-api/reference/getting-started-with-platform-api) guide for instructions.

Gateway regions:

| Region | URL |
|--------|-----|
| US | `https://us.apigw.jamf.com` |
| EU | `https://eu.apigw.jamf.com` |
| APAC | `https://apac.apigw.jamf.com` |

Tokens are cached to disk and reused across invocations until they expire. Session-affinity cookies are also persisted.

#### `oauth2` — Client Credentials (recommended for on-prem)

Uses the OAuth2 client credentials flow (`POST /api/oauth/token`). Tokens are cached to disk (`~/Library/Caches/jamf-cli/` on macOS, `~/.cache/jamf-cli/` on Linux) and reused across invocations until they expire. Session-affinity cookies (e.g. `APBALANCEID` on Jamf Cloud) are also persisted so repeated CLI calls land on the same load balancer node. Both caches are cleared automatically when you run `pro setup --rotate-credentials`.

Required fields: `client-id`, `client-secret`

```bash
jamf-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2
# You'll be prompted for client ID and client secret (hidden input)
```

For headless/CI environments, write the config file directly with `env:` or `file:` secret references (see [[Secrets & Keychain]]).

Use `pro setup` to create credentials automatically from an admin account.

#### `token` — Static Bearer Token

Uses a pre-existing bearer token directly. No refresh or caching — when the token expires, commands will fail with exit code 3.

Required fields: `token`

```bash
jamf-cli config add-profile ci \
  --url https://jamf.company.com \
  --auth-method token
# You'll be prompted for the bearer token (hidden input)
```

For headless/CI environments, write the config file directly with `env:` or `file:` secret references (see [[Secrets & Keychain]]).

### Jamf School Authentication

Jamf School uses API key authentication — a network ID and API key pair sent with every request. Create an API key in the Jamf School console (**Organization > Settings > API**). Find the Network ID at **Devices > Enroll Device(s)**.

```bash
jamf-cli school setup
# Guided wizard: URL, network ID, API key, optional platform credentials
```

Or add a profile manually with the `product: school` field in the config file:

```yaml
profiles:
  school:
    product: school
    url: https://tenant.jamfschool.com
    auth-method: apikey
    network-id: keychain:jamf-cli/school/network-id
    api-key: keychain:jamf-cli/school/api-key
```

Required fields: `network-id`, `api-key`

**Optional Platform API access:** School profiles can include Platform credentials (`platform-url`, `client-id`, `client-secret`, `tenant-id`) to enable blueprint and DDM report commands under the `school` namespace. These credentials are collected during `school setup` if you opt in.

### Jamf Protect Authentication

Jamf Protect only supports OAuth2 client credentials. Create an API client in the Protect console (**Settings > API Clients**), then configure a profile:

```bash
jamf-cli protect setup \
  --url https://tenant.protect.jamfcloud.com
# You'll be prompted for client ID and client secret (hidden input)
```

Or add a profile manually with the `product: protect` field in the config file:

```yaml
profiles:
  protect:
    product: protect
    url: https://tenant.protect.jamfcloud.com
    auth-method: oauth2
    client-id: ghi789
    client-secret: keychain:jamf-cli/protect/client-secret
```

The Protect SDK manages token lifecycle internally — tokens are obtained, cached to disk, and refreshed automatically. Cached tokens are reused across invocations until they expire, so repeated CLI calls don't re-authenticate each time.

### Jamf Security Cloud Authentication

Jamf Security Cloud (Radar) uses a distinct auth model: a Basic-login-for-JWT exchange, with a **separate application ID/secret pair per API** — Risk, Device Lifecycle, and Shared Signals & Events (SSE). Each is its own "Security Integration" under **Settings > Security Integrations** in the Radar portal, and the resulting token is scoped to that one API. Create the integrations you need, then configure a profile:

```bash
jamf-cli security setup
# Prompts for each API's application ID/secret — leave an ID blank to skip that API
```

Or add a profile manually with the `product: security` field in the config file:

```yaml
profiles:
  security:
    product: security
    auth-method: security
    risk-client-id: keychain:jamf-cli/security/risk-client-id
    risk-client-secret: keychain:jamf-cli/security/risk-client-secret
    sse-client-id: keychain:jamf-cli/security/sse-client-id
    sse-client-secret: keychain:jamf-cli/security/sse-client-secret
```

Configure only the API pairs you have — at least one is required. There is no `url` field: all three APIs share Jamf's global production host, and tenancy is carried inside the credentials. Commands for an API whose credentials aren't configured fail with a "run `security setup`" hint rather than blocking the whole namespace.

## Profile Management

> **Changed in v1.12.0:** `config show`, `config list`, and `config validate` now honour the global `-o` flag. All four structured formats (`table`, `json`, `yaml`, `csv`) are supported, making config state scriptable.

### List profiles

```bash
jamf-cli config list
```

```
  * prod                 https://jamf.company.com                 oauth2
    staging              https://jamf-staging.company.com         token
```

The `*` marks the active profile.

Pipe profile rows into other tools via `-o`:

```bash
# JSON for scripts
jamf-cli config list -o json

# CSV for spreadsheets
jamf-cli config list -o csv
```

### List with health status

```bash
jamf-cli config list --status
```

```
  * prod                 https://jamf.company.com                 oauth2   ● ok
    staging              https://jamf-staging.company.com         token    ● ok
```

Health checks probe `/healthCheck.html` concurrently for all profiles. Status indicators:

- `●` green — healthy (endpoint returned empty JSON array)
- `●` red — offline or HTTP error
- `●` yellow — unhealthy (endpoint returned health check failures)

### Show resolved config

```bash
jamf-cli config show
```

Output is a structured record: `config-file`, `default-profile`, `default-output`, `update-check` (v1.26.0+), and a `profiles[]` array. Secret references (e.g., `keychain:jamf-cli/prod/client-secret`) are displayed as-is since they don't contain the actual secret value.

```bash
jamf-cli config show -o yaml        # human-readable YAML
jamf-cli config show -o json | jq .  # pipe into jq
```

### Print config file path

```bash
jamf-cli config path
```

### Set default profile

```bash
jamf-cli config set-default staging
```

### Remove a profile

```bash
jamf-cli config remove-profile dev
```

Automatically cleans up any associated keychain items (see [[Secrets & Keychain]]).

### Validate

```bash
jamf-cli config validate              # structure + secret resolution
jamf-cli config validate --connectivity  # also test server reachability

# Structured output: rows of { scope, name, status, message }
jamf-cli config validate -o json
jamf-cli config validate -o table
```

`validate` returns exit code 0 when every check passes and non-zero on the first failure. The structured output makes it easy to wire into CI — e.g. fail a pipeline if any row has `status: error`.

## Active Profile Resolution

The active profile is determined by (highest priority first):

| Priority | Source |
|----------|--------|
| 1 | `--profile` / `-p` flag |
| 2 | `JAMF_PROFILE` environment variable |
| 3 | `default-profile` in config file |

## Global Flags

These flags are available on every command.

### Output & behavior flags

| Flag | Short | Description |
|------|-------|-------------|
| `--profile` | `-p` | Config profile to use |
| `--output` | `-o` | Output format: `table`, `json`, `csv`, `yaml`, `plain`, `xml` (pretty), `raw` (Classic API commands default to `xml`) |
| `--wide` | `-w` | Show all columns in table output |
| `--field` | | Extract a single field from JSON response (e.g., `--field id`) |
| `--compact` | | Drop arrays and nested objects, keep only scalar fields (smaller payloads for agents; ignored when `--field` is set) |
| `--select` | | Project output to these dot-path fields only, e.g., `--select id,general.name,udid` (ignored when `--field` is set) |
| `--out-file` | | Write output to file instead of stdout |
| `--quiet` | `-q` | Suppress non-error output |
| `--verbose` | `-v` | Show HTTP requests/responses (`-vv` adds headers, `-vvv` adds bodies) |
| `--no-input` | | Never prompt; fail if input required |
| `--no-color` | | Disable colored output |
| `--no-hints` | | Suppress advisory hints (e.g. large-result narrowing tips); keeps spinner and progress output (or `JAMF_CLI_NO_HINTS` env) — v1.18.0+ |
| `--no-version-check` | | Skip the tenant version compatibility probe (or `JAMF_NO_VERSION_CHECK` env) — v1.18.0+ |
| `--no-update-check` | | Skip the daily check for a newer jamf-cli release (or `JAMF_CLI_NO_UPDATE_CHECK` env, or `update-check: false` in config) — v1.26.0+ |
| `--dry-run` | `-n` | Preview changes without executing |

### Connection flags

Override profile settings for one-off use.

| Flag | Description |
|------|-------------|
| `--url` | Jamf server URL (or `JAMF_URL` env var) |
| `--token-file` | Path to file containing API token |
| `--tenant-id` | Jamf Pro tenant ID for platform gateway auth (or `JAMF_TENANT_ID` env var) |

Credentials are provided via environment variables (see below) or config profiles — not as flags, to prevent exposure in process listings and shell history.

## Environment Variables

### General

| Variable | Description |
|----------|-------------|
| `JAMF_PROFILE` | Active profile name (overrides `default-profile`) |
| `JAMF_CLI_ARGS` | Prepend default flags to every invocation (e.g., `--quiet --no-input`). Supports shell quoting for values with spaces (e.g., `--profile "My CI Profile"`). |
| `JAMF_CLI_NO_HINTS` | Suppress advisory hints while keeping spinner and progress output (equivalent to `--no-hints`) — v1.18.0+ |
| `JAMF_NO_VERSION_CHECK` | Skip the tenant version compatibility probe (equivalent to `--no-version-check`) — v1.18.0+ |
| `JAMF_CLI_NO_UPDATE_CHECK` | Skip the daily newer-release check (equivalent to `--no-update-check`). Value-parsed, so `=0` leaves the check on — v1.26.0+ |
| `NO_COLOR` | Disable colored output (any value; see [no-color.org](https://no-color.org)) |
| `XDG_CONFIG_HOME` | Override XDG config directory |

### Jamf Pro

| Variable | Description |
|----------|-------------|
| `JAMF_URL` | Jamf Pro server URL (overrides profile URL) |
| `JAMF_TOKEN` | Bearer token |
| `JAMF_CLIENT_ID` | OAuth2 client ID |
| `JAMF_CLIENT_SECRET` | OAuth2 client secret |

### Jamf Protect

| Variable | Description |
|----------|-------------|
| `JAMFPROTECT_URL` | Jamf Protect URL (overrides profile URL) |
| `JAMFPROTECT_CLIENT_ID` | OAuth2 client ID |
| `JAMFPROTECT_CLIENT_SECRET` | OAuth2 client secret |

> **Note:** Protect commands also fall back to `JAMF_URL`, `JAMF_CLIENT_ID`, and `JAMF_CLIENT_SECRET` if the `JAMFPROTECT_*` equivalents are not set. The Protect-specific variables take priority.

### Jamf School

| Variable | Description |
|----------|-------------|
| `JAMFSCHOOL_URL` | Jamf School URL (falls back to `JAMF_URL`) |
| `JAMFSCHOOL_NETWORK_ID` | Network ID for API auth |
| `JAMFSCHOOL_API_KEY` | API key for API auth |

### Jamf School Platform API (optional)

| Variable | Description |
|----------|-------------|
| `JAMFSCHOOL_PLATFORM_URL` | Platform gateway URL for School platform commands |
| `JAMF_CLIENT_ID` | Platform OAuth2 client ID (shared) |
| `JAMF_CLIENT_SECRET` | Platform OAuth2 client secret (shared) |
| `JAMF_TENANT_ID` | Jamf tenant ID (shared) |

### Jamf Security Cloud

Each API has its own credential pair; configure only the ones you use. A pair's ID and secret must both come from the same source (both env, or both profile).

| Variable | Description |
|----------|-------------|
| `JAMFSECURITY_RISK_CLIENT_ID` | Risk API application ID |
| `JAMFSECURITY_RISK_CLIENT_SECRET` | Risk API application secret |
| `JAMFSECURITY_LIFECYCLE_CLIENT_ID` | Device Lifecycle API application ID |
| `JAMFSECURITY_LIFECYCLE_CLIENT_SECRET` | Device Lifecycle API application secret |
| `JAMFSECURITY_SSE_CLIENT_ID` | Shared Signals & Events API application ID |
| `JAMFSECURITY_SSE_CLIENT_SECRET` | Shared Signals & Events API application secret |
| `JAMFSECURITY_URL` | Override the Risk/Device Lifecycle host (optional; defaults to Jamf's global host) |
| `JAMFSECURITY_SSE_URL` | Override the SSE host (optional; defaults to Jamf's global SSE host) |

### Jamf Platform Gateway

| Variable | Description |
|----------|-------------|
| `JAMF_URL` | Gateway URL (e.g., `https://us.apigw.jamf.com`) |
| `JAMF_CLIENT_ID` | Platform OAuth2 client ID |
| `JAMF_CLIENT_SECRET` | Platform OAuth2 client secret |
| `JAMF_TENANT_ID` | Jamf tenant ID (triggers platform auth mode) |

> **Note:** When `JAMF_TENANT_ID` is set, the CLI uses platform gateway auth regardless of other settings. This enables both Pro API commands (routed through the gateway) and Platform API commands.

Environment variables take priority over profile values.

## Destructive Cooldown

A configurable delay between destructive operations (delete, erase, restart, shutdown, etc.) protects against runaway automation — a stray loop won't delete your fleet without a breather.

| Setting | Default | Description |
|---------|---------|-------------|
| `destructive-cooldown` | `10s` | Minimum time between destructive operations per profile |

Set per profile in the config file:

```yaml
profiles:
  prod:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: abc123
    client-secret: keychain:jamf-cli/prod/client-secret
    destructive-cooldown: 30s   # 30 seconds between destructive ops
```

Set to `0` to disable:

```yaml
    destructive-cooldown: 0s    # disabled for this profile
```

The cooldown is **automatically skipped** when `--no-input` is set, so CI/CD pipelines are never affected. It is also skipped when using environment variable auth (no profile name).

## Release Update Notice (v1.26.0+)

jamf-cli installs through four channels (Homebrew tap, `.pkg`, release tarball, `go install`) and none of them tells you when your copy is stale — which is how admins end up hitting "that command doesn't exist" for endpoints a newer build already generates. Since v1.26.0, an interactive release build checks **at most once per 24 hours** whether a newer release exists and prints a one-line advisory to **stderr** after the command succeeds:

```
hint: new jamf-cli release: v1.25.2 → v1.26.0 (brew upgrade jamf-cli)
      https://github.com/Jamf-Concepts/jamf-cli/releases/tag/v1.26.0
```

The upgrade command shown matches how *your* binary was installed — `brew upgrade jamf-cli` for a Homebrew install, `go install github.com/Jamf-Concepts/jamf-cli/cmd/jamf-cli@latest` for a `go install` build, and the releases URL otherwise. The CLI never self-updates: a Homebrew-managed or `.pkg`-deployed binary often lives in a path the invoking user cannot write, and swapping it out from under Homebrew's manifest would break `brew doctor`.

### Opt out

Three equivalent switches, in resolution order:

```bash
jamf-cli pro computers list --no-update-check   # this invocation
export JAMF_CLI_NO_UPDATE_CHECK=1               # this shell session
```

```yaml
# ~/.config/jamf-cli/config.yaml — every invocation on this machine
update-check: false
```

The config key is the fleet-wide switch: set it once for an estate that upgrades through a deployed package rather than by hand.

### When it never runs

The notice targets a human at a terminal running a release build, and nothing else. Every one of these is a veto:

| Condition | Why |
|---|---|
| `--no-update-check`, `JAMF_CLI_NO_UPDATE_CHECK`, `update-check: false` | Explicit opt-out |
| `--quiet` or `--no-hints` | The notice is an advisory hint |
| stdout **or** stderr is not a TTY | Piped stdout means a script is consuming output; redirected stderr means someone is capturing logs |
| `CI`, `CONTINUOUS_INTEGRATION`, `BUILD_NUMBER`, `RUN_ID`, `GITHUB_ACTIONS`, `GITLAB_CI`, or `TF_BUILD` is set | Automated run |
| `mcp`, `completion`, `agent-context`, `version`, `help` | Output is consumed by a machine (`mcp serve` speaks JSON-RPC over stdio) or already answers a question about this binary |
| The command failed | Printed on the success path only |
| Non-release version (`dev`, a `git describe` suffix, `-dirty`, a prerelease) | No defined upgrade target |

### Cost and caching

The probe runs in a background goroutine with a hard **2-second** deadline, and the result is cached in `~/.config/jamf-cli/.update-cache.json` (mode 0600, beside the config file) for **24 hours** — a failed probe is cached for **1 hour**, so an offline machine stops paying the timeout on every command. The notice is rendered in the post-run phase, so it can neither delay nor interleave with the command's own output, and it never touches stdout.

The latest version comes from the **Go module proxy** (`proxy.golang.org`), with the `github.com/Jamf-Concepts/jamf-cli/releases/latest` redirect as a fallback. Neither is rate-limited per IP — unlike the GitHub API, whose 60-requests-per-hour unauthenticated budget is shared by every client behind one corporate NAT.

> **Homebrew grace period:** the tap is bumped shortly *after* the GitHub release, so Homebrew installs stay quiet for the first 24 hours of a release's life rather than pointing at a version `brew upgrade` cannot resolve yet.
