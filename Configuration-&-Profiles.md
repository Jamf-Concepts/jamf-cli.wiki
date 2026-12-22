# Configuration & Profiles

## Config File

The config file is YAML and lives at an XDG-compliant path (see [[Setup Guide#Config File Location]]). Full annotated example:

```yaml
# The profile to use when --profile / JAMF_PROFILE is not set
default-profile: platform

# Default output format when --output is not set (table, json, ndjson, csv, yaml, plain).
# Omit this key to let the format resolve by destination:
# table when stdout is a terminal, json when piped/redirected.
default-output: table

# Gates the once-a-day "a newer jamf-cli is available" notice.
# Omit the key to leave it enabled; set false to silence it for every
# invocation, e.g. on a fleet that upgrades via a deployed package.
update-check: true

# Directory the MCP server writes HTML reports into (v1.31.0+).
# Global, not per-profile, and read by 'mcp serve' alone: 'jamf-cli dashboard'
# writes to stdout or --out-file and does not default here.
report-dir: /Users/admin/Reports

profiles:
  # Platform gateway profile (recommended: enables Pro API + Platform API commands)
  platform:
    url: https://us.api.jamfcloud.com              # GA gateway host; {region}.apigw.jamf.com is retired
    auth-method: platform
    environment-id: your-environment-id            # the level to prefer
    # tenant-id: your-tenant-id                    # the legacy level; mutually exclusive with environment-id
    client-id: abc123
    client-secret: keychain:jamf-cli/platform/client-secret
    destructive-cooldown: 30s                      # optional: delay between destructive ops (default: 10s)

  # Organization-scoped platform profile: no scope ID at all.
  # Reaches Jamf Account (US-only) and AI Governance.
  platform-org:
    url: https://us.api.jamfcloud.com
    auth-method: platform
    client-id: def789
    client-secret: keychain:jamf-cli/platform-org/client-secret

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
    platform-url: https://eu.api.jamfcloud.com
    client-id: keychain:jamf-cli/school/client-id
    client-secret: keychain:jamf-cli/school/client-secret
    tenant-id: your-tenant-id

  # Jamf Security Cloud profiles require product: security
  # Each API (Risk, Device Lifecycle, SSE) has its own credential pair;
  # configure the ones you have and omit the rest.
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

> **Note:** The `product` field selects which API the profile connects to. Omit it (or set `product: pro`) for Jamf Pro, `product: protect` for Jamf Protect, `product: school` for Jamf School, `product: security` for Jamf Security Cloud. Platform gateway profiles (`auth-method: platform`) enable both Pro API and Platform API commands on a single profile. School profiles carrying `platform-url` also gain the Platform API commands (blueprints, DDM reports).

## Authentication Methods

### Jamf Pro Authentication

#### `platform`: Platform Gateway (recommended for Jamf Cloud)

Uses OAuth2 client credentials against the Jamf Platform Gateway (`https://{region}.api.jamfcloud.com/auth/token`). The gateway routes all Pro API traffic and enables the Platform API commands (blueprints, compliance-benchmarks, platform-devices, platform-device-groups, ddm-reports), the `platform` namespace (AI Governance, Jamf Account, audit), and the gateway-served half of Jamf Security Cloud.

The Jamf Platform API reached **general availability on 2026-09-03**. Two GA changes break a beta profile:

- **The base URL.** It is `https://{region}.api.jamfcloud.com`, and the `/api` path segment the beta required is gone; the gateway serves every namespace at the root. The CLI refuses a profile naming the retired pre-GA `https://{region}.apigw.jamf.com` before any request is sent, and names the GA replacement in the message. Edit the profile yourself. `jamf-cli config validate` reports each affected profile in one run.
- **The credentials.** Public-beta credentials were revoked at GA and a beta client cannot be migrated. Register a replacement API integration in the [Jamf Account portal](https://account.jamf.com).

See [[Platform API GA Migration]] for the whole migration, including the commands that are refused on a gateway profile and the exit code they use.

Required fields: `client-id`, `client-secret`, plus **at most one** of `environment-id` / `tenant-id` (see [Scope levels](#scope-levels) below; an organization-scoped profile names neither).

```bash
jamf-cli platform setup
# Guided wizard: region, client credentials, scope. Validates the credentials,
# checks that the gateway accepts the scope ID, and merges into the profile.
```

The scope check is separate from the credential check. The token exchange sends no scope header, so a mis-pasted environment or tenant ID passes the credential check and then refuses every command; the scope check catches that. A rejected ID is reported and the closing summary stops. See [[Setup Guide]] for the exact wording of each answer.

Or add the profile by hand. This is the scripted alternative: it takes the URL and scope as flags and prompts for the credentials alone:

```bash
jamf-cli config add-profile platform \
  --url https://us.api.jamfcloud.com \
  --auth-method platform \
  --environment-id your-environment-id
# You'll be prompted for client ID and client secret (hidden input)
```

`add-profile` proves the pair with one token exchange before writing, and writes nothing if it fails. `--no-verify` skips that, for pre-seeding a config on a machine that cannot reach the server it names; the check is skipped anyway for `token` auth and for an `env:` or `file:` secret reference.

Gateway regions:

| Region | URL |
|--------|-----|
| US | `https://us.api.jamfcloud.com` |
| EU | `https://eu.api.jamfcloud.com` |
| APAC | `https://apac.api.jamfcloud.com` |

The CLI caches tokens to disk and reuses them across invocations until they expire, and persists session-affinity cookies too. Tokens are **not** portable across regions.

##### Scope levels

You create a Jamf Platform API integration at **one of three levels** in Jamf Account, and its credential works with that level alone. Choosing a level means choosing an integration, and one profile carries one level.

| Level | Profile key | Header sent | Reaches |
|---|---|---|---|
| Organization | *neither key* | *none*, resolved from the access token | Jamf Account (`platform account-licenses`, `deal-registrations`, `distributor-*`, `sso-connections`, `sso-domains`, US-only) and AI Governance (`platform ai-policies`, `ai-tools`) |
| Platform environment | `environment-id` | `X-Environment-Id` | a group of tenants across product types. **The level to prefer**, and the only level `platform audit` accepts |
| Tenant | `tenant-id` | `X-Tenant-Id` | one Jamf Pro / School / Protect / Security Cloud tenant. The legacy level |

`platform setup` asks for the **platform environment ID first and stops there if it gets one**, since the levels are mutually exclusive. Leave both blank for an organization-scoped integration.

Organization scope has no ID to supply, so the **gateway host** selects platform auth for it: `JAMF_URL=https://us.api.jamfcloud.com` plus a client ID and secret, with no scope ID, is a complete organization-scoped setup. A customer with several tenants and no platform environment keeps a profile per tenant.

**Resolution order** for the scope, highest priority first:

| Priority | Source |
|----------|--------|
| 1 | `--environment-id` / `--tenant-id` flag |
| 2 | `JAMF_ENVIRONMENT_ID` / `JAMF_TENANT_ID` environment variable |
| 3 | The profile's `environment-id` / `tenant-id` |

A level supplied by flag or environment variable **replaces** the profile's, so `JAMF_ENVIRONMENT_ID=… jamf-cli -p tenant-profile …` uses that environment. The CLI refuses **two levels at once** with a usage error naming both values, whether they arrive as two flags, two environment variables or two profile keys.

A gateway token is opaque and carries an empty scope, so nothing on the client side reads which level a credential belongs to. A mismatch shows up when you send a request:

| Response | Meaning |
|---|---|
| `403 OWNERSHIP_FORBIDDEN` | The scope level is wrong for this credential. Fix the scope key in the profile; the capability permissions are fine, and the CLI says so in place of a permissions hint. Sending both headers at once answers the same 403, and the CLI refuses that pair before sending anything. |
| `400 INVALID_REQUEST_CONTEXT_TYPE` | The service accepts a different level, and names both the level it saw and the level it wants. `platform audit` answers `Request context type 'tenant' is invalid. Expected any of 'environment'.` to a tenant-scoped credential **and to an organization-scoped one**, where the CLI sent no scope header and the gateway still labels the absent context `'tenant'`. Exit code **1**. |
| `400 REQUEST_CONTEXT_NOT_PROVIDED` | The other answer to a missing scope header; some services report it this way instead (`/securitycloud/v2/groups` does). Same cause: an organization-scoped credential driving a product API. |

The scope travels in an HTTP **header**, so no path carries the beta's `/tenant/{tenantId}` element. `-v` shows requests and `-vv` adds the headers.

#### `oauth2`: Client Credentials (recommended for on-prem)

Uses the OAuth2 client credentials flow (`POST /api/oauth/token`). The CLI caches tokens to disk (`~/Library/Caches/jamf-cli/` on macOS, `~/.cache/jamf-cli/` on Linux) and reuses them across invocations until they expire. It also persists session-affinity cookies (e.g. `APBALANCEID` on Jamf Cloud) so repeated CLI calls land on the same load balancer node. `pro setup --rotate-credentials` clears both caches.

Required fields: `client-id`, `client-secret`

```bash
jamf-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2
# You'll be prompted for client ID and client secret (hidden input)
```

For headless/CI environments, write the config file with `env:` or `file:` secret references (see [[Secrets & Keychain]]).

Use `pro setup` to create credentials from an admin account.

#### `token`: Static Bearer Token

Sends a pre-existing bearer token as-is. No refresh or caching: when the token expires, commands fail with exit code 3.

Required fields: `token`

```bash
jamf-cli config add-profile ci \
  --url https://jamf.company.com \
  --auth-method token
# You'll be prompted for the bearer token (hidden input)
```

For headless/CI environments, write the config file with `env:` or `file:` secret references (see [[Secrets & Keychain]]).

### Jamf School Authentication

Jamf School uses API key authentication: a network ID and API key pair sent with every request. Create an API key in the Jamf School console (**Organization > Settings > API**). Find the Network ID at **Devices > Enroll Device(s)**.

```bash
jamf-cli school setup
# Guided wizard: URL, network ID, API key, optional platform credentials
```

Or add a profile by hand with the `product: school` field in the config file:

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

**Optional Platform API access:** School profiles can carry Platform credentials (`platform-url`, `client-id`, `client-secret`, `tenant-id`) to enable blueprint and DDM report commands under the `school` namespace. `school setup` collects these credentials when you opt in.

### Jamf Protect Authentication

Jamf Protect supports OAuth2 client credentials alone. Create an API client in the Protect console (**Settings > API Clients**), then configure a profile:

```bash
jamf-cli protect setup \
  --url https://tenant.protect.jamfcloud.com
# You'll be prompted for client ID and client secret (hidden input)
```

Or add a profile by hand with the `product: protect` field in the config file:

```yaml
profiles:
  protect:
    product: protect
    url: https://tenant.protect.jamfcloud.com
    auth-method: oauth2
    client-id: ghi789
    client-secret: keychain:jamf-cli/protect/client-secret
```

The Protect SDK manages the token lifecycle: it obtains tokens, caches them to disk, and refreshes them. Cached tokens are reused across invocations until they expire, so repeated CLI calls skip re-authentication.

### Jamf Security Cloud Authentication

Jamf Security Cloud (Radar) uses a Basic-login-for-JWT exchange with a **separate application ID/secret pair per API**: Risk, Device Lifecycle, and Shared Signals & Events (SSE). Each is its own "Security Integration" under **Settings > Security Integrations** in the Radar portal, and the resulting token is scoped to that one API. Create the integrations you need, then configure a profile:

```bash
jamf-cli security setup
# Prompts for each API's application ID/secret; leave an ID blank to skip that API
```

Or add a profile by hand with the `product: security` field in the config file:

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

Configure the API pairs you have; at least one is required. There is no `url` field: all three APIs share one global production host, and the JWT carries tenancy. Commands for an API whose credentials are unset fail with a "run `security setup`" hint, and the rest of the namespace keeps working. On a re-run, a pair skipped at the prompt is left as it was.

**The other half of Jamf Security Cloud takes platform credentials.** The Jamf Platform gateway serves `dns-*`, `ztna-*`, `content-categories`, `device-groups`, `security-devices`, `uem-*` and `enrollment-activation-profiles`: 16 resources and 57 subcommands in the v1.30.0 binary, unchanged from v1.29.0, being 52 API operations plus the five `apply` commands the CLI synthesizes. Count them yourself:

```bash
jamf-cli commands -o json \
  | jq '[.[] | select(.api=="platform-gateway"
                      and (.command|startswith("security "))
                      and ((.command|split(" ")|length) > 2))] | length'
# 57
```

Drop the length filter and you get 73: the catalog carries a row for each of the 16 resource parents as well as their subcommands.

`security open` is new in v1.30.0 and is **not** in either count. It carries no `api` field at all, because it makes no request: Security Cloud has no per-tenant URL, tenancy lives in the JWT's `customer_id` claim, and the command prints or launches one compiled-in constant, `https://radar.wandera.com`, with no credentials whatever.

All of them require a **platform gateway credential** (`auth-method: platform` plus a client ID and secret) at whichever level the integration was created. An **environment-scoped** credential reaches them: on an EU environment credential, `security content-categories list`, `dns-zones list`, `ztna-apps list` and `uem-connectors list` all returned data. Tenant is a valid level too; the same battery on one tenant integration answered `403 BAD_PERMISSIONS`, which reports a missing capability grant on that integration and says nothing about the level.

Each command's `Short` description states which API serves it (`(Security Cloud · platform gateway)` or `(Security Cloud · Radar API)`), as does the `api` field of `jamf-cli commands -o json` (`platform-gateway` or `radar`).

Two commands configure the two halves, and **both merge into the profile they write to**, so one profile carries both credential sets in either order:

| Command | Owns |
|---|---|
| `jamf-cli platform setup` | gateway region, platform client credentials, and the one scope ID the integration was created at |
| `jamf-cli security setup` | the three Radar application ID/secret pairs |

```yaml
profiles:
  # Environment-scoped (the level to prefer), carrying both credential sets
  security:
    product: security
    auth-method: platform                # written by `platform setup`; the security
                                         # tree is selected by the command namespace
    url: https://eu.api.jamfcloud.com
    environment-id: your-environment-id
    client-id: keychain:jamf-cli/security/client-id
    client-secret: keychain:jamf-cli/security/client-secret
    risk-client-id: keychain:jamf-cli/security/risk-client-id
    risk-client-secret: keychain:jamf-cli/security/risk-client-secret

  # Tenant-scoped: the same profile with the other scope key. One or the other,
  # whichever level the integration was created at, and only one of the two.
  security-tenant:
    product: security
    auth-method: platform
    url: https://eu.api.jamfcloud.com
    tenant-id: your-security-cloud-tenant-id
    client-id: keychain:jamf-cli/security-tenant/client-id
    client-secret: keychain:jamf-cli/security-tenant/client-secret
```

`platform setup` asks for the **platform environment** ID first and falls through to the tenant prompt when you skip it, so a profile it writes carries whichever you answered. Either level reaches this half; answer for the level the integration was created at, since the scope check rejects an ID given at the wrong prompt. Edit the profile, or re-run setup, to change level.

`security setup` fills `product` and `auth-method` when they are unset, so running it after `platform setup` leaves a gateway profile intact.

## Profile Management

`config show`, `config list` and `config validate` honour the global `-o` flag in all four structured formats (`table`, `json`, `yaml`, `csv`), which makes config state scriptable.

### List profiles

```bash
jamf-cli config list
```

```
 NAME            AUTH-METHOD   DEFAULT   ENVIRONMENT-ID                         URL
───────────────────────────────────────────────────────────────────────────────────────────────
 platform        platform      true      3f2b9c14-7a8e-4d51-9c02-6b1f8ad4e7c3   https://us.api.jamfcloud.com
 prod            oauth2        false                                            https://jamf.company.com
 tenant-legacy   platform      false                                            https://eu.api.jamfcloud.com
```

The `default` column marks the active profile.

**The column formats show one scope column, `environment-id`.** `table`, `csv` and `plain` carry `environment-id` and `default` on every row and **no `tenant-id`**, so `tenant-legacy` above shows an empty scope cell even though it is scoped to a tenant (its `auth-method` still reads `platform`). Parse `-o json` or `-o yaml` in a script: both carry `tenant-id` as well.

```bash
# JSON for scripts, carrying tenant-id as well as environment-id
jamf-cli config list -o json

# CSV for spreadsheets
jamf-cli config list -o csv
```

```json
[
  {
    "name": "platform",
    "url": "https://us.api.jamfcloud.com",
    "auth-method": "platform",
    "environment-id": "3f2b9c14-7a8e-4d51-9c02-6b1f8ad4e7c3",
    "default": true
  },
  {
    "name": "tenant-legacy",
    "url": "https://eu.api.jamfcloud.com",
    "auth-method": "platform",
    "tenant-id": "8d41c6b2-05f7-4a19-b3ce-92e7d15a4f60"
  }
]
```

### List with health status

```bash
jamf-cli config list --status
```

```
 NAME       AUTH-METHOD   DEFAULT   ENVIRONMENT-ID   HEALTHY   STATUS      URL
──────────────────────────────────────────────────────────────────────────────────────────────
 prod       oauth2        true                       true      ok          https://jamf.company.com
 staging    token         false                      false     ○ offline   https://jamf-staging.company.com
```

Health checks probe `/healthCheck.html` in parallel across the profiles, adding a boolean `healthy` column and a `status` string:

| `status` | Meaning |
|---|---|
| `ok` | Healthy: the endpoint returned an empty JSON array |
| `offline` | The request failed (rendered dim, with a `○`) |
| `HTTP <code>` | The endpoint answered with a non-200 status |
| `unknown` | The response was not JSON |
| *a check name* | The endpoint reported that health check as failing |

A gateway profile has no `/healthCheck.html`, that endpoint belonging to a Jamf Pro instance, so `--status` reports `HTTP 404` for one. Expect that. `config validate --connectivity` reaches the host (a `HEAD` that passes on any response); to exercise gateway credentials end to end, run a command or re-run `jamf-cli platform setup`, which validates them.

### Show resolved config

```bash
jamf-cli config show
```

Output is a structured record: `config-file`, `default-profile`, `default-output`, `update-check`, and a `profiles[]` array. Secret references (e.g., `keychain:jamf-cli/prod/client-secret`) print as-is, since they hold no secret value.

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

### Set the report directory (v1.31.0+)

```bash
jamf-cli config set-report-dir ~/Reports
```

Sets `report-dir`, the directory HTML reports generated by `mcp serve` are
written to. It is a **global** key rather than a per-profile one, and applies to
every profile.

Nothing else reads it. `jamf-cli dashboard` writes to stdout or to the global
`--out-file` and does not default here; the setting exists because a connecting
AI cannot choose a path, so an operator has to designate one. `generate_report`
refuses until it is set (see [[MCP Server]] and [[Fleet Dashboard]]).

The directory is created if absent, mode `0700`, and reports are written `0600`.
An existing directory keeps its own mode, but a **world-writable one is
refused**: a local user could otherwise pre-create the report's filename to deny
generation, or substitute a file for the administrator to share.

`pro setup --report-dir` sets the same key during setup.

### Remove a profile

```bash
jamf-cli config remove-profile dev
```

Cleans up any associated keychain items (see [[Secrets & Keychain]]).

### Validate

```bash
jamf-cli config validate                 # structure + secret resolution, no requests
jamf-cli config validate --auth          # also exchange each profile's credentials for a token (v1.34.0+)
jamf-cli config validate --connectivity  # also test server reachability

# Structured output: rows of { scope, name, status, message }
jamf-cli config validate -o json
jamf-cli config validate -o table
```

Each row reports `pass`, `set` or `fail`. Any `fail` row makes `validate` exit **1**, and it prints `config validation failed`. Without `--auth` and `--connectivity` it sends no requests.

**A credential row reports `set`, not `pass` (v1.34.0).** The `client-id`, `client-secret` and `token` rows, and a Security Cloud profile's `credentials` row, say `set` when the value is present and its `keychain:`, `env:` or `file:` reference resolves. `validate` does not send the credential anywhere, so a secret you rotated in Jamf Pro or Jamf Account still reports `set` and your next command fails with `invalid client credentials`. Earlier releases reported `pass` there. A script that matches `"status": "pass"` on those rows has to accept `set` too. The `fail` rows and the exit code are unchanged.

**`--auth` proves the pair (v1.34.0).** It exchanges each `oauth2` and `platform` profile's client credentials for a token and reports the result on an `auth` row: `pass` with `token issued`, or `fail` with the server's answer. It skips the token cache, so a cached token cannot hide a rotated secret. A `pass` proves the pair is valid and says nothing about the integration's privileges or scope level. `token` and Security Cloud profiles get no `auth` row, because a bearer token can only be tested by spending it on a real request.

For example, with four `platform` profiles built from `env:` references:

| Profile | `auth` row |
|---|---|
| organization-scoped credential, US gateway | `pass`, `token issued` |
| environment-scoped credential, EU gateway | `pass`, `token issued` |
| the same environment credential against the US gateway | `fail` |
| right ID, wrong secret, EU gateway | `fail` |

Both failures print the same message, because the gateway gives one answer for a wrong region and a wrong secret:

```
the gateway refused this client ID and secret. Check that you entered the integration's client ID and not an environment or tenant ID, and that the gateway URL is in the region where you registered the integration. Jamf revoked public-beta credentials at GA, so a beta integration needs a replacement in Jamf Account
```

**Table, CSV and plain output carry a `MESSAGE` column (v1.34.0).** The formatter takes its columns from the first row, which never has a message, so a `fail` row in a table never said why it failed. JSON and YAML are unchanged: a row with no message has no `message` key.

`validate` reads the config file and nothing else. `JAMF_URL`, `JAMF_TOKEN`, `JAMF_CLIENT_ID` and `JAMF_CLIENT_SECRET` override a profile when a command runs, and `validate` ignores them. Run `jamf-cli doctor` to see which of them you have set.

The structured output wires into CI: fail a pipeline when any row has `status: fail`.

```bash
jamf-cli config validate --auth -o json | jq '.[] | select(.status == "fail")'
```

With `-o json`, a run that fails prints the error object after the rows on stdout (see [[Error Handling & Exit Codes#Structured JSON Errors]]), so a strict single-document parser sees two documents.

## Active Profile Resolution

The CLI resolves the active profile in this order (highest priority first):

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
| `--output` | `-o` | Output format: `table`, `json`, `ndjson`, `csv`, `yaml`, `plain`, `xml` (pretty), `raw` (Classic API commands default to `xml`) |
| `--wide` | `-w` | Show all columns in table output |
| `--field` | | Extract a single field from JSON response (e.g., `--field id`) |
| `--compact` | | Keep only high-signal scalar fields: identity, plus the fields common across rows (smaller payloads for agents; ignored when `--field` is set) |
| `--select` | | Project output to these dot-path fields only, e.g., `--select id,general.name,udid`; shows a named field without `--wide` and adds a column for a field the summary lacks, in the order given (v1.35.0; ignored when `--field` is set) |
| `--out-file` | | Write output to file instead of stdout |
| `--quiet` | `-q` | Suppress non-error output |
| `--verbose` | `-v` | Show HTTP requests/responses (`-vv` adds headers, `-vvv` adds bodies) |
| `--no-input` | | Never prompt; fail if input required |
| `--no-color` | | Disable colored output |
| `--no-hints` | | Suppress advisory hints (e.g. large-result narrowing tips); keeps spinner and progress output (or `JAMF_CLI_NO_HINTS` env) |
| `--no-version-check` | | Skip the tenant version compatibility probe (or `JAMF_NO_VERSION_CHECK` env) |
| `--no-update-check` | | Skip the daily check for a newer jamf-cli release (or `JAMF_CLI_NO_UPDATE_CHECK` env, or `update-check: false` in config) |
| `--dry-run` | `-n` | Preview changes without executing. Honoured on every product (v1.35.0): Platform and Security Cloud writes print the method, resolved path and body to stderr and return; Protect and School writes print `[dry-run] <method> <path>` and exit non-zero; Pro file uploads print a preview and send nothing. See [[CLI Patterns#Dry-Run Mode]] |
| `--allow-partial-failure` | | Downgrade a partial batch failure (some items succeeded, some failed) to a warning and exit 0 |

Every command prints through one formatter, so `--out-file`, `--select`, `--compact`, `--quiet` and `--no-hints` apply everywhere, `pro overview`, `pro audit`, `pro diff`, `pro device`, `pro group-tools`, the fifteen `pro report` subcommands, `protect overview` and `school overview` included.

The two `--yes` preview tables are the one exception: they stay a table whatever `-o` says, and they do not follow `--out-file` into the data file.

`--select` and `--compact` narrow rows for each column format, not `table`, `csv` and `plain` alone. Both take the column union across rows, and both render nothing when no field matches.

### Connection flags

Override profile settings for one-off use.

| Flag | Description |
|------|-------------|
| `--url` | Jamf server URL (or `JAMF_URL` env var) |
| `--token-file` | Path to file containing API token |
| `--timeout` | How long to wait for the server to start answering a read, default 120s (or `JAMF_CLI_TIMEOUT` env; v1.40.0+). See [[Error Handling & Exit Codes#Timeouts (v1.40.0+)]] |
| `--timeout-retries` | How many times to re-send a read that timed out, default 2, `0` turns it off (or `JAMF_CLI_TIMEOUT_RETRIES` env; v1.40.0+) |
| `--environment-id` | Platform environment ID for platform gateway auth (or `JAMF_ENVIRONMENT_ID` env var); mutually exclusive with `--tenant-id` |
| `--tenant-id` | Tenant ID for platform gateway auth (or `JAMF_TENANT_ID` env var); mutually exclusive with `--environment-id` |

A scope flag **replaces** the profile's level, and passing both is refused (see [Scope levels](#scope-levels)).

Supply credentials through environment variables (see below) or config profiles. No credential is a flag, which keeps them out of process listings and shell history.

## Retired `pro` Resource Names

v1.29.0 derives `pro` resource names from the API's own OpenAPI tags and URL paths, and 103 resource spellings were retired. 100 of them resolve to their replacement until **2027-03-09**, printing a warning on **stderr** that names the replacement and then running the command. Neither `--quiet` nor `--no-hints` silences it, and it never reaches stdout, so a `-o json` pipeline is unaffected.

```
$ jamf-cli pro icons get 1
warning: `icons` is a deprecated name for `icon` and stops working after 2027-03-09. Use `pro icon`.
```

The other three refuse with an explanation at exit **1**. Two further classes refuse at exit **2**: 48 invocations whose operation name moved as well as its resource, and a data request (`-o`, `--field`, `--select`, `--out-file`) against one of the three former leaves that are command groups now, where a bare invocation prints help at exit 0. Short aliases (`comp`, `md`, `scr`, `cat`, `jcds`) are curated permanent names and print no warning.

Full tables of every renamed name, every moved invocation and what each refusal says: [[Pro Command Renames]].

## Environment Variables

### General

| Variable | Description |
|----------|-------------|
| `JAMF_PROFILE` | Active profile name (overrides `default-profile`) |
| `JAMF_CLI_ARGS` | Prepend default flags to every invocation (e.g., `--quiet --no-input`). Supports shell quoting for values with spaces (e.g., `--profile "My CI Profile"`). |
| `JAMF_CLI_NO_HINTS` | Suppress advisory hints while keeping spinner and progress output (equivalent to `--no-hints`) |
| `JAMF_CLI_TIMEOUT` | Read timeout, as seconds or a duration (equivalent to `--timeout`, v1.40.0+) |
| `JAMF_CLI_TIMEOUT_RETRIES` | Retries of a timed-out read, 0 to 5 (equivalent to `--timeout-retries`, v1.40.0+) |
| `JAMF_NO_VERSION_CHECK` | Skip the tenant version compatibility probe (equivalent to `--no-version-check`) |
| `JAMF_CLI_NO_UPDATE_CHECK` | Skip the daily newer-release check (equivalent to `--no-update-check`). Value-parsed, so `=0` leaves the check on |
| `JAMF_CLI_ALLOW_UNPUBLISHED` | Downgrade a gateway **unpublished** refusal to a stderr warning and send the request anyway. Value-parsed (`strconv.ParseBool`), so `=0` leaves the refusal in place. Neither `--quiet` nor `--no-hints` silences the warning. It has no effect on an endpoint wire-probed as unrouted, where the request answers 403. See [[Platform API GA Migration]] |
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

> **Note:** Protect commands fall back to `JAMF_URL`, `JAMF_CLIENT_ID`, and `JAMF_CLIENT_SECRET` when the `JAMFPROTECT_*` equivalents are unset. The Protect-specific variables take priority.

The URL ladder is ordered, and the profile sits **between** the two variables: `--url`, then `JAMFPROTECT_URL`, then the profile's `url`, then `JAMF_URL` last. That order is what keeps a Protect profile working in a shell that also exports `JAMF_URL` for `pro` commands. The generic variable is a last resort, and it does not override the profile.

### Jamf School

| Variable | Description |
|----------|-------------|
| `JAMFSCHOOL_URL` | Jamf School URL (falls back to `JAMF_URL`) |
| `JAMFSCHOOL_NETWORK_ID` | Network ID for API auth |
| `JAMFSCHOOL_API_KEY` | API key for API auth |

Same ordering: `--url`, `JAMFSCHOOL_URL`, the profile's `url`, then `JAMF_URL`. One command departs from it: `school open` reads `--url`, `JAMFSCHOOL_URL` and the profile and declares **no** `JAMF_URL` fallback, so on a machine with no School URL configured it reports that rather than opening a Jamf Pro instance under a "Jamf School" label.

### Jamf School Platform API (optional)

| Variable | Description |
|----------|-------------|
| `JAMFSCHOOL_PLATFORM_URL` | Platform gateway URL for School platform commands (e.g. `https://eu.api.jamfcloud.com`) |
| `JAMF_CLIENT_ID` | Platform OAuth2 client ID (shared) |
| `JAMF_CLIENT_SECRET` | Platform OAuth2 client secret (shared) |
| `JAMF_TENANT_ID` | Jamf tenant ID (shared) |

### Jamf Security Cloud

Each API has its own credential pair; configure the ones you use. A pair's ID and secret must both come from the same source (both env, or both profile).

| Variable | Description |
|----------|-------------|
| `JAMFSECURITY_RISK_CLIENT_ID` | Risk API application ID |
| `JAMFSECURITY_RISK_CLIENT_SECRET` | Risk API application secret |
| `JAMFSECURITY_LIFECYCLE_CLIENT_ID` | Device Lifecycle API application ID |
| `JAMFSECURITY_LIFECYCLE_CLIENT_SECRET` | Device Lifecycle API application secret |
| `JAMFSECURITY_SSE_CLIENT_ID` | Shared Signals & Events API application ID |
| `JAMFSECURITY_SSE_CLIENT_SECRET` | Shared Signals & Events API application secret |
| `JAMFSECURITY_URL` | Override the Risk/Device Lifecycle host (optional; defaults to the global host) |
| `JAMFSECURITY_SSE_URL` | Override the SSE host (optional; defaults to the global SSE host) |

### Jamf Platform Gateway

| Variable | Description |
|----------|-------------|
| `JAMF_URL` | Gateway URL (e.g., `https://us.api.jamfcloud.com`) |
| `JAMF_CLIENT_ID` | Platform OAuth2 client ID |
| `JAMF_CLIENT_SECRET` | Platform OAuth2 client secret |
| `JAMF_ENVIRONMENT_ID` | Platform environment ID, the preferred scope level; mutually exclusive with `JAMF_TENANT_ID` |
| `JAMF_TENANT_ID` | Tenant ID, the legacy scope level; mutually exclusive with `JAMF_ENVIRONMENT_ID` |

Three things select platform gateway auth, and any one is enough: a profile's `auth-method: platform`, either scope ID, or a `JAMF_URL` naming a **GA gateway host**. That last one makes an organization-scoped credential usable from environment variables alone, since it names no scope ID and the host is the only signal it gives.

**All three levels work from environment variables with no profile**:

```bash
export JAMF_CLIENT_ID="your-client-id"
export JAMF_CLIENT_SECRET="your-client-secret"

# Platform environment scope
JAMF_URL="https://eu.api.jamfcloud.com" JAMF_ENVIRONMENT_ID="your-environment-id" \
  jamf-cli platform audit sources
JAMF_URL="https://eu.api.jamfcloud.com" JAMF_ENVIRONMENT_ID="your-environment-id" \
  jamf-cli security content-categories list

# Tenant scope, the other key. Exporting both in one shell is refused.
JAMF_URL="https://eu.api.jamfcloud.com" JAMF_TENANT_ID="your-tenant-id" \
  jamf-cli pro categories list

# Organization scope: no scope ID at all. The gateway host is the only signal,
# and it is enough on its own.
JAMF_URL="https://us.api.jamfcloud.com" \
  jamf-cli platform account-licenses list
```

Setting `JAMF_ENVIRONMENT_ID` and `JAMF_TENANT_ID` together is refused with a usage error. A scope **flag** settles the level, so the other level's environment variable does not contradict it.

> **There is no `JAMF_AUTH_METHOD` environment variable.** Nothing reads one. The profile's `auth-method` config key selects the auth method, and so do either scope ID and the gateway host in `JAMF_URL`. The organization-scoped example above needs nothing beyond that host and the credential pair: with no scope ID set, `platform account-licenses list` returns licence rows.

Environment variables take priority over profile values.

## Destructive Cooldown

A configurable delay between destructive operations (delete, erase, restart, shutdown) that puts a floor under runaway automation.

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

The CLI **skips** the cooldown when `--no-input` is set, so CI/CD pipelines are unaffected, and skips it under environment variable auth (no profile name).

## Release Update Notice (v1.26.0+)

An interactive release build checks **at most once per 24 hours** for a newer release and prints one advisory line to **stderr** after the command succeeds:

```
hint: new jamf-cli release: v1.25.2 → v1.26.0 (brew upgrade jamf-cli)
      https://github.com/Jamf-Concepts/jamf-cli/releases/tag/v1.26.0
```

The upgrade command matches how your binary was installed: `brew upgrade jamf-cli` for a Homebrew install, `go install github.com/Jamf-Concepts/jamf-cli/cmd/jamf-cli@latest` for a `go install` build, and the releases URL otherwise. The CLI does not update itself.

### Opt out

Three equivalent switches, in resolution order:

```bash
jamf-cli pro computers list --no-update-check   # this invocation
export JAMF_CLI_NO_UPDATE_CHECK=1               # this shell session
```

```yaml
# ~/.config/jamf-cli/config.yaml: every invocation on this machine
update-check: false
```

The config key is the fleet-wide switch: set it once for an estate that upgrades through a deployed package.

### Conditions that suppress it

The notice targets a human at a terminal running a release build. Each of these is a veto:

| Condition | Reason |
|---|---|
| `--no-update-check`, `JAMF_CLI_NO_UPDATE_CHECK`, `update-check: false` | Explicit opt-out |
| `--quiet` or `--no-hints` | The notice is an advisory hint |
| stdout **or** stderr is not a TTY | Piped stdout means a script is consuming output; redirected stderr means someone is capturing logs |
| `CI`, `CONTINUOUS_INTEGRATION`, `BUILD_NUMBER`, `RUN_ID`, `GITHUB_ACTIONS`, `GITLAB_CI`, or `TF_BUILD` is set | Automated run |
| `mcp`, `completion`, `agent-context`, `version`, `help` | A machine consumes the output (`mcp serve` speaks JSON-RPC over stdio), or the command already answers a question about this binary |
| The command failed | Printed on the success path only |
| Non-release version (`dev`, a `git describe` suffix, `-dirty`, a prerelease) | No defined upgrade target |

### Cost and caching

The probe runs in a background goroutine with a hard **2-second** deadline, and the CLI caches the result in `~/.config/jamf-cli/.update-cache.json` (mode 0600, beside the config file) for **24 hours**. A failed probe is cached for **1 hour**, so an offline machine stops paying the timeout on every command. The notice renders in the post-run phase, after the command's own output, and it stays off stdout.

The latest version comes from the **Go module proxy** (`proxy.golang.org`), with the `github.com/Jamf-Concepts/jamf-cli/releases/latest` redirect as a fallback.

> **Homebrew grace period:** the tap is bumped after the GitHub release, so Homebrew installs stay quiet for the first 24 hours of a release's life, which keeps the notice from naming a version `brew upgrade` cannot resolve yet.
