# Setup Guide

Get from zero to your first command.

## Installation

### Homebrew (macOS/Linux)

> **Note:** Homebrew tap is planned but not yet available.

```bash
brew install ktn-jamf/tap/jamfpro-cli
```

### Binary releases

Download pre-built binaries from [GitHub Releases](https://github.com/jamf/jamfpro-cli/releases).

### From source

```bash
go install github.com/ktn-jamf/jamfpro-cli/cmd/jamfpro-cli@latest
```

## Interactive Setup Wizard

The fastest way to configure the CLI. The `config setup` command authenticates with a Jamf Pro admin account, creates an API role and integration, generates OAuth2 client credentials, and saves them as a profile. The admin username and password are **not stored**.

```bash
jamfpro-cli config setup --url https://jamf.company.com
```

The wizard walks through these steps:

1. **Server URL** — prompted if not provided via `--url`
2. **Admin credentials** — username prompted in the clear, password hidden (not stored)
3. **Authentication** — exchanges username/password for a temporary bearer token
4. **API scope selection** — choose the privilege level for the CLI:
   - `read-only` — Read access to all resources
   - `standard` (default) — Read, create, and update (no deletes)
   - `full-admin` — All privileges
5. **API role creation** — creates a role named `jamfpro-cli-<scope>` with the selected privileges
6. **API integration creation** — creates an integration named `jamfpro-cli` linked to the role
7. **Client credentials** — generates a client ID and client secret
8. **Profile name** — defaults to `default`, set as the active profile
9. **Keychain storage** — stores the client secret in the system keychain by default (see [[Secrets & Keychain]])

### Setup flags

| Flag | Description |
|------|-------------|
| `--url` | Jamf Pro server URL |
| `--username` | Admin username (prompted if omitted) |
| `--password` | Admin password (prompted with hidden input if omitted) |
| `--scope` | API scope: `read-only`, `standard`, `full-admin` |
| `--profile-name` | Profile name (default: `default`) |
| `--no-keychain` | Skip keychain storage (store secrets as plaintext) |

### Non-interactive setup

```bash
jamfpro-cli config setup \
  --url https://jamf.company.com \
  --username admin \
  --password "$ADMIN_PASSWORD" \
  --scope standard \
  --profile-name prod \
  --no-input
```

Secrets are stored in the system keychain by default. Add `--no-keychain` to store as plaintext instead.

## Manual Profile Configuration

If you already have API credentials, add a profile directly:

```bash
jamfpro-cli config add-profile prod \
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
| `--auth-method` | `token`, `basic`, or `oauth2` (default: `token`) |
| `--token` | API bearer token |
| `--client-id` | OAuth2 client ID |
| `--client-secret` | OAuth2 client secret |
| `--no-keychain` | Skip keychain storage (store secrets as plaintext) |
| `--touch-id` | Require Touch ID for keychain access (stored, enforced in Phase 2) |

## Validate Your Configuration

```bash
# Check config file structure and secret resolution
jamfpro-cli config validate

# Also test server reachability
jamfpro-cli config validate --connectivity
```

Example output:

```
Config file: /Users/admin/.config/jamfpro-cli/config.yaml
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
| 1 | `$XDG_CONFIG_HOME/jamfpro-cli/config.yaml` |
| 2 | `~/.config/jamfpro-cli/config.yaml` (XDG default) |
| 3 | `~/.jamfpro-cli/config.yaml` (legacy fallback) |

New configs are created at the XDG default path. Use `jamfpro-cli config path` to see which file is active.

## Shell Completion

### Auto-install

```bash
jamfpro-cli completion install
```

Detects your shell (bash, zsh, or fish) and installs completions to the standard location.

### Manual install

```bash
# Bash (Linux)
jamfpro-cli completion bash > /etc/bash_completion.d/jamfpro-cli

# Bash (macOS with Homebrew)
jamfpro-cli completion bash > $(brew --prefix)/etc/bash_completion.d/jamfpro-cli

# Zsh
jamfpro-cli completion zsh > "${fpath[1]}/_jamfpro-cli"

# Fish
jamfpro-cli completion fish > ~/.config/fish/completions/jamfpro-cli.fish

# PowerShell
jamfpro-cli completion powershell | Out-String | Invoke-Expression
```

## Next Steps

- [[Configuration & Profiles]] — Deep dive into auth methods and multi-environment setup
- [[Command Reference]] — See all available commands
- [[Common Workflows]] — Practical recipes for daily use
