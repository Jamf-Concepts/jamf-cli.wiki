# Setup Guide

Get from zero to your first command.

## Installation

### Homebrew (macOS/Linux)

```bash
brew install Jamf-Concepts/tap/jamf-cli
```

### Binary releases

Download pre-built binaries from [GitHub Releases](https://github.com/Jamf-Concepts/jamf-cli/releases). Archives are available for macOS, Linux, and Windows on both amd64 and arm64.

### From source

```bash
go install github.com/Jamf-Concepts/jamf-cli/cmd/jamf-cli@latest
```

### Staying current

Releases land roughly weekly, and a stale binary is the usual cause of "that command doesn't exist" against endpoints a newer build already generates. Since **v1.26.0** an interactive release build checks once a day whether a newer version exists and prints a one-line hint naming the upgrade command for *your* install channel:

```
hint: new jamf-cli release: v1.25.2 → v1.26.0 (brew upgrade jamf-cli)
      https://github.com/Jamf-Concepts/jamf-cli/releases/tag/v1.26.0
```

It never runs in CI, when output is piped, or under `--quiet` / `--no-hints`, and the CLI never updates itself. To silence it, see [[Configuration & Profiles#Release Update Notice (v1.26.0+)]].

> A `go install` build now reports its real module version rather than `dev`, so bug reports from that channel are traceable and the notice works there too.

## Jamf Pro Quick Start — Platform Gateway (Recommended)

For **Jamf Cloud** instances, the **platform gateway** is the recommended setup path. A single profile routes all Pro API traffic through the Jamf Platform Gateway and unlocks **Platform API commands** — blueprints, compliance benchmarks, device groups and DDM reports under `pro`, the `platform` namespace (AI Governance, Jamf Account, platform audit — see [[Jamf Platform Commands]]), and the gateway-served half of Jamf Security Cloud.

The Jamf Platform API reached **general availability on 2026-09-01**. Two things to know before you start, and both bite hardest if you used the public beta:

- The gateway base URL is now `https://{region}.api.jamfcloud.com`, and the `/api` path segment the beta needed is gone. The pre-GA `https://{region}.apigw.jamf.com` is **retired**: a profile still naming it is refused by name before any request is sent, with the replacement URL in the message. The CLI does not rewrite it for you — the profile on disk would stay wrong for every other tool reading it, and a URL you did not type is a bad thing to send a credential to.
- **Public-beta credentials were revoked at GA.** A beta client cannot be migrated. Register a replacement API integration in Jamf Account, then run `platform setup` again.

See [[Platform API GA Migration]] for the full migration, including the commands that are refused on a gateway profile.

**Step 1 — Register an API integration** in the [Jamf Account portal](https://account.jamf.com), at the scope level you want (see [Scope levels](#scope-levels) below). See the [Getting started with Platform API](https://developer.jamf.com/platform-api/reference/getting-started-with-platform-api) guide for instructions.

**Step 2 — Run the setup wizard:**

```bash
jamf-cli platform setup
```

You'll be guided through:
1. **Profile name** (default: `platform`)
2. **Region** — US, EU, APAC, or a custom gateway URL
3. **Client ID and Client Secret** — hidden input, stored in the system keychain
4. **Scope** — the platform environment ID, or a tenant ID, or neither for an organization-scoped integration

The wizard validates the credentials against the gateway, and then does one cheap read against a Jamf Security Cloud collection and **reports** the answer rather than passing or failing on it — a Jamf Pro tenant legitimately cannot reach Security Cloud, and from here an unentitled tenant and a mistyped one are indistinguishable. The closing summary then describes what the profile actually enables, from what the gateway answered rather than from which prompt you filled in.

`platform setup` **merges** into an existing profile of that name rather than replacing it, so a profile can carry both these gateway credentials and the Jamf Security Cloud Radar pairs that `security setup` writes. Order does not matter.

Once complete:

```bash
# Pro API commands work through the gateway
jamf-cli pro computers list
jamf-cli pro computers get --name "Neil's MacBook"

# Platform API commands are now available
jamf-cli pro blueprints list
jamf-cli pro compliance-benchmarks list
jamf-cli pro ddm-reports device declarations <device-id> --filter 'active==true'   # --filter is required
```

### Scope levels

A Jamf Platform API integration is created at **one of three levels** in Jamf Account, and its credential only works with that level. This is a choice between integrations, not between ways of naming the same access — you cannot widen a tenant credential by giving it an environment ID.

| Level | Profile key | Header sent | Reaches |
|---|---|---|---|
| Organization | *neither key* | *none* — resolved from the access token | Jamf Account (`platform account-licenses`, `deal-registrations`, `distributor-*`, `sso-*` — US-only) and AI Governance (`platform ai-policies`, `ai-tools`) |
| Platform environment | `environment-id` | `X-Environment-Id` | a group of tenants across product types — **the level to prefer**; also the only level `platform audit` accepts |
| Tenant | `tenant-id` | `X-Tenant-Id` | one Jamf Pro / School / Protect / Security Cloud tenant — the legacy level |

The wizard asks for the **platform environment ID first and stops there if it gets one**, because the levels are mutually exclusive: asking for a tenant next would offer a combination no credential can use. Leave both blank for an organization-scoped integration.

Organization scope has no ID to supply, so the **gateway host itself** is what selects platform auth for it — `JAMF_URL=https://us.api.jamfcloud.com` plus a client ID and secret, with no scope ID at all, is a complete organization-scoped setup.

A customer with several tenants and no platform environment keeps a profile per tenant, as before.

See [[Configuration & Profiles#Authentication Methods]] for the resolution ladder, the per-invocation overrides and what each wire error means, and [[Jamf Platform Commands]] for the `platform` namespace itself.

### Platform setup flags

| Flag | Description |
|------|-------------|
| `--profile-name` | Profile name (default: `platform`) |

Credentials (client ID and client secret) are always collected via interactive prompts with hidden input. `platform setup` requires interactive input and cannot be run with `--no-input`. For CI/CD environments, use environment variables directly (see [[Configuration & Profiles#Environment Variables]]), or script `config add-profile` (see [Manual Profile Configuration](#manual-profile-configuration)).

## Jamf Pro Quick Start — Direct Instance

For **on-premises** instances, or Jamf Cloud instances where platform gateway credentials are not available, use `pro setup`. This uses your Jamf Pro admin credentials to create a dedicated API integration with OAuth2 client credentials directly on the instance. Your admin password is **not stored**.

```bash
jamf-cli pro setup --url https://jamf.company.com
```

You'll be prompted for your admin username, password (hidden input), and a privilege scope. That's it — the CLI handles creating the API role, integration, and credentials automatically. Once complete, you can start running commands immediately:

```bash
jamf-cli pro computers list
```

> **Note:** Direct instance profiles do not have access to Platform API commands (blueprints, compliance-benchmarks, platform-devices, platform-device-groups, ddm-reports) or the `platform` namespace. Running one on an instance profile is refused before any request is sent, with exit code **8** — see [[Platform API GA Migration]]. To use those, set up a platform gateway profile.

### Scope options

| Scope | What it allows |
|-------|----------------|
| `read-only` | Read and view access to all resources |
| `standard` (default) | All operations except delete, flush, dismiss, and remote wipe/lock commands |
| `full-admin` | All privileges |

> **SSO or no local accounts?** If your Jamf Pro instance uses SSO and local admin accounts are disabled, `pro setup` won't work — it requires a local username and password to bootstrap credentials. See [SSO / No local accounts](#sso--no-local-accounts) below for the manual path.

## Jamf Protect Quick Start

Jamf Protect uses OAuth2 client credentials that you create in the Jamf Protect console. Navigate to **Settings > API Clients** in your Protect tenant to generate a client ID and secret before running this command.

```bash
jamf-cli protect setup --url https://tenant.protect.jamfcloud.com
```

You'll be prompted for the client ID and client secret (hidden input). Secrets are stored in the system keychain automatically. Once complete, run commands immediately:

```bash
jamf-cli protect overview
jamf-cli protect plans list
```

### Setup flags

| Flag | Description |
|------|-------------|
| `--url` | Jamf Protect URL (e.g., `https://tenant.protect.jamfcloud.com`) |
| `--profile-name` | Profile name (default: `protect`) |

Credentials (client ID and client secret) are always collected via interactive prompts with hidden input. This prevents accidental exposure in shell history and process listings.

> **Note:** `protect setup` requires interactive input and cannot be fully automated. For CI/CD environments, use environment variables directly (see below) or create a config profile with `env:` / `file:` secret references.

### Environment variable authentication

For quick ad-hoc use or CI pipelines, skip profiles entirely:

```bash
export JAMFPROTECT_URL="https://tenant.protect.jamfcloud.com"
export JAMFPROTECT_CLIENT_ID="your-client-id"
export JAMFPROTECT_CLIENT_SECRET="your-client-secret"

jamf-cli protect plans list
```

> **Note:** Protect-specific env vars (`JAMFPROTECT_*`) take priority. The generic `JAMF_URL`, `JAMF_CLIENT_ID`, and `JAMF_CLIENT_SECRET` are also checked as fallbacks.

## Jamf School Quick Start

Jamf School uses API key authentication (network ID + API key). Generate these in the Jamf School console: **Organization > Settings > API** for the API key, and find the Network ID at **Devices > Enroll Device(s)**.

```bash
jamf-cli school setup
```

You'll be guided through:
1. **Profile name** (default: `school`)
2. **School URL** — e.g., `https://tenant.jamfschool.com`
3. **Network ID** — from the Jamf School console
4. **API Key** — hidden input, stored in the system keychain
5. **Platform API access** (optional) — if yes, collects gateway region, tenant ID, client ID, and client secret for Platform API commands (blueprints, DDM reports). The School wizard is tenant-scoped: it asks for a tenant ID, not a platform environment ID.

Once complete:

```bash
jamf-cli school overview
jamf-cli school devices list
jamf-cli school classes list

# If platform credentials were configured:
jamf-cli school blueprints list
```

### Setup flags

| Flag | Description |
|------|-------------|
| `--url` | School instance URL (e.g., `https://tenant.jamfschool.com`) |
| `--profile-name` | Profile name (default: `school`) |

Credentials (network ID and API key) are always collected via interactive prompts. `school setup` requires interactive input and cannot be fully automated. For CI/CD environments, use environment variables directly (see [[Configuration & Profiles#Environment Variables]]).

### Environment variable authentication

For quick ad-hoc use or CI pipelines, skip profiles entirely:

```bash
export JAMFSCHOOL_URL="https://tenant.jamfschool.com"
export JAMFSCHOOL_NETWORK_ID="your-network-id"
export JAMFSCHOOL_API_KEY="your-api-key"

jamf-cli school devices list
```

To also enable Platform API commands:

```bash
export JAMFSCHOOL_URL="https://tenant.jamfschool.com"
export JAMFSCHOOL_NETWORK_ID="your-network-id"
export JAMFSCHOOL_API_KEY="your-api-key"
export JAMFSCHOOL_PLATFORM_URL="https://eu.api.jamfcloud.com"
export JAMF_CLIENT_ID="your-client-id"
export JAMF_CLIENT_SECRET="your-client-secret"
export JAMF_TENANT_ID="your-tenant-id"

jamf-cli school blueprints list
```

> **Note:** `JAMFSCHOOL_URL` falls back to `JAMF_URL` if not set. Platform credentials use the shared `JAMF_*` variables.

## Jamf Security Cloud Quick Start

Jamf Security Cloud is served by two different APIs with two different credential sets, so it takes **two setup commands** — and both write into the same profile, in either order:

| Command | Owns | Serves |
|---|---|---|
| `jamf-cli platform setup` | gateway region, platform client credentials and the scope the integration was created at | the 52 gateway-served operations — `dns-*`, `ztna-*`, `content-categories`, `device-groups`, `uem-*`, `enrollment-activation-profiles` |
| `jamf-cli security setup` | the three Radar application ID/secret pairs | `risk`, `device-lifecycle`, `stream`, `status`, `verification`, `jwks`, `well-known` |

The gateway-served half needs a **platform gateway credential**, not a particular scope level. An environment-scoped credential is verified to reach it (`content-categories`, `dns-zones`, `ztna-apps` and `uem-connectors` all returned data on an EU environment credential), and a tenant-scoped integration is equally valid as a level — see [[Configuration & Profiles#Scope levels]]. `platform setup` prompts for a tenant ID because that is what its Security Cloud reachability probe uses; supply an environment ID at the earlier prompt instead if that is the level your integration holds.

Neither replaces the profile it writes to — both **merge** — so running one after the other against a single profile name keeps both credential sets, and `security setup` closes by pointing at `platform setup` for the half it does not own. Which API serves a given command is written into its own `--help` and `security <TAB>` description: `(Security Cloud · platform gateway)` or `(Security Cloud · Radar API)`.

For the Radar half, Jamf Security Cloud provisions a **separate application ID/secret pair per API** — Risk, Device Lifecycle, and Shared Signals & Events (SSE) each have their own "Security Integration" under **Settings > Security Integrations** in the Radar portal. Create integrations for whichever APIs you need before running setup.

```bash
jamf-cli security setup
```

You'll be guided through:
1. **Profile name** (default: `security`)
2. **Risk API** — application ID and secret (leave the application ID blank to skip)
3. **Device Lifecycle API** — application ID and secret (leave blank to skip)
4. **Shared Signals & Events API** — application ID and secret (leave blank to skip)

At least one pair is required. Secrets are stored in the system keychain. There is **no URL to configure** — all three APIs share Jamf's global production host, and tenancy is carried inside the JWT. On a re-run, a pair you skip by pressing Enter is **left as it was** rather than removed, and the closing summary says which pairs were entered and which were retained. To remove a pair, delete the profile with `jamf-cli config remove-profile <name>` and run setup again with only the pairs you want.

Once complete:

```bash
jamf-cli security risk list
jamf-cli security stream get
```

### Setup flags

| Flag | Description |
|------|-------------|
| `--profile-name` | Profile name (default: `security`) |

Credentials are always collected via interactive prompts with hidden input. `security setup` requires interactive input and cannot be run with `--no-input`. For CI/CD environments, use environment variables directly.

### Environment variable authentication

For CI pipelines, skip profiles entirely by setting the credential pair(s) for the API(s) you use:

```bash
# Risk API
export JAMFSECURITY_RISK_CLIENT_ID="your-risk-application-id"
export JAMFSECURITY_RISK_CLIENT_SECRET="your-risk-application-secret"

# Device Lifecycle API
export JAMFSECURITY_LIFECYCLE_CLIENT_ID="your-lifecycle-application-id"
export JAMFSECURITY_LIFECYCLE_CLIENT_SECRET="your-lifecycle-application-secret"

# Shared Signals & Events API
export JAMFSECURITY_SSE_CLIENT_ID="your-sse-application-id"
export JAMFSECURITY_SSE_CLIENT_SECRET="your-sse-application-secret"

jamf-cli security risk list
```

> **Note:** Each API's client ID and secret must both come from the same source — set both via env or neither. Configure only the API(s) you need; commands for an unconfigured API fail with a "run `security setup`" hint. See [[Configuration & Profiles#Jamf Security Cloud]] for the full variable list, including the optional `JAMFSECURITY_URL` / `JAMFSECURITY_SSE_URL` host overrides.

## Jamf Pro Setup Details

### Setup flags

All flags are optional — anything omitted will be prompted interactively.

| Flag | Description |
|------|-------------|
| `--url` | Jamf Pro server URL |
| `--from-file` | File containing one Jamf Pro URL per line (for multi-instance setup) |
| `--scope` | `read-only`, `standard`, or `full-admin` |
| `--profile-name` | Profile name (default: `default`; ignored with `--from-file`) |
| `--rotate-credentials` | Regenerate client credentials for existing integrations |

`--url` and `--from-file` are mutually exclusive.

Admin credentials (username and password) are always collected via interactive prompts with hidden input for the password. This prevents accidental exposure in shell history and process listings.

> **Note:** `pro setup` requires interactive input and cannot be fully automated. For CI/CD environments, use environment variables directly or create a config profile with `env:` / `file:` secret references (see [[Configuration & Profiles]]).

Secrets are stored in the system keychain automatically. On systems without keychain access, use `config add-profile` with `env:` or `file:` references instead.

### Multi-instance setup (MSPs)

For environments managing many Jamf Pro instances with shared admin credentials, use `--from-file` with a file containing one URL per line:

```
# instances.txt
school1.jamfcloud.com
school2.jamfcloud.com
school3.jamfcloud.com
```

```bash
jamf-cli pro setup \
  --from-file instances.txt \
  --scope standard
```

You'll be prompted once for admin credentials, which are reused across all instances. Profiles are auto-named `pro-<subdomain>` (e.g., `pro-school1`, `pro-school2`). If an instance fails, setup continues with the remaining instances and reports a summary at the end.

After setup, switch between instances with `--profile`:

```bash
jamf-cli -p pro-school1 pro overview
jamf-cli -p pro-school2 pro computers list
```

### Idempotent setup

`pro setup` is safe to re-run. It checks whether the API role and integration already exist on the instance and updates them in place rather than creating duplicates. Existing client credentials are preserved by default so that other processes (CI pipelines, scripts, MJT) using the same integration are not disrupted.

To explicitly regenerate credentials (invalidating the old ones), pass `--rotate-credentials`:

```bash
jamf-cli pro setup --url https://jamf.company.com --rotate-credentials
```

### Team usage

API integrations are named `jamf-cli [<username>]`, so multiple team members can run setup against the same instance without colliding. The API role (`jamf-cli-<scope>`) is shared.

### What the wizard does

Behind the scenes, `pro setup` performs these steps with the temporary bearer token from your admin credentials:

1. Fetches available API privileges from the Jamf Pro instance
2. Creates (or updates) an API role named `jamf-cli-<scope>` with the selected privilege set
3. Creates (or updates) an API integration named `jamf-cli [<username>]` linked to that role
4. Generates OAuth2 client credentials (client ID + secret) — skipped for existing integrations unless `--rotate-credentials` is passed
5. Stores the client secret in the system keychain (see [[Secrets & Keychain]])
6. Saves the profile to the config file and sets it as the default (single instance) or auto-names it (multi-instance)

## Manual Profile Configuration

If you already have API credentials (or prefer not to use the wizard), add a profile directly:

```bash
# Platform gateway profile, environment-scoped (recommended — enables both Pro API and Platform API)
jamf-cli config add-profile prod \
  --url https://us.api.jamfcloud.com \
  --auth-method platform \
  --environment-id your-environment-id
# You'll be prompted for client ID and client secret (hidden input)

# Platform gateway profile, tenant-scoped (the legacy level)
jamf-cli config add-profile prod-tenant \
  --url https://us.api.jamfcloud.com \
  --auth-method platform \
  --tenant-id your-tenant-id

# Platform gateway profile, organization-scoped (Jamf Account + AI Governance)
jamf-cli config add-profile org \
  --url https://us.api.jamfcloud.com \
  --auth-method platform
# No --environment-id or --tenant-id: saved as an organization-scoped profile

# Direct instance profile (Pro API only)
jamf-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2
# You'll be prompted for client ID and client secret (hidden input)
```

`config add-profile` is the scripted alternative to `platform setup` — it takes the URL and scope as flags, so only the credential prompts remain. It does **not** validate the credentials against the gateway or report Security Cloud reachability; `platform setup` does both.

See [[Configuration & Profiles]] for full details on auth methods and profile management.

### add-profile flags

| Flag | Description |
|------|-------------|
| `--url` | Server URL — gateway URL for platform auth, instance URL for oauth2/token (required) |
| `--auth-method` | `platform`, `oauth2`, or `token` (default: `token`) |
| `--environment-id` | Platform environment ID for `platform` auth (the preferred level; mutually exclusive with `--tenant-id`) |
| `--tenant-id` | Tenant ID for `platform` auth (the legacy level; mutually exclusive with `--environment-id`) |

Passing both scope flags is refused with a usage error: an integration is created at one level and its credential only works with that level's header, so one of the two is guaranteed to be wrong. Passing neither with `--auth-method platform` saves an organization-scoped profile, and the command says so.

Credentials (token, client ID, client secret) are collected via interactive prompts with hidden input. This prevents accidental exposure in shell history and process listings.

For CI/CD environments where interactive input is not available, use `env:` or `file:` secret references directly in the config file (see [[Secrets & Keychain]]).

### SSO / No local accounts

If your Jamf Pro instance uses SSO and local admin accounts are disabled or unavailable, `pro setup` won't work — it requires a local username and password to bootstrap credentials. The solution is the same pattern Jamf Protect uses: create an API client manually in the Jamf Pro console, then configure the CLI with those credentials.

**Step 1 — Create an API role**

1. In Jamf Pro, go to **Settings > System > API roles and clients**
2. Click **New** under the **API Roles** tab
3. Give it a name (e.g., `jamf-cli`)
4. Assign the privileges you need — refer to the [scope options](#scope-options) above for a guide to what each level covers
5. Save

**Step 2 — Create an API client**

1. Still in **Settings > System > API roles and clients**, select the **API Clients** tab
2. Click **New**
3. Give it a display name (e.g., `jamf-cli`)
4. Assign it to the API role you just created
5. Set an appropriate access token lifetime
6. Save, then click **Generate Client Secret**
7. Copy both the **Client ID** and **Client Secret** — the secret is only shown once

**Step 3 — Configure the CLI**

```bash
jamf-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2
# You'll be prompted for client ID and client secret (hidden input)
```

Once saved, the profile works exactly like one created by `pro setup`. Run `jamf-cli config validate --connectivity` to confirm authentication is working.

## Validate Your Configuration

Run `config validate` to verify the config file structure, secret resolution, and optionally test server reachability:

```bash
jamf-cli config validate
jamf-cli config validate --connectivity
```

`validate` is also the fastest way to find platform profiles left over from the beta: it reports the retired `{region}.apigw.jamf.com` host for **every** profile naming it in one run — six at once on a real multi-profile config — each with the GA replacement URL, and it fails a profile that sets both `environment-id` and `tenant-id`:

```
 NAME   SCOPE                    STATUS   MESSAGE
 url    platform-graham          fail     https://eu.apigw.jamf.com is the retired Jamf Platform gateway; use https://eu.api.jamfcloud.com
```

Any failing check makes the command exit **1**.

See [[Configuration & Profiles#Validate]] for example output and profile management commands.

## Config File Location

The config file follows XDG conventions:

| Priority | Path |
|----------|------|
| 1 | `$XDG_CONFIG_HOME/jamf-cli/config.yaml` |
| 2 | `~/.config/jamf-cli/config.yaml` (XDG default) |

Use `jamf-cli config path` to see which file is active.

## Shell Completion

### Auto-install

```bash
jamf-cli completion install
```

Detects your shell (bash, zsh, or fish) and installs completions to the standard location.

### Manual install

```bash
# Bash (Linux)
jamf-cli completion bash > /etc/bash_completion.d/jamf-cli

# Bash (macOS with Homebrew)
jamf-cli completion bash > $(brew --prefix)/etc/bash_completion.d/jamf-cli

# Zsh
jamf-cli completion zsh > "${fpath[1]}/_jamf-cli"

# Fish
jamf-cli completion fish > ~/.config/fish/completions/jamf-cli.fish

# PowerShell
jamf-cli completion powershell | Out-String | Invoke-Expression
```

## Next Steps

- [[Configuration & Profiles]] — Deep dive into auth methods and multi-environment setup
- [[Platform API GA Migration]] — Coming from the public beta: base URL, credentials, scope, and the commands refused on a gateway profile
- [[Jamf Pro Commands]], [[Platform API Commands]], [[Jamf Platform Commands]], [[Jamf Protect Commands]], [[Jamf School Commands]] — See all available commands
- [[Pro Workflows]], [[Platform Workflows]], [[Protect Workflows]], [[School Workflows]] — Practical recipes for daily use
