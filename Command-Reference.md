# Command Reference

## Command Structure

```
jamfpro-cli <resource> <action> [flags]
```

Most resources support standard CRUD actions: `list`, `get`, `create`, `update`, `delete`. Some have additional resource-specific actions.

## Aliases

Common commands have short aliases for convenience:

| Command | Alias |
|---------|-------|
| `computers` | `comp` |
| `mobile-devices` | `md` |
| `scripts` | `scr` |
| `buildings` | `bld` |
| `categories` | `cat` |
| `departments` | `dept` |
| `config` | `cfg` |

```bash
jamfpro-cli comp list          # same as: jamfpro-cli computers list
jamfpro-cli md list -o table   # same as: jamfpro-cli mobile-devices list -o table
jamfpro-cli scr list           # same as: jamfpro-cli scripts list
```

## Command Discovery

The `commands` subcommand outputs the full command catalog in any format. No auth required.

```bash
# Machine-readable catalog for scripts and AI agents
jamfpro-cli commands -o json

# Human-readable table
jamfpro-cli commands -o table

# Include aliases and flags columns
jamfpro-cli commands -o table --wide
```

Example JSON output:
```json
[
  {
    "aliases": "comp",
    "command": "computers list",
    "description": "Return a list of Computers",
    "flags": "--all, --limit, --page, --page-size, --sort"
  }
]
```

## Pagination

List commands that return paginated results support these flags:

| Flag | Description |
|------|-------------|
| `--all` | Fetch all pages automatically |
| `--limit` | Maximum number of results to return |
| `--page` | Page number (0-indexed) |
| `--page-size` | Results per page |
| `--sort` | Sort field and direction (e.g., `name:asc`) |

### Auto-pagination

When `--all` is set and `--page` is not manually specified, the CLI fetches all pages sequentially (100 items per page) and merges the results into a single output.

```bash
# Get ALL computers (auto-paginates through every page)
jamfpro-cli comp list --all -o json

# Get first 50 results
jamfpro-cli comp list --page-size 50

# Get page 2 with 25 results per page
jamfpro-cli comp list --page 2 --page-size 25
```

## Field Extraction

The `--field` global flag extracts a single named field from each object in the JSON response, printing one value per line. This replaces common `jq` one-liners for simple field access.

```bash
# List all building names (one per line)
jamfpro-cli buildings list --field name

# Extract IDs for piping
jamfpro-cli categories list --field id | while read id; do
  jamfpro-cli categories get "$id" -o yaml
done

# Works with Classic API too
jamfpro-cli classic-policies list --field name
```

## Scaffold Templates

Commands that accept a request body (`create`, `update`) support `--scaffold` to print a JSON template showing all writable fields with type-appropriate defaults and example values where available.

```bash
# Show the JSON template for creating a building
jamfpro-cli buildings create --scaffold

# Pipe scaffold into an editor, fill in values, then create
jamfpro-cli buildings create --scaffold > building.json
# ... edit building.json ...
cat building.json | jamfpro-cli buildings create
```

Example scaffold output:
```json
{
  "city": "Cupertino",
  "country": "The United States of America",
  "name": "Apple Park",
  "streetAddress1": "The McIntosh Tree",
  "streetAddress2": "One Apple Park Way",
  "zipPostalCode": 95014
}
```

Read-only fields (like `id`) are automatically excluded. Fields with example values in the API spec use those examples; others use type-appropriate defaults (`""` for strings, `0` for numbers, `false` for booleans, `[]` for arrays, `{}` for objects).

## Dry-Run Mode

Use `--dry-run` / `-n` to preview what a mutating command would do without executing it. Read operations (`list`, `get`) pass through normally; write operations (`create`, `update`, `delete`) are intercepted.

```bash
$ echo '{"name":"Test Category","priority":1}' | jamfpro-cli cat create --dry-run
[dry-run] POST /v1/categories
[dry-run] Request body:
{"name":"Test Category","priority":1}
{}
```

- `[dry-run]` lines go to stderr
- `{}` is the synthetic response on stdout (always empty JSON object)
- Useful for verifying request payloads before executing

## Destructive Operations

Commands that modify or remove resources require confirmation by default. The `--yes` flag skips the confirmation prompt.

| Flag | Description |
|------|-------------|
| `--yes` | Skip confirmation prompts for destructive operations |

### Destructive actions

The following actions are considered destructive: `delete`, `delete-multiple`, `erase`, `lock`, `wipe`, `remove`, `restart`, `shutdown`.

### `--no-input` behavior

When `--no-input` is set (e.g., in CI/CD), destructive operations **fail with an error** unless `--yes` is also passed. This prevents accidental data loss in automated pipelines.

```bash
# Interactive: prompts for confirmation
jamfpro-cli scr delete 42

# Non-interactive: skips confirmation
jamfpro-cli scr delete 42 --yes

# CI/CD: --no-input without --yes = error
jamfpro-cli scr delete 42 --no-input        # ✗ fails

# CI/CD: --no-input with --yes = runs
jamfpro-cli scr delete 42 --no-input --yes   # ✓ works
```

## Device Management

| Command | Description |
|---------|-------------|
| `computers` (`comp`) | Manage computers |
| `mobile-devices` (`md`) | Manage mobile devices |
| `computer-groups` | Manage computer groups |
| `computer-smart-groups` | Manage computer smart groups |
| `mobile-device-groups` | Manage mobile device groups |
| `mobile-device-smart-groups` | Manage mobile device smart groups |

## Enrollment & Prestage

| Command | Description |
|---------|-------------|
| `computer-prestages-v-3s` | Manage computer prestages |
| `computer-prestage-scope-v-2s` | Manage computer prestage scopes |
| `mobile-device-prestages-v-3s` | Manage mobile device prestages |
| `mobile-device-prestage-scope-v-2s` | Manage mobile device prestage scopes |
| `device-enrollment-instances` | Manage device enrollment instances |
| `enrollment-settings` | Manage enrollment settings |
| `enrollment-customization-panels` | Manage enrollment customization panels |
| `reenrollments` | Manage reenrollments |

## Inventory & Reporting

| Command | Description |
|---------|-------------|
| `mobile-device-inventory-details` | Manage mobile device inventory details |
| `inventory-preloads` | Manage inventory preloads |
| `inventory-preload-v-2s` | Manage inventory preloads (v2) |
| `inventory-informations` | Manage inventory information |

## Configuration

| Command | Description |
|---------|-------------|
| `scripts` (`scr`) | Manage scripts |
| `categories` (`cat`) | Manage categories |
| `departments` (`dept`) | Manage departments |
| `buildings` (`bld`) | Manage buildings |
| `sites` | Manage sites |
| `ebooks` | Manage ebooks |
| `mobile-device-apps` | Manage mobile device apps |
| `mobile-device-extension-attributes` | Manage mobile device extension attributes |

## MDM & Security

| Command | Description |
|---------|-------------|
| `mdm-renewals` | Manage MDM renewals |
| `renew-mdm-profiles` | Manage MDM profile renewals |
| `remove-computer-mdm-profiles` | Remove computer MDM profiles |
| `remove-mobile-device-mdm-profiles` | Remove mobile device MDM profiles |
| `erase-device-computers` | Erase computers |
| `erase-device-mobiles` | Erase mobile devices |
| `local-admin-password-v-2s` | Manage local admin passwords (LAPS) |
| `certificate-authorities` | Manage certificate authorities |

## Users & Groups

| Command | Description |
|---------|-------------|
| `users` | Manage users |
| `user-smart-groups` | Manage user smart groups |
| `static-user-groups` | Manage static user groups |
| `user-preferences` | Manage user preferences |
| `ldap-rs` | Manage LDAP servers |

## Server Administration

| Command | Description |
|---------|-------------|
| `jamf-pro-versions` | Get Jamf Pro version info |
| `jamf-pro-informations` | Get Jamf Pro server info |
| `jamf-pro-server-urls` | Manage server URLs |
| `servers` | Manage servers |
| `systems` | Manage system settings |
| `caches` | Manage caches |
| `database-connections` | Manage database connections |
| `activation-codes` | Manage activation codes |

## Self Service

| Command | Description |
|---------|-------------|
| `self-service-settings` | Manage Self Service settings |
| `self-service-brandings` | Manage Self Service branding |
| `notifications` | Manage notifications |

## Overview

| Command | Description |
|---------|-------------|
| `overview` | Instance health dashboard — inventory, enrollment, MDM commands, config stats, integrations |

The `overview` command fetches data from 30+ API endpoints in parallel and displays a consolidated summary of your Jamf Pro instance. Sections include:

- **Instance Info** — Server URL, version, health status, SLASA, CSA scopes, active alerts
- **Inventory Summary** — Managed/unmanaged computer and mobile device counts
- **Jamf Pro Features** — VPP, DEP, cloud deployments, patch management, SSO, SMTP
- **Enrollment** — Enrollment settings, DEP instances/tokens/sync, prestages
- **Client Check-In** — Frequency, hooks, startup script, local config profiles
- **Security & MDM** — LAPS, MDM auto-renewal, certificate expiry, pending/failed commands
- **Organization** — Sites, buildings, departments, categories, groups
- **Configuration & Deployment** — Policies, config profiles, packages, scripts, eBooks, patch titles, webhooks
- **Self Service** — Install settings, login requirements, notifications

```bash
jamfpro-cli overview              # table format
jamfpro-cli overview -o json      # JSON for scripting
```

## Classic API

Resources that have no modern API equivalent are available via the Classic API (`/JSSResource/`). All classic commands use the `classic-` prefix.

### Classic Computers

| Command | Description |
|---------|-------------|
| `classic-computer-commands` | Send MDM commands to computers |
| `classic-computer-configs` | Manage computer configurations |
| `classic-computer-ext-attrs` | Manage computer extension attributes |
| `classic-computer-history` | View computer history |
| `classic-computer-invitations` | Manage computer invitations |
| `classic-computer-app-usage` | View computer app usage |
| `classic-computer-apps` | View computer applications |

### Classic Mobile

| Command | Description |
|---------|-------------|
| `classic-mobile-commands` | Send MDM commands to mobile devices |
| `classic-mobile-config-profiles` | Manage mobile configuration profiles |
| `classic-mobile-history` | View mobile device history |
| `classic-mobile-invitations` | Manage mobile device invitations |
| `classic-mobile-provisioning-profiles` | Manage mobile provisioning profiles |

### Classic Configuration

| Command | Description |
|---------|-------------|
| `classic-policies` | Manage policies |
| `classic-macos-config-profiles` | Manage macOS configuration profiles |
| `classic-packages` | Manage packages |
| `classic-printers` | Manage printers |
| `classic-scripts` | Manage scripts (Classic API) |
| `classic-restricted-software` | Manage restricted software |
| `classic-dock-items` | Manage dock items |
| `classic-directory-bindings` | Manage directory bindings |
| `classic-disk-encryption-configs` | Manage disk encryption configurations |
| `classic-mac-apps` | Manage Mac App Store apps |
| `classic-licensed-software` | Manage licensed software |
| `classic-classes` | Manage classes |
| `classic-ibeacons` | Manage iBeacons |

### Classic Administration

| Command | Description |
|---------|-------------|
| `classic-accounts` | View accounts (read-only) |
| `classic-advanced-computer-searches` | Manage advanced computer searches |
| `classic-allowed-file-extensions` | Manage allowed file extensions |
| `classic-distribution-points` | Manage distribution points |
| `classic-gsx-connection` | Manage GSX connection |
| `classic-jwt-configs` | Manage JWT configurations |
| `classic-network-segments` | Manage network segments |
| `classic-smtp-server` | Manage SMTP server settings |
| `classic-software-update-servers` | Manage software update servers |
| `classic-user-ext-attrs` | Manage user extension attributes |
| `classic-vpp-accounts` | Manage VPP accounts |
| `classic-vpp-assignments` | Manage VPP assignments |
| `classic-vpp-invitations` | Manage VPP invitations |
| `classic-webhooks` | Manage webhooks |

### Classic Patch Management

| Command | Description |
|---------|-------------|
| `classic-patch-policies` | Manage patch policies |
| `classic-patch-titles` | Manage patch software titles |
| `classic-patch-available-titles` | View available patch titles |
| `classic-patch-external-sources` | Manage patch external sources |
| `classic-patch-internal-sources` | View patch internal sources |

Classic resources support standard actions (`list`, `get`, `create`, `update`, `delete`) plus `get-by-name` for name-based lookups where available. Some read-only resources (e.g., `classic-accounts`, `classic-computer-history`) only support `list` and `get`.

## Utility Commands

| Command | Description |
|---------|-------------|
| `commands` | List all available commands (structured output for scripts/AI agents) |
| `config` (`cfg`) | Manage CLI configuration and profiles |
| `config setup` | Bootstrap OAuth2 credentials from admin account |
| `config validate` | Validate config file and profile settings |
| `config list` | List all profiles (with optional `--status` health check) |
| `config show` | Show resolved configuration |
| `config path` | Print config file path |
| `config set-default` | Set the default profile |
| `config add-profile` | Add or update a profile |
| `config remove-profile` | Remove a profile |
| `completion` | Generate shell completion scripts |
| `completion install` | Auto-detect shell and install completions |
| `version` | Print version information |

Use `jamfpro-cli [command] --help` for detailed usage of any command.
