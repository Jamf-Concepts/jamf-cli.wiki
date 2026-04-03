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

## Jamf Pro Quick Start

The setup wizard is the fastest path. It uses your Jamf Pro admin credentials to create a dedicated API integration with OAuth2 client credentials, then saves everything as a config profile. Your admin password is **not stored**.

```bash
jamf-cli pro setup --url https://jamf.company.com
```

You'll be prompted for your admin username, password (hidden input), and a privilege scope. That's it — the CLI handles creating the API role, integration, and credentials automatically. Once complete, you can start running commands immediately:

```bash
jamf-cli pro computers list
```

### Scope options

| Scope | What it allows |
|-------|----------------|
| `read-only` | Read access to all resources |
| `standard` (default) | Read, create, and update (no deletes) |
| `full-admin` | All privileges |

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
| `--client-id` | OAuth2 client ID (prompted interactively if omitted) |
| `--client-secret` | OAuth2 client secret (prompted with hidden input if omitted) |
| `--profile-name` | Profile name (default: `protect`) |

> **Tip:** Omit `--client-secret` to be prompted with hidden input — this avoids exposing the secret in shell history and process listings.

### Non-interactive setup

```bash
export JAMFPROTECT_CLIENT_SECRET="your-client-secret"

jamf-cli protect setup \
  --url https://tenant.protect.jamfcloud.com \
  --client-id "$PROTECT_CLIENT_ID" \
  --client-secret "$JAMFPROTECT_CLIENT_SECRET" \
  --profile-name protect-prod \
  --no-input
```

### Environment variable authentication

For quick ad-hoc use or CI pipelines, skip profiles entirely:

```bash
export JAMFPROTECT_URL="https://tenant.protect.jamfcloud.com"
export JAMFPROTECT_CLIENT_ID="your-client-id"
export JAMFPROTECT_CLIENT_SECRET="your-client-secret"

jamf-cli protect plans list
```

> **Note:** Protect-specific env vars (`JAMFPROTECT_*`) take priority. The generic `JAMF_URL`, `JAMF_CLIENT_ID`, and `JAMF_CLIENT_SECRET` are also checked as fallbacks.

## Jamf Pro Setup Details

### Setup flags

All flags are optional — anything omitted will be prompted interactively.

| Flag | Description |
|------|-------------|
| `--url` | Jamf Pro server URL |
| `--from-file` | File containing one Jamf Pro URL per line (for multi-instance setup) |
| `--username` | Admin username |
| `--password` | Admin password (hidden input if omitted) |
| `--scope` | `read-only`, `standard`, or `full-admin` |
| `--profile-name` | Profile name (default: `default`; ignored with `--from-file`) |
| `--rotate-credentials` | Regenerate client credentials for existing integrations |

`--url` and `--from-file` are mutually exclusive.

### Non-interactive setup

For automation or CI pipelines, pass all flags and add `--no-input`:

```bash
jamf-cli pro setup \
  --url https://jamf.company.com \
  --username admin \
  --password "$ADMIN_PASSWORD" \
  --scope standard \
  --profile-name prod \
  --no-input
```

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
  --username admin \
  --password "$ADMIN_PASSWORD" \
  --scope standard
```

Profiles are auto-named `pro-<subdomain>` (e.g., `pro-school1`, `pro-school2`). Credentials and scope are collected once and reused across all instances. If an instance fails, setup continues with the remaining instances and reports a summary at the end.

After setup, switch between instances with `--profile`:

```bash
jamf-cli -p pro-school1 pro overview
jamf-cli -p pro-school2 pro comp list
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
jamf-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id abc123 \
  --client-secret "env:JAMF_CLIENT_SECRET"
```

See [[Configuration & Profiles]] for full details on auth methods and profile management.

### add-profile flags

| Flag | Description |
|------|-------------|
| `--url` | Jamf Pro server URL (required) |
| `--auth-method` | `token` or `oauth2` (default: `token`) |
| `--token` | API bearer token (prompted with hidden input if omitted) |
| `--client-id` | OAuth2 client ID (prompted interactively if omitted) |
| `--client-secret` | OAuth2 client secret (prompted with hidden input if omitted) |

> **Tip:** Omit `--token` and `--client-secret` to be prompted with hidden input. Use `env:` or `file:` prefixes for CI/CD (e.g., `--client-secret "env:JAMF_CLIENT_SECRET"`) — these are stored as references, not resolved at profile creation time.

## Validate Your Configuration

```bash
# Check config file structure and secret resolution
jamf-cli config validate

# Also test server reachability
jamf-cli config validate --connectivity
```

Example output:

```
Config file: /Users/admin/.config/jamf-cli/config.yaml
  ✓ File exists
  ✓ Valid YAML
  ✓ Default output format: table
  ✓ Default profile: prod

Profile "prod":
  ✓ URL: https://jamf.company.com
  ✓ Auth method: oauth2
  ✓ client-id resolvable
  ✓ client-secret resolvable

✓ All checks passed.
```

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
- [[Command Reference]] — See all available commands
- [[Common Workflows]] — Practical recipes for daily use
