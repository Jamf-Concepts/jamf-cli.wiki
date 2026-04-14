# Command Reference

## Command Structure

```
jamf-cli pro <resource> <action> [flags]
```

Most resources support standard CRUD actions: `list`, `get`, `create`, `update`, `delete`, and `apply` (name-based upsert). Some have additional resource-specific actions.

**Singleton resources** (settings-style objects with a single instance — no `{id}` in the API path) only expose `get` and `update`. Examples: `cache`, `client-check-in`, `self-service-settings`, `jamf-protect`, `reenrollment`. These resources do not have `list`, `apply`, or `--name` lookup.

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
| `group-tools` | `gt` |
| `api-roles` | `ar` |
| `api-integrations` | `ai` |
| `jamf-connects` | `jamf-connect` |
| `jamf-protect` | `jp` |
| `device` | `dev` |
| `config` | `cfg` |
| `blueprints` | `bp` |
| `compliance-benchmarks` | `cb` |
| `platform-devices` | `pdev` |
| `platform-device-groups` | `pdg` |
| `ddm-reports` | `ddm` |

```bash
jamf-cli pro comp list          # same as: jamf-cli pro computers list
jamf-cli pro md list -o table   # same as: jamf-cli pro mobile-devices list -o table
jamf-cli pro scr list           # same as: jamf-cli pro scripts list
```

## Overview

The `overview` command fetches data from ~37 API endpoints in parallel and displays a consolidated summary of your Jamf Pro instance. When platform gateway auth is active, it also includes Platform API data.

- **Health & Alerts** -- Active alerts, server health, SLASA/CSA scopes
- **Instance** -- Server URL, Jamf Pro version, gateway URL (platform auth)
- **Fleet** -- Managed/unmanaged computer and mobile device counts, check-in frequency
- **Enrollment & Certificates** -- ADE instances with per-instance token expiry, VPP locations with per-location token expiry, APNs certificate status, MDM auto-renewal, DEP sync status, prestages
- **Configuration** -- Policies, config profiles, packages, scripts, patch titles, App Installers, eBooks, webhooks
- **Organization** -- Sites, buildings, departments, categories, computer smart/static groups, mobile smart/static groups, static user groups
- **Features** -- SSO (SAML + Admin), volume purchasing, DEP, cloud deployments, patch management, SMTP

```bash
jamf-cli pro overview              # table format
jamf-cli pro overview -o json      # JSON for scripting
```

## Command Discovery

The `commands` subcommand outputs the full command catalog in any format. No auth required.

```bash
# Machine-readable catalog for scripts and AI agents
jamf-cli commands -o json

# Human-readable table
jamf-cli commands -o table

# Include aliases and flags columns
jamf-cli commands -o table --wide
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
jamf-cli pro comp list --all -o json

# Get first 50 results
jamf-cli pro comp list --page-size 50

# Get page 2 with 25 results per page
jamf-cli pro comp list --page 2 --page-size 25
```

## Field Extraction

The `--field` global flag extracts a single named field from each object in the JSON response, printing one value per line. This replaces common `jq` one-liners for simple field access.

```bash
# List all building names (one per line)
jamf-cli pro buildings list --field name

# Extract IDs for piping
jamf-cli pro categories list --field id | while read id; do
  jamf-cli pro categories get "$id" -o yaml
done

# Works with Classic API too
jamf-cli pro classic-policies list --field name
```

## Scaffold Templates

Commands that accept a request body (`create`, `update`, `apply`) support `--scaffold` to print a JSON template showing all writable fields with type-appropriate defaults and example values where available.

```bash
# Show the JSON template for creating a building
jamf-cli pro buildings create --scaffold

# apply also supports --scaffold
jamf-cli pro buildings apply --scaffold

# Pipe scaffold into an editor, fill in values, then create/apply
jamf-cli pro buildings create --scaffold > building.json
# ... edit building.json ...
cat building.json | jamf-cli pro buildings apply --yes

# Output the scaffold as YAML instead of JSON
jamf-cli pro buildings create --scaffold -o yaml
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

## Apply (Upsert)

Resources that support both `create` and `update` have an `apply` command that performs a name-based upsert. It reads input, extracts the name (or `displayName`), checks if a matching resource already exists, and creates or replaces accordingly. Singleton resources do not have `apply` — there is only ever one instance, so upsert by name makes no sense.

Modern API `apply` (and `create`/`update`) commands accept both **JSON and YAML** input — the CLI tries JSON first, then falls back to YAML parsing.

```bash
# Create or update a building by name (from stdin — JSON or YAML)
echo '{"name":"HQ","streetAddress1":"1 Apple Park Way"}' | jamf-cli pro buildings apply
echo 'name: HQ\nstreetAddress1: "1 Apple Park Way"' | jamf-cli pro buildings apply

# From a file (JSON or YAML)
jamf-cli pro buildings apply --from-file building.json
jamf-cli pro buildings apply --from-file building.yaml

# Skip replacement confirmation
jamf-cli pro buildings apply --from-file building.json --yes

# Preview what would happen
jamf-cli pro buildings apply --from-file building.json --dry-run
# → [dry-run] Would create building "HQ"
# → [dry-run] Would replace building "HQ" (id: 42)

# Print a JSON scaffold template (also works on apply)
jamf-cli pro buildings apply --scaffold
```

### Classic API apply

Classic API resources accept XML input. The name is extracted from the XML body automatically — both top-level `<name>` and nested `<general><name>` structures are supported.

```bash
# Apply a policy from XML
cat policy.xml | jamf-cli pro classic-policies apply --yes

# Apply a printer from a file
jamf-cli pro classic-printers apply --from-file printer.xml
```

### Apply flags

| Flag | Description |
|------|-------------|
| `--from-file` | Path to input file (JSON/YAML for modern API, XML for classic API) |
| `--scaffold` | Print a JSON template of the input format (no auth required, skips apply logic) |
| `--yes` | Skip replacement confirmation (still prompts for collision resolution) |
| `-n`, `--dry-run` | Resolve existence and preview, but don't create or replace |

### Collision detection

When multiple resources share the same name, `apply` detects the collision:

- **Interactive mode** — prompts you to pick which resource (by ID) to replace
- **`--no-input` mode** — fails with an error listing all matching IDs

The `--yes` flag only skips the replacement confirmation, not collision resolution. Collisions always require explicit choice.

### Round-trip: get → modify → apply

```bash
# Export, modify, and re-apply
jamf-cli pro buildings get --name "HQ" -o json | jq '.city = "Cupertino"' | jamf-cli pro buildings apply --yes

# Clone a resource with a new name
jamf-cli pro departments get --name "Engineering" -o json | jq '.name = "Engineering - EMEA"' | jamf-cli pro departments apply
```

## Name Lookup on get / update / delete

The `--name` flag is available directly on `get`, `update`, and `delete` commands for resources that support name-based lookup. There are no separate `get-by-name` or `delete-by-name` subcommands — name lookup is built into the parent commands.

```bash
# Get by name
jamf-cli pro buildings get --name "HQ"
jamf-cli pro comp get --name "Neil's MacBook"

# Update by name (reads body from stdin or --from-file)
jamf-cli pro buildings update --name "HQ" --from-file building.json

# Delete by name
jamf-cli pro buildings delete --name "HQ" --yes
jamf-cli pro buildings delete --name "HQ" --dry-run
# → [dry-run] Would delete building "HQ" (id: 42)
```

Per-resource lookup fields are also available where they make sense:

| Flag | Resources |
|------|-----------|
| `--name` | All resources with a list endpoint |
| `--serial` | `computers`, `mobile-devices` |
| `--udid` | `computers`, `mobile-devices` |

```bash
# Get a computer by serial number
jamf-cli pro comp get --serial C02X1234

# Delete a mobile device by UDID
jamf-cli pro md delete --udid "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX" --yes
```

Collision detection works the same as `apply` — if multiple resources share the same name, you'll be prompted to pick one interactively (or get an error in `--no-input` mode).

Classic API resources also support `--name` on `get` and `delete` — they resolve via URL-based name paths (e.g., `/JSSResource/policies/name/<value>`).

## Patch (JSON Merge Patch)

Resources with a PATCH endpoint get a `patch` subcommand that uses JSON Merge Patch semantics (RFC 7386): specify only the fields you want to change, omit everything else. To clear a field, set it to `null`.

```bash
# Update a single field by ID
jamf-cli pro buildings patch 42 --set streetAddress1="1 Infinite Loop"

# Update multiple fields at once
jamf-cli pro comp patch 101 --set general.managed=true --set general.assetTag=CORP-101

# Patch from a JSON file (pure merge-patch body)
jamf-cli pro scripts patch 15 --from-file changes.json

# Preview patchable fields for a resource
jamf-cli pro buildings patch --scaffold

# Look up by name instead of ID (no ID argument needed)
jamf-cli pro buildings patch --name "HQ" --set city="Cupertino"

# Per-resource lookup fields — computers and mobile devices also accept --serial and --udid
jamf-cli pro comp patch --serial C02X1234 --set general.managed=false
jamf-cli pro md patch --serial F4K3SER1AL --set general.assetTag=ASSET-001
```

### How JSON Merge Patch works

Only the keys you send are touched. The API leaves all other fields unchanged. Sending `null` for a key clears that field.

```bash
# Only changes the city — all other fields remain
echo '{"city":"San Francisco"}' | jamf-cli pro buildings patch 42 --from-file /dev/stdin

# Clear the streetAddress2 field
jamf-cli pro buildings patch 42 --set streetAddress2=null
```

### Patch flags

| Flag | Description |
|------|-------------|
| `--set key=value` | Set a scalar field using dot-notation (repeatable) |
| `--from-file` | Path to a JSON merge-patch file |
| `--scaffold` | Print a template showing all patchable fields |
| `--name` | Look up resource by name (instead of positional ID) |
| `--serial` | Look up by serial number (computers and mobile devices) |
| `--udid` | Look up by UDID (computers and mobile devices) |

Shell completion for `--set` is baked in — tab-complete to see the available dot-notation field paths for each resource.

## Dry-Run Mode

Use `--dry-run` / `-n` to preview what a mutating command would do without executing it. Read operations (`list`, `get`) pass through normally; write operations (`create`, `update`, `delete`) are intercepted.

```bash
$ echo '{"name":"Test Category","priority":1}' | jamf-cli pro cat create --dry-run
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

### Destructive cooldown

A configurable delay is enforced between consecutive destructive operations on the same profile. This protects against runaway loops — if a script accidentally deletes resources in a tight loop, the cooldown provides a window to interrupt.

- **Default:** 10 seconds between destructive operations
- **Configurable:** Set `destructive-cooldown` per profile in config (see [[Configuration & Profiles#Destructive Cooldown]])
- **CI/CD safe:** Automatically skipped when `--no-input` is set or when using environment variable auth

When the cooldown is active, you'll see: `Cooldown: waiting 3.456s before destructive operation...`

### Destructive actions

The following actions are considered destructive: `delete`, `delete-multiple`, `erase`, `lock`, `wipe`, `remove`, `restart`, `shutdown`.

### `--no-input` behavior

When `--no-input` is set (e.g., in CI/CD), destructive operations **fail with an error** unless `--yes` is also passed. This prevents accidental data loss in automated pipelines.

```bash
# Interactive: prompts for confirmation
jamf-cli pro scr delete 42

# Non-interactive: skips confirmation
jamf-cli pro scr delete 42 --yes

# CI/CD: --no-input without --yes = error
jamf-cli pro scr delete 42 --no-input        # fails

# CI/CD: --no-input with --yes = runs
jamf-cli pro scr delete 42 --no-input --yes   # works
```

## Most-Used Commands

These are the commands Jamf admins reach for daily. Every command supports `-o json`, `-o table`, `-o yaml`, and `-o csv` output formats.

### Computers (`comp`)

```bash
jamf-cli pro comp list --all -o table          # List all computers
jamf-cli pro comp list --sort name:asc         # Sorted by name
jamf-cli pro comp get 42 -o json               # Get a single computer by ID
jamf-cli pro comp get --name "Neil's MacBook"  # Get by name
jamf-cli pro comp get --serial C02X1234        # Get by serial number
jamf-cli pro comp list --field name             # Just the names
```

### Mobile Devices (`md`)

```bash
jamf-cli pro md list --all -o table            # List all mobile devices
jamf-cli pro md get 7                          # Get a single device by ID
jamf-cli pro md get --serial F4K3SER1AL        # Get by serial number
```

### Scripts (`scr`)

```bash
jamf-cli pro scr list -o table                 # List scripts
jamf-cli pro scr get 15 -o json                # Get a script by ID
jamf-cli pro scr create --scaffold > s.json    # Generate template, edit, then create
cat s.json | jamf-cli pro scr create
jamf-cli pro scr delete 15 --yes               # Delete a script
```

### Buildings (`bld`), Categories (`cat`), Departments (`dept`)

```bash
jamf-cli pro bld list -o table                 # List buildings
jamf-cli pro bld get --name "HQ" -o yaml       # Get a building by name
jamf-cli pro cat list --field name              # Category names only
jamf-cli pro dept create --scaffold > d.json   # Scaffold a new department
cat d.json | jamf-cli pro dept create

# Apply (upsert) — create or replace by name
echo '{"name":"HQ","city":"Cupertino"}' | jamf-cli pro bld apply --yes
echo '{"name":"Security","priority":1}' | jamf-cli pro cat apply --yes

# Delete by name
jamf-cli pro bld delete --name "Old Office" --yes
jamf-cli pro cat delete --name "Unused Category" --yes
```

### Classic API Output Formats

Classic API commands (`classic-*`) return raw XML by default — the native wire format. Use `-o` to convert:

| Format | Description |
|--------|-------------|
| (none) / `-o xml` | Pretty-printed XML (default for Classic API) |
| `-o raw` | Exact bytes from the API — no processing |
| `-o json` | XML converted to JSON |
| `-o table` | Tabular view of selected fields |

```bash
# Default: pretty-printed XML
jamf-cli pro classic-policies get 100

# Force JSON output
jamf-cli pro classic-policies get 100 -o json

# Raw bytes — useful for piping to another tool
jamf-cli pro classic-policies get 100 -o raw > policy.xml

# Table view of the list
jamf-cli pro classic-policies list -o table
```

> **Note:** Modern API commands (`computers`, `scripts`, `buildings`, etc.) always return JSON by default. The XML formats apply only to Classic API commands.

### Policies (Classic API)

```bash
jamf-cli pro classic-policies list -o table           # List all policies
jamf-cli pro classic-policies get 100                 # Get policy by ID
jamf-cli pro classic-policies get --name "Deploy Chrome"   # Get by name

# Apply (upsert) — create or replace by name
cat policy.xml | jamf-cli pro classic-policies apply --yes

# Delete by name
jamf-cli pro classic-policies delete --name "Legacy Policy" --yes
```

### Configuration Profiles (Classic API)

```bash
jamf-cli pro classic-macos-config-profiles list       # macOS config profiles
jamf-cli pro classic-mobile-config-profiles list      # Mobile config profiles
jamf-cli pro classic-macos-config-profiles get 22     # Get by ID
```

### Packages (Classic API)

```bash
jamf-cli pro classic-packages list -o table           # List all packages
jamf-cli pro classic-packages get 50                  # Get package by ID
jamf-cli pro classic-packages get --name "Firefox"     # Get by name
```

### Accounts (Classic API)

List and manage Jamf Pro local accounts and groups via the Classic API.

```bash
# List all local user accounts
jamf-cli pro classic-account-users list

# Get a specific user account by ID
jamf-cli pro classic-account-users get 10

# List all local groups
jamf-cli pro classic-account-groups list

# Get a specific group by ID
jamf-cli pro classic-account-groups get 5
```

### Patch Reports (Classic API)

```bash
# List patch reports
jamf-cli pro classic-patch-reports list

# Get a specific patch report by ID
jamf-cli pro classic-patch-reports get 3
```

### Scope Management

Classic API resources that support scope have a `scope` subcommand with `get`, `add`, and `remove` operations. This lets you view and modify scope without touching XML directly.

Scope is available on: `classic-policies`, `classic-macos-config-profiles`, `classic-mobile-config-profiles`, `classic-restricted-software`, `classic-mac-apps`, `classic-mobile-apps`.

```bash
# View the current scope of a policy
jamf-cli pro classic-policies scope get "Deploy Chrome"

# View scope in table format (sections, types, names)
jamf-cli pro classic-policies scope get "Deploy Chrome" -o table

# View scope as YAML
jamf-cli pro classic-macos-config-profiles scope get "Wi-Fi Settings" -o yaml
```

#### Adding to scope

```bash
# Add a computer group to a policy's targets (default section)
jamf-cli pro classic-policies scope add "Deploy Chrome" --computer-group "All Managed Clients"

# Add a building to profile exclusions
jamf-cli pro classic-macos-config-profiles scope add "Wi-Fi" --section exclusion --building "London"

# Add a network segment to policy limitations
jamf-cli pro classic-policies scope add "Deploy Chrome" --section limitation --network-segment "Guest"

# Add a user group to policy limitations
jamf-cli pro classic-policies scope add "Deploy Chrome" --section limitation --user-group "Staff"
```

#### Removing from scope

```bash
# Remove a computer group from a policy's targets
jamf-cli pro classic-policies scope remove "Deploy Chrome" --computer-group "Test Group"

# Remove a building from exclusions
jamf-cli pro classic-policies scope remove "Deploy Chrome" --section exclusion --building "London"
```

#### Scope sections and flags

Each scope item belongs to a **section** (`target`, `limitation`, or `exclusion`) and is identified by a type flag:

| Flag | Target | Limitation | Exclusion |
|------|--------|------------|-----------|
| `--computer-group` | Yes | Yes | Yes |
| `--mobile-device-group` | Yes | No | Yes |
| `--building` | Yes | No | Yes |
| `--department` | Yes | No | Yes |
| `--network-segment` | No | Yes | Yes |
| `--user-group` | No | Yes | Yes |

> **Note:** Restricted software does not support limitations, and its exclusions are limited to `--computer-group`, `--building`, and `--department`.

Operations are idempotent: adding an item that already exists is a no-op, and removing an item that isn't present is a no-op. Both print a message to stderr and return success.

### Instance Overview

```bash
jamf-cli pro overview                                 # Full instance dashboard
jamf-cli pro overview -o json                         # Machine-readable summary
```

### Device Deep-Dive

`pro device` shows a comprehensive, aggregated view of a single device — identity, hardware, OS, security posture, user info, MDM command history, and policy execution logs.

The device can be identified by Jamf Pro ID, serial number, or name. Resolution cascades: ID → serial → name.

```bash
jamf-cli pro device C02X1234                          # By serial number
jamf-cli pro device 42                                # By Jamf ID
jamf-cli pro device "Neil's MacBook"                  # By name
jamf-cli pro dev C02X1234 -o json                     # JSON output (alias: dev)
```

MDM and policy history are fetched in parallel. When platform gateway auth is active, additional sections are included: blueprint assignments, compliance benchmark status, and DDM declaration state for the device. Partial failures (e.g., missing Classic API privileges) are shown as warnings on stderr without blocking the rest of the report.

### Reports

`pro report` has subcommands that aggregate Jamf Pro data into operational summaries. All report commands default to table output.

| Subcommand | Description |
|------------|-------------|
| `security` | Fleet security posture: FileVault, Gatekeeper, SIP, firewall, OS distribution |
| `patch-status` | Patch compliance percentages per title; `--scan-failures` for per-policy failure detail |
| `device-compliance` | Devices with stale check-ins or outdated OS versions |
| `inventory-summary` | Hardware model and OS version breakdown |
| `software-installs` | Installed software version distribution |
| `ea-results` | Extension attribute results across devices |
| `policy-status` | Policy execution health: config findings, failure rates, per-device failure counts |
| `profile-status` | Configuration profile deployment health |
| `app-status` | Managed app deployment health |
| `update-status` | Managed software update deployment status and plan state summary; `--scan-failures` for per-device failure detail |

```bash
# Security posture
jamf-cli pro report security
jamf-cli pro report security -o json

# Patch compliance
jamf-cli pro report patch-status
jamf-cli pro report patch-status --scan-failures   # include per-policy failure detail

# Policy health (config issues + failure rates)
jamf-cli pro report policy-status

# Managed software update status (fast — summary tables only)
jamf-cli pro report update-status

# Include per-device failure details (API-expensive)
jamf-cli pro report update-status --scan-failures

# Cap enrichment to 50 devices/plans (random sample)
jamf-cli pro report update-status --scan-failures --limit 50

# Profile and app deployment health
jamf-cli pro report profile-status
jamf-cli pro report app-status

# Fleet compliance and inventory
jamf-cli pro report device-compliance
jamf-cli pro report inventory-summary
jamf-cli pro report software-installs
jamf-cli pro report ea-results
```

#### `security` output sections

- **Security Summary** — encryption rate, Gatekeeper/SIP/firewall compliance percentages
- **Flagged Devices** — devices with security gaps (missing FileVault, firewall off, etc.)
- **OS Version Distribution** — count and percentage per OS version

#### `patch-status` flags

| Flag | Description |
|------|-------------|
| `--scan-failures` | Also fetch patch policy failure counts and device-level failure detail |

#### `update-status` flags

| Flag | Default | Description |
|------|---------|-------------|
| `--scan-failures` | false | Enrich error devices and failed plans with inventory details and plan events (API-expensive: fetches full computer and mobile inventory, plus one events call per failed plan) |
| `--limit` | smart | Max failures to enrich per table. `-1` (default): `max(10%, 100)`; `0`: all; `N`: explicit cap (random sample) |

Without `--scan-failures`, `update-status` returns summary tables only and prints a stderr hint if failures exist.

#### Report aggregation in `multi` mode

When running report commands via `multi`, output from all instances is **automatically aggregated**: summaries are combined and detail rows from each instance are merged into a single table with a profile column added. Use `--sequential` to see per-instance output instead.

```bash
# Aggregate patch compliance across all MSP instances
jamf-cli multi --filter 'pro-*' -- pro report patch-status

# See each instance's output separately
jamf-cli multi --filter 'pro-*' --sequential -- pro report security
```

### Device Actions

Device action commands live under `pro computers` and `pro mobile-devices`. They target devices by serial number, name, ID, group, or file — and include safety gates for destructive operations.

#### Computer actions

```bash
# Send a blank push to trigger check-in
jamf-cli pro comp blank-push --serial C02X1234

# Redeploy the Jamf management framework
jamf-cli pro comp redeploy-framework --serial C02X1234

# Force a Declarative Device Management sync
jamf-cli pro comp ddm-sync --serial C02X1234

# Renew the MDM profile
jamf-cli pro comp renew-mdm --serial C02X1234

# Remove the MDM profile (destructive)
jamf-cli pro comp remove-mdm --serial C02X1234 --yes

# Erase a computer (destructive)
jamf-cli pro comp erase --serial C02X1234 --yes

# Erase with a Find My PIN (from a JSON body file)
jamf-cli pro comp erase --serial C02X1234 --yes --body-file erase-body.json

# Print the JSON template for erase body
jamf-cli pro comp erase --scaffold

# Lock a computer (destructive)
jamf-cli pro comp lock --serial C02X1234 --yes --confirm-destructive

# Enable/disable Remote Desktop
jamf-cli pro comp enable-remote-desktop --serial C02X1234 --yes
jamf-cli pro comp disable-remote-desktop --serial C02X1234 --yes

# Restart a computer
jamf-cli pro comp restart --serial C02X1234 --yes

# Shut down a computer
jamf-cli pro comp shutdown --serial C02X1234 --yes

# Set or clear the Recovery Lock password (Apple Silicon / T2)
jamf-cli pro comp set-recovery-lock --serial C02X1234 --yes

# Flush failed MDM commands (safe default — does not affect pending commands)
jamf-cli pro comp flush-commands --serial C02X1234 --yes

# Flush both pending and failed commands
jamf-cli pro comp flush-commands --serial C02X1234 --status both --yes

# Flush failed commands from all members of a group
jamf-cli pro comp flush-commands --group "Problem Devices" --yes

# Preview without executing
jamf-cli pro comp flush-commands --serial C02X1234 --dry-run
```

#### Mobile device actions

```bash
# Erase a mobile device (destructive)
jamf-cli pro md erase --serial F4K3SER1AL --yes

# Unmanage a mobile device (destructive)
jamf-cli pro md unmanage --serial F4K3SER1AL --yes

# Restart a mobile device
jamf-cli pro md restart --serial F4K3SER1AL --yes

# Shut down a mobile device
jamf-cli pro md shutdown --serial F4K3SER1AL --yes

# Request an inventory update (Classic API — no modern equivalent)
jamf-cli pro md update-inventory --serial F4K3SER1AL --yes

# Lock a mobile device (destructive)
jamf-cli pro md lock --serial F4K3SER1AL --yes --confirm-destructive

# Clear the passcode
jamf-cli pro md clear-passcode --serial F4K3SER1AL --yes

# Enable/disable Lost Mode
jamf-cli pro md enable-lost-mode --serial F4K3SER1AL --yes
jamf-cli pro md disable-lost-mode --serial F4K3SER1AL --yes

# Play the Lost Mode sound
jamf-cli pro md play-lost-mode-sound --serial F4K3SER1AL --yes

# Clear the restrictions password
jamf-cli pro md clear-restrictions-password --serial F4K3SER1AL --yes

# Flush failed MDM commands (safe default — does not affect pending commands)
jamf-cli pro md flush-commands --serial F4GH5678 --yes

# Flush both pending and failed commands
jamf-cli pro md flush-commands --serial F4GH5678 --status both --yes

# Flush failed commands from all members of a group
jamf-cli pro md flush-commands --group "Problem iPads" --yes

# Preview without executing
jamf-cli pro md flush-commands --serial F4GH5678 --dry-run
```

#### Targeting flags

Exactly one targeting flag is required. They are mutually exclusive.

| Flag | Description |
|------|-------------|
| `--serial` | Target a single device by serial number |
| `--name` | Target a single device by name |
| `--id` | Target a single device by Jamf Pro ID |
| `--group` | Target all members of a smart or static group |
| `--from-file` | Target multiple devices from a file (one serial or ID per line; blank lines and `#` comments ignored) |

#### Bulk targeting

`--group` and `--from-file` enable bulk mode. All resolved devices are listed before execution.

```bash
# Blank push to all members of a group
jamf-cli pro comp blank-push --group "All Macs" --yes

# Redeploy framework from a file of serials
jamf-cli pro comp redeploy-framework --from-file devices.txt --yes
```

#### Safety gates for destructive bulk operations

Destructive actions (`erase`, `remove-mdm`, `unmanage`) in bulk mode require both `--yes` and `--confirm-destructive`:

```bash
# This will be blocked — --confirm-destructive is required for bulk erase
jamf-cli pro comp erase --group "Decommissioned" --yes
# ERROR: --confirm-destructive is required for bulk destructive operations

# This works
jamf-cli pro comp erase --group "Decommissioned" --yes --confirm-destructive

# Unmanage retired iPads
jamf-cli pro md unmanage --group "Retired iPads" --yes --confirm-destructive
```

#### Dry-run

```bash
# Preview what would happen without executing
jamf-cli pro comp erase --serial C02X1234 --dry-run
# → [dry-run] Would erase computer "Neil's MacBook" (serial: C02X1234, id: 42)
```

#### Flush MDM Command Queue

`flush-commands` removes pending and/or failed MDM commands from a device's queue. Available on both `computers` and `mobile-devices`.

| Flag | Description |
|------|-------------|
| `--status` | Commands to flush: `failed` (default), `pending`, or `both` |
| `--yes` | Skip confirmation prompt (required when `--no-input` is set) |
| `-n`, `--dry-run` | Preview without executing |

Targeting accepts `--serial`, `--name`, `--id`, or `--group`. `--from-file` is not supported — flush targets one device or one group per call.

`--status failed` (the default) is the safe option: it removes stuck commands without discarding commands that have not yet been attempted. Only use `pending` or `both` when you intend to clear the entire queue.

Group flush requires `--yes` — no interactive prompt is offered because the blast radius is too high.

```bash
# Flush failed commands from a computer (safe default)
jamf-cli pro comp flush-commands --serial C02X1234 --yes

# Flush both pending and failed from one computer
jamf-cli pro comp flush-commands --serial C02X1234 --status both --yes

# Flush failed commands from all members of a group
jamf-cli pro comp flush-commands --group "Problem Devices" --yes

# Same pattern for mobile devices
jamf-cli pro md flush-commands --serial F4GH5678 --yes
jamf-cli pro md flush-commands --group "Problem iPads" --yes
```

In CI/CD (`--no-input`), `--yes` is always required:

```bash
jamf-cli pro comp flush-commands --serial C02X1234 --no-input --yes
```

### Multi-Instance Commands

```bash
jamf-cli multi pro overview                                  # Interactive profile selection
jamf-cli multi --filter 'pro-*' -- pro comp list -o table    # Glob filter
jamf-cli multi --profiles a,b,c -- pro overview              # Explicit list
jamf-cli multi --from-file instances.txt -- pro comp list    # From file (names or URLs)
jamf-cli multi --filter 'pro-*' -- pro report patch-status   # Aggregated report across instances
jamf-cli multi --filter 'pro-*' --sequential -- pro overview # Per-instance output (no aggregation)
```

Report commands (`pro report *`) are automatically aggregated when run via `multi`: summaries are combined and detail rows from all instances are merged with a profile column. Use `--sequential` to disable aggregation and see each instance's output in sequence.

### Backup

`pro backup` exports all configuration objects from a Jamf Pro instance to a local directory. Each object is saved as an individual YAML or JSON file. Server-generated fields (IDs, timestamps) are stripped by default for clean version-control diffs. Partial failures are tolerated — failed objects are recorded in `_failures.yaml` and the backup continues.

```bash
# Export all resources to a directory
jamf-cli pro backup --output ./jamf-backup

# Export as JSON instead of YAML
jamf-cli pro backup --output ./jamf-backup --format json

# Export a subset of resources
jamf-cli pro backup --output ./jamf-backup --resources policies,scripts

# Retain server-generated IDs in output
jamf-cli pro backup --output ./jamf-backup --include-ids

# Control concurrency (default: 10)
jamf-cli pro backup --output ./jamf-backup --concurrency 5
```

#### Backup flags

| Flag | Default | Description |
|------|---------|-------------|
| `--output` | (required) | Destination directory |
| `--format` | `yaml` | Output format: `yaml` or `json` |
| `--resources` | (all) | Comma-separated resource filter (e.g., `policies,scripts`) |
| `--include-ids` | false | Retain server-generated IDs in output |
| `--concurrency` | `10` | Max parallel API requests |

### Diff

`diff` compares configuration objects between two sources. Each source can be a config profile name (live instance) or a local backup directory.

```bash
# Compare two live instances
jamf-cli diff --source staging --target production

# Compare a backup to a live instance
jamf-cli diff --source ./backup-2026-01 --target production

# Compare two backup directories
jamf-cli diff --source ./old-backup --target ./new-backup

# Filter to specific resource types
jamf-cli diff --source staging --target production --resources policies,scripts
```

Output shows `added`, `removed`, and `modified` resources. Modified entries include the field name, old value, and new value.

> **Note:** `diff` does not require auth when both sources are local backup directories. When either source is a profile name, auth resolves normally.

#### Diff flags

| Flag | Description |
|------|-------------|
| `--source` | Source: config profile name or backup directory path (required) |
| `--target` | Target: config profile name or backup directory path (required) |
| `--resources` | Comma-separated resource filter (e.g., `policies,scripts`) |

### Bulk

`pro bulk` performs bulk mutations across policies, computer groups, and MDM commands. Default behavior is dry-run — no changes are made unless `--yes` is provided.

#### Enable/disable policies

Filters are combined with AND logic. Within a repeatable flag, values use OR logic.

```bash
# Preview which policies match the filter
jamf-cli pro bulk enable-policies --category Security

# Enable matching policies
jamf-cli pro bulk enable-policies --category Security --yes

# Disable policies matching a name pattern
jamf-cli pro bulk disable-policies --name-pattern "Legacy*" --yes

# Filter by target scope (group, building, department, or all-computers)
jamf-cli pro bulk disable-policies --scope-group "Test Machines" --yes
jamf-cli pro bulk disable-policies --scope-building "London" --yes
jamf-cli pro bulk disable-policies --scope-department "IT" --yes
jamf-cli pro bulk enable-policies --all-computers --yes

# Filter by limitation or exclusion scope
jamf-cli pro bulk enable-policies --limit-network-segment "Corporate" --yes
jamf-cli pro bulk disable-policies --exclude-group "Dev Macs" --yes

# Combine filters — AND logic (must match all)
jamf-cli pro bulk disable-policies \
  --category "Legacy" \
  --scope-group "Test Machines" \
  --exclude-group "Exclude Always" \
  --yes
```

##### Scope filter flags

| Flag | Section | Description |
|------|---------|-------------|
| `--scope-group` | Target | Computer group in targets (repeatable) |
| `--scope-building` | Target | Building in targets (repeatable) |
| `--scope-department` | Target | Department in targets (repeatable) |
| `--all-computers` | Target | Scoped to all computers |
| `--limit-network-segment` | Limitations | Network segment in limitations (repeatable) |
| `--limit-user-group` | Limitations | User group in limitations (repeatable) |
| `--exclude-group` | Exclusions | Computer group in exclusions (repeatable) |
| `--exclude-building` | Exclusions | Building in exclusions (repeatable) |
| `--exclude-department` | Exclusions | Department in exclusions (repeatable) |

#### Add/remove from groups

```bash
# Add a list of computers to a group (dry-run)
jamf-cli pro bulk add-to-group --group "All Macs" --from-file serials.txt

# Execute
jamf-cli pro bulk add-to-group --group "All Macs" --from-file serials.txt --yes

# Remove from a group
jamf-cli pro bulk remove-from-group --group "Test Macs" --from-file serials.txt --yes
```

#### Send MDM command to a group

```bash
# Preview — no changes
jamf-cli pro bulk send-command --command BlankPush --group "All Macs"

# Execute
jamf-cli pro bulk send-command --command BlankPush --group "All Macs" --yes

# Destructive command (requires --confirm-destructive)
jamf-cli pro bulk send-command --command EraseDevice --group "Decommissioned" --yes --confirm-destructive
```

### Upload Commands

Files can be uploaded directly to Jamf Pro using the `upload` subcommand on the relevant resource.

#### Package upload

```bash
# Upload a package file
jamf-cli pro packages upload --file /path/to/app.pkg

# Upload with a custom display name
jamf-cli pro packages upload --file /path/to/app.pkg --name "My App 1.2"

# Upload to a specific category
jamf-cli pro packages upload --file /path/to/app.pkg --category-id 5

# Replace existing package with the same name (skip confirmation)
jamf-cli pro packages upload --file /path/to/app.pkg --yes
```

#### Script upload

```bash
# Upload a script file
jamf-cli pro scripts upload --file /path/to/myscript.sh

# Upload with a custom name and execution priority
jamf-cli pro scripts upload --file /path/to/myscript.sh --name "Deploy Agent" --priority BEFORE

# Replace existing script with the same name
jamf-cli pro scripts upload --file /path/to/myscript.sh --yes
```

#### Configuration profile upload

```bash
# Upload a macOS configuration profile (.mobileconfig)
jamf-cli pro classic-macos-config-profiles upload --file /path/to/profile.mobileconfig

# Upload a mobile device configuration profile
jamf-cli pro classic-mobile-config-profiles upload --file /path/to/profile.mobileconfig

# Upload with a custom name (defaults to filename without extension)
jamf-cli pro classic-macos-config-profiles upload --file /path/to/profile.mobileconfig --name "Wi-Fi Settings"

# Replace existing profile with the same name
jamf-cli pro classic-macos-config-profiles upload --file /path/to/profile.mobileconfig --yes
```

### New MDM Commands

v1.7.0 adds additional MDM commands via the Jamf Pro API:

#### Computer settings & admin password

```bash
# Configure device settings (bluetooth, timezone, software update cadence)
jamf-cli pro comp settings --serial C02X1234 --yes

# Set the auto admin password (LAPS) — password via --password-file or interactive prompt
jamf-cli pro comp set-auto-admin-password --serial C02X1234 --password-file /path/to/pw --yes
```

#### Mobile device commands

```bash
# Device settings (default browser, bluetooth, device name, roaming, timezone, etc.)
jamf-cli pro md settings --serial F4K3SER1AL --yes

# AirPlay mirroring
jamf-cli pro md request-mirroring --serial F4K3SER1AL --yes
jamf-cli pro md stop-mirroring --serial F4K3SER1AL --yes

# eSIM management
jamf-cli pro md refresh-cellular-plans --serial F4K3SER1AL --yes

# App Store
jamf-cli pro md apply-redemption-code --serial F4K3SER1AL --yes

# Shared iPad user management
jamf-cli pro md delete-user --serial F4K3SER1AL --yes
jamf-cli pro md log-out-user --serial F4K3SER1AL --yes
jamf-cli pro md unlock-user-account --serial F4K3SER1AL --yes
```

### Utility Commands

```bash
jamf-cli config list --status              # List profiles with health check
jamf-cli config show                       # Show resolved configuration
jamf-cli pro setup                         # Bootstrap OAuth2 credentials
jamf-cli platform setup                    # Configure platform gateway profile
jamf-cli completion install                # Install shell completions
jamf-cli version                           # Print version info
```

## Platform API Commands (Beta)

Platform API commands are available when using platform gateway authentication (`auth-method: platform`). They live under the `pro` namespace and appear in the "Platform:" help group. All Platform API commands require a platform gateway profile — see [[Setup Guide#Jamf Pro Quick Start — Platform Gateway (Recommended)]].

> **Note:** The Platform API is currently in **beta**. See the [Platform API documentation](https://developer.jamf.com/platform-api/reference/getting-started-with-platform-api) for details.

Platform commands are always visible in `pro --help`, but return a clear error with setup instructions when platform auth is not configured.

### Blueprints (`bp`)

Manage deployment blueprints — define configurations and deploy them to device groups.

```bash
# List all blueprints
jamf-cli pro bp list
jamf-cli pro bp list --sort name:asc --search "staging"

# Get a blueprint by name
jamf-cli pro bp get "macOS Standard"

# Create or update a blueprint
jamf-cli pro bp apply --from-file blueprint.json --yes

# Print a JSON scaffold template
jamf-cli pro bp apply --scaffold

# Export a blueprint (round-trippable to apply)
jamf-cli pro bp export "macOS Standard" -o yaml > blueprint.yaml

# Clone a blueprint
jamf-cli pro bp clone "macOS Standard" "macOS Standard - Test"

# Deploy / undeploy
jamf-cli pro bp deploy "macOS Standard"
jamf-cli pro bp undeploy "macOS Standard"

# Get deployment status report
jamf-cli pro bp report "macOS Standard"

# Delete a blueprint
jamf-cli pro bp delete "macOS Standard" --yes
```

#### Blueprint Scope Management

```bash
# List device groups in a blueprint's scope (by name or ID)
jamf-cli pro bp scope list "macOS Standard"
jamf-cli pro bp scope list --name "macOS Standard"

# Add device groups to scope
jamf-cli pro bp scope add "macOS Standard" --device-group "All Macs"
jamf-cli pro bp scope add --name "macOS Standard" --device-group "All Macs"

# Remove device groups from scope
jamf-cli pro bp scope remove "macOS Standard" --device-group "Test Devices"
```

#### Blueprint Components

Blueprint components are the DDM declarations that make up a blueprint step. Each component has a unique identifier (e.g. `com.jamf.ddm.passcode-settings`).

```bash
# List all available components
jamf-cli pro bp components list

# Get a component's current API definition by identifier
jamf-cli pro bp components get "com.jamf.ddm.passcode-settings"

# Print a ready-to-use JSON scaffold for a component (no auth required)
# Accepts full identifiers or short names
jamf-cli pro bp components scaffold passcode-settings
jamf-cli pro bp components scaffold com.jamf.ddm.software-update-settings

# Convert a .mobileconfig file to a configuration-profile component
jamf-cli pro bp components configuration-profile --from-file profile.mobileconfig

# Download an existing profile from Jamf Pro and convert it
jamf-cli pro bp components configuration-profile --name "My Restrictions"
jamf-cli pro bp components configuration-profile --name "Managed Restrictions" --type mobile

# Strip Apple default values before converting (reduces noise from UI-generated profiles)
jamf-cli pro bp components configuration-profile --from-file profile.mobileconfig --strip-defaults

# Convert a raw preference domain plist to a configuration-profile component
jamf-cli pro bp components configuration-profile-plist \
  --from-file com.apple.dock.plist --payload-type com.apple.dock
```

#### Import Classic Profile as Blueprint

`import-profile` downloads a Classic API configuration profile from Jamf Pro, automatically converts compatible payloads to native DDM components, and creates a blueprint. This is the fastest path from a legacy mobileconfig to a modern DDM blueprint.

```bash
# Import a macOS config profile (DDM conversion happens automatically)
jamf-cli pro bp import-profile "Passcode Policy"

# Import a mobile device config profile
jamf-cli pro bp import-profile "Managed Restrictions" --type mobile

# Override the blueprint name
jamf-cli pro bp import-profile "FileVault Settings" --blueprint-name "FV Blueprint"

# Strip Apple defaults from payloads (useful for profiles with many UI-set keys)
jamf-cli pro bp import-profile "My Restrictions" --strip-defaults

# Skip DDM conversion — wrap everything in a single configuration-profile component
jamf-cli pro bp import-profile "My Restrictions" --legacy

# Include payload types not natively supported by the Platform API
jamf-cli pro bp import-profile "My Restrictions" --include-unsupported
```

**Supported DDM conversions** (automatically applied when payloads are detected):

| Legacy Payload | DDM Component |
|---|---|
| `com.apple.mobiledevice.passwordpolicy` | `com.jamf.ddm.passcode-settings` |
| `com.apple.applicationaccess` (safari keys) | `com.jamf.ddm.safari-settings` |
| `com.apple.applicationaccess` (deferral keys) | `com.jamf.ddm.software-update-settings` |
| `com.apple.applicationaccess` (RSR keys) | `com.jamf.ddm.software-update-settings` |
| `com.apple.SoftwareUpdate` | `com.jamf.ddm.software-update-settings` |

Payloads without a DDM mapping are wrapped in a `com.jamf.ddm-configuration-profile` component. Scope is carried over (target device groups only — individual computers, buildings, departments, limitations, and exclusions are not importable to blueprints).

### Compliance Benchmarks (`cb`)

Manage mSCP (macOS Security Compliance Project) compliance benchmarks. Create benchmarks from baselines, monitor rule compliance, and drill into per-device results.

```bash
# List available mSCP baselines (starting point for new benchmarks)
jamf-cli pro cb baselines

# List all benchmarks
jamf-cli pro cb list

# Get a benchmark by title
jamf-cli pro cb get "CIS macOS 15"

# Create a benchmark from a portable JSON/YAML file (group names, not IDs)
jamf-cli pro cb apply --from-file benchmark.json
jamf-cli pro cb apply --from-file benchmark.yaml

# Print a JSON scaffold template for the input format
jamf-cli pro cb apply --scaffold

# Generate a scaffold pre-populated with all rules from a specific baseline
# (pass the baseline ID from 'baselines' list)
jamf-cli pro cb apply --scaffold-from-baseline "<baseline-id>"

# Export a benchmark as portable JSON/YAML (group IDs replaced with names)
jamf-cli pro cb export "CIS macOS 15"
jamf-cli pro cb export "CIS macOS 15" -o yaml > benchmark.yaml

# Clone a benchmark with a new title
jamf-cli pro cb clone "CIS macOS 15" "CIS macOS 15 - Staging"

# Clone and override target device groups
jamf-cli pro cb clone "CIS macOS 15" "CIS macOS 15 - Test" \
  --computer-group "Test Devices"

# Delete a benchmark
jamf-cli pro cb delete "CIS macOS 15" --yes

# List rules for a baseline
jamf-cli pro cb rules "CIS macOS 15 Baseline"

# Show per-rule compliance stats
jamf-cli pro cb stats "CIS macOS 15"

# Drill into device results for a specific rule
jamf-cli pro cb device-results "CIS macOS 15" rule-id-here

# Show overall compliance percentage
jamf-cli pro cb compliance "CIS macOS 15"
```

> **Note:** Benchmarks cannot be updated after creation — `apply` is create-only. To modify a benchmark, export it, delete the old one, edit the exported file, and re-apply. Use `clone` to copy an existing benchmark with a new title. `export` produces a portable format where device group IDs are replaced with names, making the output safe to apply to a different instance.

### Platform Devices (`pdev`)

Unified device inventory and management via the Platform API. Devices are identified by UUID or serial number — serial numbers are auto-detected (UUIDs contain hyphens, serials don't).

```bash
# List all devices
jamf-cli pro pdev list
jamf-cli pro pdev list --sort name:asc --filter "osType==MACOS"

# Get a device by serial number or UUID
jamf-cli pro pdev get C02X1234
jamf-cli pro pdev get "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

# Update device attributes
jamf-cli pro pdev update C02X1234 --from-file device-update.json

# Delete a device (destructive)
jamf-cli pro pdev delete C02X1234 --yes

# List installed applications
jamf-cli pro pdev apps C02X1234

# List group memberships
jamf-cli pro pdev groups C02X1234

# List devices for a user
jamf-cli pro pdev user user-id-here

# Device actions (destructive — require --yes)
jamf-cli pro pdev check-in C02X1234 --yes
jamf-cli pro pdev erase C02X1234 --yes
jamf-cli pro pdev restart C02X1234 --yes
jamf-cli pro pdev shutdown C02X1234 --yes
jamf-cli pro pdev unmanage C02X1234 --yes
```

### Platform Device Groups (`pdg`)

Manage device groups via the Platform API. Static groups support member management; smart groups are defined by filter criteria.

```bash
# List all device groups
jamf-cli pro pdg list
jamf-cli pro pdg list --sort name:asc

# Get a device group by name
jamf-cli pro pdg get "All macOS Devices"

# Create or update a device group
jamf-cli pro pdg apply --from-file group.json --yes

# Print a JSON scaffold template
jamf-cli pro pdg apply --scaffold

# Export a group (round-trippable to apply)
jamf-cli pro pdg export "All macOS Devices" -o yaml

# Delete a device group
jamf-cli pro pdg delete "Test Group" --yes

# List group members
jamf-cli pro pdg members "All macOS Devices"

# Add/remove members from a static group
jamf-cli pro pdg add-members "Manual Group" --from-file device-ids.json
jamf-cli pro pdg remove-members "Manual Group" --from-file device-ids.json
```

### DDM Reports (`ddm`)

Declarative Device Management reporting — check declaration deployment status across your fleet.

```bash
# Get the declaration report for a specific device (by serial or UUID)
jamf-cli pro ddm device C02X1234

# List devices reporting a specific declaration
jamf-cli pro ddm declaration "com.apple.configuration.passcode" --sort deviceName:asc

# List devices with failed/invalid declarations and error reasons
jamf-cli pro ddm errors "com.apple.configuration.passcode"
```

### Platform Reports

Report commands that aggregate Platform API data. These nest under `pro report` alongside existing Pro reports.

```bash
# Blueprint deployment status across all blueprints
jamf-cli pro report blueprint-status

# Per-rule compliance stats for a benchmark
jamf-cli pro report compliance-rules "CIS macOS 15"

# Non-compliant devices for a benchmark
jamf-cli pro report compliance-devices "CIS macOS 15"

# DDM declaration health across all devices
jamf-cli pro report ddm-status
```

### Platform Audit Checks

When platform gateway auth is active, `pro audit` automatically includes platform-specific checks:

```bash
# Run all audit checks (includes platform when configured)
jamf-cli pro audit

# Run only platform checks
jamf-cli pro audit --checks platform
```

Platform checks include: undeployed blueprints, deployment failures, stale blueprints, benchmark updates needed, monitor-only benchmarks, empty platform scope, and failed DDM declarations.

## Classic API Commands

Resources that have no modern API equivalent are available via the Classic API (`/JSSResource/`). All classic commands use the `classic-` prefix.

Classic resources support standard actions (`list`, `get`, `create`, `update`, `delete`) with `--name` for name-based lookups, and `apply` for name-based upsert where available. Some read-only resources (e.g., `classic-accounts`, `classic-computer-history`) only support `list` and `get`.

Common classic command areas include computer management, mobile device management, policies, configuration profiles, packages, patch management, network segments, printers, removable MAC addresses, and administration. Run `jamf-cli commands -o table` to see the full list.

### Removable MAC Addresses (Classic API)

```bash
# List all removable MAC address entries
jamf-cli pro classic-removable-mac-addresses list

# Get a specific entry by ID
jamf-cli pro classic-removable-mac-addresses get 1

# Get by name
jamf-cli pro classic-removable-mac-addresses get --name "Corporate Dock"

# Create or update by name
cat entry.xml | jamf-cli pro classic-removable-mac-addresses apply --yes

# Delete by name
jamf-cli pro classic-removable-mac-addresses delete --name "Old Dock" --yes
```

## Jamf Protect Commands

Jamf Protect commands live under the `protect` namespace. All Protect resources are referenced **by name** (not by ID). Like Jamf Pro, Protect resources use `apply` as an idempotent upsert — it creates the resource if it does not exist or updates it if it does. The `export` action produces clean JSON or YAML output suitable for round-tripping back through `apply`.

```
jamf-cli protect <resource> <action> [flags]
```

### Protect Aliases

| Command | Alias |
|---------|-------|
| `removable-storage-control-sets` | `rscs` |
| `unified-logging-filters` | `ulf` |
| `exception-sets` | `es` |
| `analytic-sets` | `as` |
| `action-configs` | `ac` |
| `custom-prevent-lists` | `cpl` |
| `api-clients` | `apic` |
| `config-freeze` | `cf` |
| `computers` | `comp` |
| `data-forwarding` | `df` |
| `data-retention` | `dr` |
| `audit-logs` | `al` |
| `insights` | `ins` |

```bash
jamf-cli protect rscs list       # same as: jamf-cli protect removable-storage-control-sets list
jamf-cli protect ulf list         # same as: jamf-cli protect unified-logging-filters list
jamf-cli protect es list          # same as: jamf-cli protect exception-sets list
```

### Overview

The `overview` command fetches data from all Protect API endpoints in parallel and displays a consolidated summary of your Jamf Protect instance:

- **Endpoints** — Computer count
- **Security Configuration** — Plans, analytics, analytic sets, exception sets, action configs, telemetry configs, USB control sets, custom prevent lists, unified logging filters
- **Alerts** — Alert counts by status (New, InProgress, Resolved, AutoResolved)
- **CIS Compliance** — Fleet CIS compliance score (today's score from Insights)
- **Organization** — Config freeze status, data forwarding destinations, identity connections
- **Access** — Roles

```bash
jamf-cli protect overview              # table format
jamf-cli protect overview -o json      # JSON for scripting
```

### Plans

Plans define the security configuration applied to groups of endpoints. Each plan ties together analytic sets, exception sets, action configs, telemetry settings, and USB control rules.

```bash
# List all plans
jamf-cli protect plans list

# Get a plan by name
jamf-cli protect plans get "Default Plan"

# Get full plan detail in JSON
jamf-cli protect plans get "Default Plan" -o json

# Export a plan (strips server-only fields, suitable for re-import)
jamf-cli protect plans export "Default Plan"

# Create or update a plan from a JSON file
jamf-cli protect plans apply --from-file plan.json

# Create or update from stdin (skip confirmation with --yes)
cat plan.json | jamf-cli protect plans apply --yes

# Delete a plan
jamf-cli protect plans delete "Test Plan" --yes

# Download the configuration profile (.mobileconfig) for a plan
jamf-cli protect plans config-profile "Default Plan"

# Download a signed profile, excluding the PPPC payload
jamf-cli protect plans config-profile "Default Plan" --sign --no-pppc

# Save the configuration profile to a specific path
jamf-cli protect plans config-profile "Default Plan" -O /tmp/protect.mobileconfig
```

### config-profile flags

| Flag | Description |
|------|-------------|
| `-O`, `--output` | Output file path (default: `<plan-name>.mobileconfig`) |
| `--sign` | Cryptographically sign the profile |
| `--no-pppc` | Exclude Privacy Preferences (PPPC) payload |
| `--no-token` | Exclude bootstrap token payload |
| `--no-ca` | Exclude root CA certificate payload |
| `--no-csr` | Exclude CSR certificate payload |
| `--no-websocket` | Exclude websocket authorizer key payload |
| `--no-system-extension` | Exclude system extension payload |
| `--no-service-management` | Exclude service management (login items) payload |
| `--no-xpc` | Exclude XPC configuration from token |
| `--no-keychain-client-id` | Exclude keychain client ID from token |

### Computers (`comp`)

```bash
# List all computers enrolled in Jamf Protect
jamf-cli protect comp list

# List computers in table format
jamf-cli protect comp list -o table

# Get a computer by hostname or serial number
jamf-cli protect comp get "MacBook-Pro.local"
jamf-cli protect comp get "C02X1234ABCD"

# Get full computer detail in JSON
jamf-cli protect comp get "MacBook-Pro.local" -o json

# Delete a computer (removes enrollment record)
jamf-cli protect comp delete "MacBook-Pro.local" --yes

# Assign a plan to a computer
jamf-cli protect comp set-plan "MacBook-Pro.local" "Production Plan"

# Update a computer's label and/or tags
jamf-cli protect comp update "MacBook-Pro.local" --label "Finance Team"
jamf-cli protect comp update "MacBook-Pro.local" --tags "floor3,building-a"
```

### Analytics

Analytics are the detection rules that Jamf Protect evaluates on endpoints. The CLI supports full CRUD, plus YAML import/export for compatibility with the [jamf/jamfprotect](https://github.com/jamf/jamfprotect) community repository.

```bash
# List all analytics
jamf-cli protect analytics list

# Get an analytic by name
jamf-cli protect analytics get "Suspicious Login"

# Export an analytic to YAML (community schema)
jamf-cli protect analytics export "Suspicious Login"

# Export to YAML and save to a file
jamf-cli protect analytics export "Suspicious Login" > suspicious-login.yaml

# Create or update an analytic from JSON
jamf-cli protect analytics apply --from-file analytic.json

# Import a single YAML file
jamf-cli protect analytics import --file suspicious-login.yaml

# Import a directory of YAML files (creates new, updates existing)
jamf-cli protect analytics import --dir ./analytics/

# Delete an analytic
jamf-cli protect analytics delete "Old Rule" --yes
```

> **Note:** The `import` command uses the community YAML schema from the [jamf/jamfprotect](https://github.com/jamf/jamfprotect) repository. Existing analytics (matched by name) are updated; new analytics are created.

### Analytic Sets (`as`)

Analytic sets group analytics together for assignment to plans.

```bash
# List all analytic sets
jamf-cli protect as list

# Get an analytic set by name
jamf-cli protect as get "macOS Threat Detection"

# Export an analytic set
jamf-cli protect as export "macOS Threat Detection"

# Create or update an analytic set
jamf-cli protect as apply --from-file set.json --yes

# Add an analytic to a set
jamf-cli protect as add-analytic "macOS Threat Detection" --analytic "Suspicious Login"

# Remove an analytic from a set
jamf-cli protect as remove-analytic "macOS Threat Detection" --analytic "Old Rule"

# Delete an analytic set
jamf-cli protect as delete "Test Set" --yes
```

### Exception Sets (`es`)

Exception sets define exclusions applied to analytics, reducing false positives.

```bash
# List all exception sets
jamf-cli protect es list

# Get an exception set by name
jamf-cli protect es get "Developer Tools"

# Export an exception set
jamf-cli protect es export "Developer Tools"

# Create or update an exception set
jamf-cli protect es apply --from-file exceptions.json --yes

# Add a path exception to a set
jamf-cli protect es add-exception "Developer Tools" \
  --type Path \
  --value "/usr/local/bin/my-tool" \
  --ignore-activity IGNORE_ACTIVITIES

# Remove an exception from a set
jamf-cli protect es remove-exception "Developer Tools" \
  --type Path \
  --value "/usr/local/bin/my-tool"

# Delete an exception set
jamf-cli protect es delete "Stale Exceptions" --yes
```

### add-exception flags

| Flag | Description |
|------|-------------|
| `--type` | Exception type (e.g., `Path`) (required) |
| `--value` | Exception value (e.g., `/usr/bin/foo`) (required) |
| `--ignore-activity` | Ignore activity setting (e.g., `IGNORE_ACTIVITIES`) |

### Removable Storage Control Sets (`rscs`)

USB/removable storage control sets define rules governing how external storage devices are mounted.

```bash
# List all removable storage control sets
jamf-cli protect rscs list

# Get a set by name
jamf-cli protect rscs get "Corporate USB Policy"

# Export a set
jamf-cli protect rscs export "Corporate USB Policy"

# Create or update a set
jamf-cli protect rscs apply --from-file usb-policy.json --yes

# Add a vendor rule to block all USB storage
jamf-cli protect rscs add-rule "Corporate USB Policy" \
  --type vendor \
  --mount-action Prevented \
  --vendors "SanDisk,Kingston"

# Add an encryption rule to allow only encrypted volumes
jamf-cli protect rscs add-rule "Corporate USB Policy" \
  --type encryption \
  --mount-action ReadWrite

# Remove a rule by type
jamf-cli protect rscs remove-rule "Corporate USB Policy" --type vendor

# Delete a set
jamf-cli protect rscs delete "Test Policy" --yes
```

### add-rule flags

| Flag | Description |
|------|-------------|
| `--type` | Rule type: `vendor`, `serial`, `product`, `encryption` (required) |
| `--mount-action` | Mount action: `ReadWrite`, `ReadOnly`, `Prevented` (required) |
| `--apply-to` | Apply to: `All`, `Encrypted`, `Unencrypted` (default: `All`) |
| `--vendors` | Comma-separated vendor identifiers (for vendor rules) |
| `--serials` | Comma-separated serial numbers (for serial rules) |
| `--yes` | Skip confirmation when replacing an existing rule of the same type |

### Action Configs (`ac`)

Action configurations define what happens when an analytic triggers a detection — e.g., alerts, notifications, or webhook integrations.

```bash
# List all action configurations
jamf-cli protect ac list

# Get an action configuration by name
jamf-cli protect ac get "Alert Config"

# Export an action configuration
jamf-cli protect ac export "Alert Config"

# Create or update an action configuration
jamf-cli protect ac apply --from-file action-config.json --yes

# Delete an action configuration
jamf-cli protect ac delete "Old Config" --yes
```

### Telemetry

Telemetry configurations control which endpoint telemetry data Jamf Protect collects — log files, performance metrics, file hashing, and Endpoint Security events.

```bash
# List all telemetry configurations
jamf-cli protect telemetry list

# Get a telemetry configuration by name
jamf-cli protect telemetry get "Standard Telemetry"

# Export a telemetry configuration
jamf-cli protect telemetry export "Standard Telemetry"

# Create or update a telemetry configuration
jamf-cli protect telemetry apply --from-file telemetry.json --yes

# Delete a telemetry configuration
jamf-cli protect telemetry delete "Test Config" --yes
```

### Custom Prevent Lists (`cpl`)

Custom prevent lists let you block specific hashes, paths, or other indicators.

```bash
# List all custom prevent lists
jamf-cli protect cpl list

# Get a prevent list by name
jamf-cli protect cpl get "Blocked Hashes"

# Export a prevent list
jamf-cli protect cpl export "Blocked Hashes"

# Create or update from a JSON file
jamf-cli protect cpl apply --from-file prevent-list.json --yes

# Create or update from inline flags
jamf-cli protect cpl apply \
  --name "Blocked Hashes" \
  --type HASH \
  --list "abc123,def456,789ghi"

# Delete a prevent list
jamf-cli protect cpl delete "Old List" --yes
```

### Unified Logging Filters (`ulf`)

Unified logging filters collect entries from the macOS Unified Logging system matching a predicate expression.

```bash
# List all unified logging filters
jamf-cli protect ulf list

# Get a filter by name
jamf-cli protect ulf get "Auth Events"

# Export a filter to YAML (community schema)
jamf-cli protect ulf export "Auth Events"

# Create or update a filter from JSON
jamf-cli protect ulf apply --from-file filter.json --yes

# Import a single YAML file
jamf-cli protect ulf import --file auth-events.yaml

# Import a directory of YAML files (creates new, updates existing)
jamf-cli protect ulf import --dir ./ulf-filters/

# Delete a filter
jamf-cli protect ulf delete "Old Filter" --yes
```

> **Note:** Like analytics, the `import` command uses the community YAML schema. Existing filters (matched by name) are updated; new filters are created.

### Roles

Roles define access permissions for users, groups, and API clients in Jamf Protect.

```bash
# List all roles
jamf-cli protect roles list

# Get a role by name
jamf-cli protect roles get "Analyst"

# Export a role
jamf-cli protect roles export "Analyst"

# Create or update a role
jamf-cli protect roles apply --from-file role.json --yes

# Delete a role
jamf-cli protect roles delete "Temp Role" --yes
```

### Users

```bash
# List all users
jamf-cli protect users list

# Get a user by email
jamf-cli protect users get admin@company.com

# Export a user
jamf-cli protect users export admin@company.com

# Create or update a user
jamf-cli protect users apply --from-file user.json --yes

# Delete a user
jamf-cli protect users delete admin@company.com --yes
```

### Groups

```bash
# List all groups
jamf-cli protect groups list

# Get a group by name
jamf-cli protect groups get "Security Analysts"

# Export a group
jamf-cli protect groups export "Security Analysts"

# Create or update a group
jamf-cli protect groups apply --from-file group.json --yes

# Delete a group
jamf-cli protect groups delete "Old Group" --yes
```

### API Clients (`apic`)

```bash
# List all API clients
jamf-cli protect apic list

# Get an API client by name
jamf-cli protect apic get "CI Pipeline"

# Export an API client
jamf-cli protect apic export "CI Pipeline"

# Create or update an API client
jamf-cli protect apic apply --from-file api-client.json --yes

# Delete an API client
jamf-cli protect apic delete "Unused Client" --yes
```

### Data Forwarding (`df`)

Data forwarding is a singleton configuration controlling where Protect sends event data (S3, Sentinel, etc.).

```bash
# Get current data forwarding settings
jamf-cli protect df get

# Update data forwarding settings
jamf-cli protect df update --from-file data-forwarding.json
cat data-forwarding.json | jamf-cli protect df update
```

### Data Retention (`dr`)

Data retention is a singleton configuration controlling how long Protect stores event data.

```bash
# Get current data retention settings
jamf-cli protect dr get

# Update data retention settings
jamf-cli protect dr update --from-file data-retention.json
```

### Downloads

Download installer packages, configuration profiles, and certificates from your Protect tenant.

```bash
# Show download metadata (version, URLs, availability)
jamf-cli protect downloads summary

# Download the Jamf Protect installer package
jamf-cli protect downloads installer

# Download to a specific path
jamf-cli protect downloads installer -O /tmp/JamfProtect.pkg

# Download the uninstaller package
jamf-cli protect downloads uninstaller

# Download configuration profiles
jamf-cli protect downloads pppc-profile
jamf-cli protect downloads tamper-prevention-profile

# Download certificates
jamf-cli protect downloads root-ca
jamf-cli protect downloads csr
jamf-cli protect downloads websocket-auth
```

### Config Freeze (`cf`)

Config freeze prevents changes to the Protect configuration from the console.

```bash
# Get config freeze status
jamf-cli protect cf get

# Enable config freeze
jamf-cli protect cf enable

# Disable config freeze
jamf-cli protect cf disable
```

### Connections

Identity provider connections are read-only.

```bash
# List all identity provider connections
jamf-cli protect connections list
```

### Auth Utilities

```bash
# Print a valid Jamf Protect access token (auto-refreshes if expired)
jamf-cli protect auth token
```

Useful for debugging API calls with `curl` or feeding a token into another tool without managing the OAuth2 flow yourself.

### Alerts (`al`)

View and manage Jamf Protect security alerts.

```bash
# List all alerts
jamf-cli protect alerts list
jamf-cli protect al list

# Get an alert by UUID
jamf-cli protect alerts get "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

# Show alert counts by status
jamf-cli protect alerts status-counts

# Bulk-update alert status (New, InProgress, or Resolved)
jamf-cli protect alerts update-status \
  --uuid "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" \
  --uuid "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy" \
  --status Resolved
```

### Insights (`ins`)

CIS benchmark insights track per-control compliance across your fleet.

```bash
# List all CIS benchmark insights
jamf-cli protect insights list
jamf-cli protect ins list

# Enable or disable an insight by label
jamf-cli protect insights enable "CIS 1.1 Software Updates"
jamf-cli protect insights disable "CIS 5.2.3 Password Policy"

# List computers affected by a specific insight
jamf-cli protect insights computers "CIS 1.1 Software Updates"

# Get today's fleet CIS compliance score
jamf-cli protect insights compliance-score

# Get historical compliance score for a specific date
jamf-cli protect insights compliance-score --date 2026-03-12
```

### Audit Logs (`al`)

> **Note:** Both `audit-logs` and `alerts` share the `al` alias — use the full command name when the context is ambiguous.

View the Jamf Protect audit log — records of API operations, user actions, and configuration changes.

```bash
# List audit logs (defaults to last 7 days)
jamf-cli protect audit-logs list

# Filter by date range (RFC3339 format, max 7-day window)
jamf-cli protect audit-logs list \
  --start 2026-04-06T00:00:00Z \
  --end 2026-04-13T00:00:00Z

# Machine-readable output for log ingestion
jamf-cli protect audit-logs list -o json --no-input
```

### Permissions

Show the RBAC permissions granted to the current API client.

```bash
# List read and write permissions for the authenticated API client
jamf-cli protect permissions
jamf-cli protect permissions -o json
```

Useful for verifying that your API client has the correct privileges before running commands that require specific permissions.

### The `apply` Pattern

All Protect write commands use `apply` as an idempotent upsert. The resource is matched by name:

- **Not found** — creates a new resource
- **Found** — prompts for confirmation, then replaces the existing resource

```bash
# From a file
jamf-cli protect plans apply --from-file plan.json

# From stdin
cat plan.json | jamf-cli protect plans apply

# Skip confirmation on replace
jamf-cli protect plans apply --from-file plan.json --yes

# Print a JSON scaffold template (no auth required, available on all Protect apply commands)
jamf-cli protect plans apply --scaffold
jamf-cli protect analytics apply --scaffold
jamf-cli protect analytic-sets apply --scaffold
```

Input accepts both JSON and YAML. The CLI tries JSON first, then falls back to YAML parsing.

### Export/Apply Round-Trip

Every resource that supports `export` produces output that can be piped directly back into `apply`. This enables backup, migration, and configuration-as-code workflows.

```bash
# Round-trip: export from one tenant, import to another
jamf-cli protect plans export "Default Plan" \
  | jamf-cli protect plans apply --yes -p protect-staging

# Export an analytic to YAML, edit, then re-import
jamf-cli protect analytics export "Suspicious Login" > rule.yaml
# ... edit rule.yaml ...
jamf-cli protect analytics apply --from-file rule.yaml --yes
```

## Full Command List

The CLI has 130+ Jamf Pro commands and 20+ Jamf Protect commands. Rather than maintaining a static list here, use the built-in `commands` subcommand to get the current catalog directly from the binary:

```bash
# See all available commands in a table
jamf-cli commands -o table

# Include aliases and flags
jamf-cli commands -o table --wide

# Machine-readable for scripting
jamf-cli commands -o json

# Filter with standard tools
jamf-cli commands -o json | jq '.[] | select(.command | startswith("classic-"))'
```

For detailed usage of any command, append `--help`:

```bash
jamf-cli pro computers --help           # See all computer actions
jamf-cli pro comp list --help           # See flags for computer list
jamf-cli pro classic-policies --help    # See all classic policy actions
jamf-cli protect plans --help           # See all plan actions
jamf-cli protect analytics --help       # See all analytic actions
```
