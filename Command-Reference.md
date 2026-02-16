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

The `overview` command fetches data from 14+ API endpoints in parallel and displays a consolidated summary of your Jamf Pro instance. Sections include:

- **Instance Info** — Server URL, version, organization
- **Inventory Summary** — Computer and mobile device counts
- **Enrollment Activity** — Enrollment invitations and DEP instances
- **Notifications** — Active notification alerts
- **MDM Commands** — Pending computer/mobile commands and failed commands
- **Configuration & Deployment** — Policies, macOS/iOS configuration profiles, packages
- **Patch Management** — Patch software titles
- **Integrations** — LDAP servers and webhooks
- **DEP Sync Status** — Latest sync result for each enrollment instance

```bash
jamfpro-cli overview              # table format
jamfpro-cli overview -o json      # JSON for scripting
```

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
