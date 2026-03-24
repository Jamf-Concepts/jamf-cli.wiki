# Setup Guide

Get from zero to your first command.

## Installation

### Homebrew (macOS/Linux)

```bash
brew install Jamf-Concepts/tap/jamfpro-cli
```

### Binary releases

Download pre-built binaries from [GitHub Releases](https://github.com/Jamf-Concepts/jamfpro-cli/releases). Archives are available for macOS, Linux, and Windows on both amd64 and arm64.

### From source

```bash
go install github.com/Jamf-Concepts/jamfpro-cli/cmd/jamfpro-cli@latest
```

## Quick Start

The setup wizard is the fastest path. It uses your Jamf Pro admin credentials to create a dedicated API integration with OAuth2 client credentials, then saves everything as a config profile. Your admin password is **not stored**.

```bash
jamfpro-cli config setup --url https://jamf.company.com
```

You'll be prompted for your admin username, password (hidden input), and a privilege scope. That's it — the CLI handles creating the API role, integration, and credentials automatically. Once complete, you can start running commands immediately:

```bash
jamfpro-cli computers list
```

### Scope options

| Scope | What it allows |
|-------|----------------|
| `read-only` | Read access to all resources |
| `standard` (default) | Read, create, and update (no deletes) |
| `full-admin` | All privileges |

## Setup Details

### Setup flags

All flags are optional — anything omitted will be prompted interactively.

| Flag | Description |
|------|-------------|
| `--url` | Jamf Pro server URL |
| `--username` | Admin username |
| `--password` | Admin password (hidden input if omitted) |
| `--scope` | `read-only`, `standard`, or `full-admin` |
| `--profile-name` | Profile name (default: `default`) |

### Non-interactive setup

For automation or CI pipelines, pass all flags and add `--no-input`:

```bash
jamfpro-cli config setup \
  --url https://jamf.company.com \
  --username admin \
  --password "$ADMIN_PASSWORD" \
  --scope standard \
  --profile-name prod \
  --no-input
```

Secrets are stored in the system keychain automatically. On systems without keychain access, use `config add-profile` with `env:` or `file:` references instead.

### What the wizard does

Behind the scenes, `config setup` performs these steps with the temporary bearer token from your admin credentials:

1. Fetches available API privileges from the Jamf Pro instance
2. Creates an API role named `jamfpro-cli-<scope>` with the selected privilege set
3. Creates an API integration named `jamfpro-cli` linked to that role
4. Generates OAuth2 client credentials (client ID + secret)
5. Stores the client secret in the system keychain (see [[Secrets & Keychain]])
6. Saves the profile to the config file and sets it as the default

## Manual Profile Configuration

If you already have API credentials (or prefer not to use the wizard), add a profile directly:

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
| `--auth-method` | `token` or `oauth2` (default: `token`) |
| `--token` | API bearer token |
| `--client-id` | OAuth2 client ID |
| `--client-secret` | OAuth2 client secret |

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

Use `jamfpro-cli config path` to see which file is active.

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
