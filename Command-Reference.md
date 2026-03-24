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

## Overview

The `overview` command fetches data from 37 API endpoints in parallel and displays a consolidated summary of your Jamf Pro instance:

- **Instance Info** -- Server URL, version, health status, SLASA, CSA scopes, active alerts
- **Inventory Summary** -- Managed/unmanaged computer and mobile device counts
- **Jamf Pro Features** -- VPP, DEP, cloud deployments, patch management, SSO, SMTP
- **Enrollment** -- Enrollment settings, DEP instances/tokens/sync, prestages
- **Client Check-In** -- Frequency, hooks, startup script, local config profiles
- **Security & MDM** -- LAPS, MDM auto-renewal, certificate expiry, pending/failed commands
- **Organization** -- Sites, buildings, departments, categories, groups
- **Configuration & Deployment** -- Policies, config profiles, packages, scripts, eBooks, patch titles, webhooks
- **Self Service** -- Install settings, login requirements, notifications

```bash
jamfpro-cli overview              # table format
jamfpro-cli overview -o json      # JSON for scripting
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
jamfpro-cli scr delete 42 --no-input        # fails

# CI/CD: --no-input with --yes = runs
jamfpro-cli scr delete 42 --no-input --yes   # works
```

## Most-Used Commands

These are the commands Jamf admins reach for daily. Every command supports `-o json`, `-o table`, `-o yaml`, and `-o csv` output formats.

### Computers (`comp`)

```bash
jamfpro-cli comp list --all -o table          # List all computers
jamfpro-cli comp list --sort name:asc         # Sorted by name
jamfpro-cli comp get 42 -o json               # Get a single computer by ID
jamfpro-cli comp list --field name             # Just the names
```

### Mobile Devices (`md`)

```bash
jamfpro-cli md list --all -o table            # List all mobile devices
jamfpro-cli md get 7                          # Get a single device by ID
```

### Scripts (`scr`)

```bash
jamfpro-cli scr list -o table                 # List scripts
jamfpro-cli scr get 15 -o json                # Get a script by ID
jamfpro-cli scr create --scaffold > s.json    # Generate template, edit, then create
cat s.json | jamfpro-cli scr create
jamfpro-cli scr delete 15 --yes               # Delete a script
```

### Buildings (`bld`), Categories (`cat`), Departments (`dept`)

```bash
jamfpro-cli bld list -o table                 # List buildings
jamfpro-cli cat list --field name              # Category names only
jamfpro-cli dept create --scaffold > d.json   # Scaffold a new department
cat d.json | jamfpro-cli dept create
jamfpro-cli bld get 3 -o yaml                 # Get a building in YAML
```

### Policies (Classic API)

```bash
jamfpro-cli classic-policies list -o table           # List all policies
jamfpro-cli classic-policies get 100                 # Get policy by ID
jamfpro-cli classic-policies get-by-name "Deploy Chrome"  # Get by name
```

### Configuration Profiles (Classic API)

```bash
jamfpro-cli classic-macos-config-profiles list       # macOS config profiles
jamfpro-cli classic-mobile-config-profiles list      # Mobile config profiles
jamfpro-cli classic-macos-config-profiles get 22     # Get by ID
```

### Packages (Classic API)

```bash
jamfpro-cli classic-packages list -o table           # List all packages
jamfpro-cli classic-packages get 50                  # Get package by ID
jamfpro-cli classic-packages get-by-name "Firefox"   # Get by name
```

### Instance Overview

```bash
jamfpro-cli overview                                 # Full instance dashboard
jamfpro-cli overview -o json                         # Machine-readable summary
```

### Utility Commands

```bash
jamfpro-cli config list --status              # List profiles with health check
jamfpro-cli config show                       # Show resolved configuration
jamfpro-cli config setup                      # Bootstrap OAuth2 credentials
jamfpro-cli completion install                # Install shell completions
jamfpro-cli version                           # Print version info
```

## Classic API Commands

Resources that have no modern API equivalent are available via the Classic API (`/JSSResource/`). All classic commands use the `classic-` prefix.

Classic resources support standard actions (`list`, `get`, `create`, `update`, `delete`) plus `get-by-name` for name-based lookups where available. Some read-only resources (e.g., `classic-accounts`, `classic-computer-history`) only support `list` and `get`.

Common classic command areas include computer management, mobile device management, policies, configuration profiles, packages, patch management, network segments, printers, and administration. Run `jamfpro-cli commands -o table` to see the full list.

## Full Command List

The CLI has 130+ commands covering every Jamf Pro API resource. Rather than maintaining a static list here, use the built-in `commands` subcommand to get the current catalog directly from the binary:

```bash
# See all available commands in a table
jamfpro-cli commands -o table

# Include aliases and flags
jamfpro-cli commands -o table --wide

# Machine-readable for scripting
jamfpro-cli commands -o json

# Filter with standard tools
jamfpro-cli commands -o json | jq '.[] | select(.command | startswith("classic-"))'
```

For detailed usage of any command, append `--help`:

```bash
jamfpro-cli computers --help           # See all computer actions
jamfpro-cli comp list --help           # See flags for computer list
jamfpro-cli classic-policies --help    # See all classic policy actions
```
