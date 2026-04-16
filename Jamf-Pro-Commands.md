# Jamf Pro Commands

Jamf Pro commands live under the `pro` namespace. For shared CLI patterns (apply, scaffold, pagination, patch, dry-run, destructive ops), see [[CLI Patterns]].

```
jamf-cli pro &lt;resource&gt; &lt;action&gt; [flags]
```

## Aliases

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

```bash
jamf-cli pro computers list          # same as: jamf-cli pro comp list
jamf-cli pro mobile-devices list -o table   # same as: jamf-cli pro md list -o table
jamf-cli pro scripts list           # same as: jamf-cli pro scr list
```

## Overview

The `overview` command fetches data from ~39 API endpoints in parallel and displays a consolidated summary of your Jamf Pro instance. When platform gateway auth is active, it also includes Platform API data.

- **Health &amp; Alerts** -- Active alerts, server health, SLASA/CSA scopes
- **Instance** -- Server URL, Jamf Pro version, gateway URL (platform auth)
- **Fleet** -- Managed/unmanaged computer and mobile device counts, check-in frequency
- **Enrollment &amp; Certificates** -- ADE instances with per-instance token expiry, VPP locations with per-location token expiry, APNs certificate status, MDM auto-renewal, DEP sync status, prestages
- **Configuration** -- Policies, config profiles, packages, scripts, patch titles, App Installers, eBooks, webhooks
- **Organization** -- Sites, buildings, departments, categories, computer smart/static groups, mobile smart/static groups, static user groups
- **Features** -- SSO (SAML + Admin), volume purchasing, DEP, cloud deployments, patch management, SMTP

```bash
jamf-cli pro overview              # table format
jamf-cli pro overview -o json      # JSON for scripting
```

## Computers (`comp`)

```bash
jamf-cli pro computers list --all -o table          # List all computers
jamf-cli pro computers list --sort name:asc         # Sorted by name
jamf-cli pro computers get 42 -o json               # Get a single computer by ID
jamf-cli pro computers get --name "Neil's MacBook"  # Get by name
jamf-cli pro computers get --serial C02X1234        # Get by serial number
jamf-cli pro computers list --field name             # Just the names
```

## Mobile Devices (`md`)

```bash
jamf-cli pro mobile-devices list --all -o table            # List all mobile devices
jamf-cli pro mobile-devices get 7                          # Get a single device by ID
jamf-cli pro mobile-devices get --serial F4K3SER1AL        # Get by serial number
```

## Scripts (`scr`)

```bash
jamf-cli pro scripts list -o table                 # List scripts
jamf-cli pro scripts get 15 -o json                # Get a script by ID
jamf-cli pro scripts create --scaffold > s.json    # Generate template, edit, then create
cat s.json | jamf-cli pro scripts create
jamf-cli pro scripts delete 15 --yes               # Delete a script
```

## Buildings (`bld`), Categories (`cat`), Departments (`dept`)

```bash
jamf-cli pro buildings list -o table                 # List buildings
jamf-cli pro buildings get --name "HQ" -o yaml       # Get a building by name
jamf-cli pro categories list --field name              # Category names only
jamf-cli pro departments create --scaffold > d.json   # Scaffold a new department
cat d.json | jamf-cli pro departments create

# Apply (upsert) — create or replace by name
echo '{"name":"HQ","city":"Cupertino"}' | jamf-cli pro buildings apply --yes
echo '{"name":"Security","priority":1}' | jamf-cli pro categories apply --yes

# Delete by name
jamf-cli pro buildings delete --name "Old Office" --yes
jamf-cli pro categories delete --name "Unused Category" --yes
```

## Classic API Output Formats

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

## Policies (Classic API)

```bash
jamf-cli pro classic-policies list -o table           # List all policies
jamf-cli pro classic-policies get 100                 # Get policy by ID
jamf-cli pro classic-policies get --name "Deploy Chrome"   # Get by name

# Apply (upsert) — create or replace by name
cat policy.xml | jamf-cli pro classic-policies apply --yes

# Delete by name
jamf-cli pro classic-policies delete --name "Legacy Policy" --yes
```

## Configuration Profiles (Classic API)

```bash
jamf-cli pro classic-macos-config-profiles list       # macOS config profiles
jamf-cli pro classic-mobile-config-profiles list      # Mobile config profiles
jamf-cli pro classic-macos-config-profiles get 22     # Get by ID
```

## Packages (Classic API)

```bash
jamf-cli pro classic-packages list -o table           # List all packages
jamf-cli pro classic-packages get 50                  # Get package by ID
jamf-cli pro classic-packages get --name "Firefox"     # Get by name
```

## Accounts (Classic API)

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

## Patch Reports (Classic API)

```bash
# List patch reports
jamf-cli pro classic-patch-reports list

# Get a specific patch report by ID
jamf-cli pro classic-patch-reports get 3
```

## Scope Management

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

### Adding to scope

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

### Removing from scope

```bash
# Remove a computer group from a policy's targets
jamf-cli pro classic-policies scope remove "Deploy Chrome" --computer-group "Test Group"

# Remove a building from exclusions
jamf-cli pro classic-policies scope remove "Deploy Chrome" --section exclusion --building "London"
```

### Scope sections and flags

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

## Device Deep-Dive

`pro device` shows a comprehensive, aggregated view of a single device — identity, hardware, OS, security posture, user info, MDM command history, and policy execution logs.

The device can be identified by Jamf Pro ID, serial number, or name. Resolution cascades: ID → serial → name.

```bash
jamf-cli pro device C02X1234                          # By serial number
jamf-cli pro device 42                                # By Jamf ID
jamf-cli pro device "Neil's MacBook"                  # By name
jamf-cli pro device C02X1234 -o json                    # JSON output (alias: dev)
```

MDM and policy history are fetched in parallel. When platform gateway auth is active, additional sections are included: blueprint assignments, compliance benchmark status, and DDM declaration state for the device. Partial failures (e.g., missing Classic API privileges) are shown as warnings on stderr without blocking the rest of the report.

## Reports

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

### `security` output sections

- **Security Summary** — encryption rate, Gatekeeper/SIP/firewall compliance percentages
- **Flagged Devices** — devices with security gaps (missing FileVault, firewall off, etc.)
- **OS Version Distribution** — count and percentage per OS version

### `patch-status` flags

| Flag | Description |
|------|-------------|
| `--scan-failures` | Also fetch patch policy failure counts and device-level failure detail |

### `update-status` flags

| Flag | Default | Description |
|------|---------|-------------|
| `--scan-failures` | false | Enrich error devices and failed plans with inventory details and plan events (API-expensive: fetches full computer and mobile inventory, plus one events call per failed plan) |
| `--limit` | smart | Max failures to enrich per table. `-1` (default): `max(10%, 100)`; `0`: all; `N`: explicit cap (random sample) |

Without `--scan-failures`, `update-status` returns summary tables only and prints a stderr hint if failures exist.

### Report aggregation in `multi` mode

When running report commands via `multi`, output from all instances is **automatically aggregated**: summaries are combined and detail rows from each instance are merged into a single table with a profile column added. Use `--sequential` to see per-instance output instead.

```bash
# Aggregate patch compliance across all MSP instances
jamf-cli multi --filter 'pro-*' -- pro report patch-status

# See each instance's output separately
jamf-cli multi --filter 'pro-*' --sequential -- pro report security
```

## Group Tools

`group-tools` provides analysis and inspection tools for computer groups — filtering, membership inspection, unused-group detection, and full export.

```bash
# List all computer groups with optional filters
jamf-cli pro group-tools list
jamf-cli pro group-tools list --type smart                    # Only smart groups
jamf-cli pro group-tools list --type static                   # Only static groups
jamf-cli pro group-tools list --empty                         # Groups with zero members
jamf-cli pro group-tools list --name-pattern "test"           # Case-insensitive name filter

# Show members of a computer group by name
jamf-cli pro group-tools members "All Managed Clients"
jamf-cli pro group-tools members "All Managed Clients" -o csv

# Analyze computer groups for hygiene issues
jamf-cli pro group-tools analyze
jamf-cli pro group-tools analyze --unused                     # Groups not referenced by any policy

# Export all computer group definitions
jamf-cli pro group-tools export
jamf-cli pro group-tools export --format yaml --out-file groups.yaml
```

## Device Actions

Device action commands live under `pro computers` and `pro mobile-devices`. They target devices by serial number, name, ID, group, or file — and include safety gates for destructive operations.

### Computer actions

```bash
# Send a blank push to trigger check-in
jamf-cli pro computers blank-push --serial C02X1234

# Redeploy the Jamf management framework
jamf-cli pro computers redeploy-framework --serial C02X1234

# Force a Declarative Device Management sync
jamf-cli pro computers ddm-sync --serial C02X1234

# Renew the MDM profile
jamf-cli pro computers renew-mdm --serial C02X1234

# Remove the MDM profile (destructive)
jamf-cli pro computers remove-mdm --serial C02X1234 --yes

# Erase a computer (destructive)
jamf-cli pro computers erase --serial C02X1234 --yes

# Erase with a Find My PIN (from a JSON body file)
jamf-cli pro computers erase --serial C02X1234 --yes --body-file erase-body.json

# Print the JSON template for erase body
jamf-cli pro computers erase --scaffold

# Lock a computer (destructive)
jamf-cli pro computers lock --serial C02X1234 --yes --confirm-destructive

# Enable/disable Remote Desktop
jamf-cli pro computers enable-remote-desktop --serial C02X1234 --yes
jamf-cli pro computers disable-remote-desktop --serial C02X1234 --yes

# Restart a computer
jamf-cli pro computers restart --serial C02X1234 --yes

# Shut down a computer
jamf-cli pro computers shutdown --serial C02X1234 --yes

# Set or clear the Recovery Lock password (Apple Silicon / T2)
jamf-cli pro computers set-recovery-lock --serial C02X1234 --yes

# Flush failed MDM commands (safe default — does not affect pending commands)
jamf-cli pro computers flush-commands --serial C02X1234 --yes

# Flush both pending and failed commands
jamf-cli pro computers flush-commands --serial C02X1234 --status both --yes

# Flush failed commands from all members of a group
jamf-cli pro computers flush-commands --group "Problem Devices" --yes

# Preview without executing
jamf-cli pro computers flush-commands --serial C02X1234 --dry-run
```

### Mobile device actions

```bash
# Erase a mobile device (destructive)
jamf-cli pro mobile-devices erase --serial F4K3SER1AL --yes

# Unmanage a mobile device (destructive)
jamf-cli pro mobile-devices unmanage --serial F4K3SER1AL --yes

# Restart a mobile device
jamf-cli pro mobile-devices restart --serial F4K3SER1AL --yes

# Shut down a mobile device
jamf-cli pro mobile-devices shutdown --serial F4K3SER1AL --yes

# Request an inventory update (Classic API — no modern equivalent)
jamf-cli pro mobile-devices update-inventory --serial F4K3SER1AL --yes

# Lock a mobile device (destructive)
jamf-cli pro mobile-devices lock --serial F4K3SER1AL --yes --confirm-destructive

# Clear the passcode
jamf-cli pro mobile-devices clear-passcode --serial F4K3SER1AL --yes

# Enable/disable Lost Mode
jamf-cli pro mobile-devices enable-lost-mode --serial F4K3SER1AL --yes
jamf-cli pro mobile-devices disable-lost-mode --serial F4K3SER1AL --yes

# Play the Lost Mode sound
jamf-cli pro mobile-devices play-lost-mode-sound --serial F4K3SER1AL --yes

# Clear the restrictions password
jamf-cli pro mobile-devices clear-restrictions-password --serial F4K3SER1AL --yes

# Flush failed MDM commands (safe default — does not affect pending commands)
jamf-cli pro mobile-devices flush-commands --serial F4GH5678 --yes

# Flush both pending and failed commands
jamf-cli pro mobile-devices flush-commands --serial F4GH5678 --status both --yes

# Flush failed commands from all members of a group
jamf-cli pro mobile-devices flush-commands --group "Problem iPads" --yes

# Preview without executing
jamf-cli pro mobile-devices flush-commands --serial F4GH5678 --dry-run
```

### Targeting flags

Exactly one targeting flag is required. They are mutually exclusive.

| Flag | Description |
|------|-------------|
| `--serial` | Target a single device by serial number |
| `--name` | Target a single device by name |
| `--id` | Target a single device by Jamf Pro ID |
| `--group` | Target all members of a smart or static group |
| `--from-file` | Target multiple devices from a file (one serial or ID per line; blank lines and `#` comments ignored) |

### Bulk targeting

`--group` and `--from-file` enable bulk mode. All resolved devices are listed before execution.

```bash
# Blank push to all members of a group
jamf-cli pro computers blank-push --group "All Macs" --yes

# Redeploy framework from a file of serials
jamf-cli pro computers redeploy-framework --from-file devices.txt --yes
```

### Safety gates for destructive bulk operations

Destructive actions (`erase`, `remove-mdm`, `unmanage`) in bulk mode require both `--yes` and `--confirm-destructive`:

```bash
# This will be blocked — --confirm-destructive is required for bulk erase
jamf-cli pro computers erase --group "Decommissioned" --yes
# ERROR: --confirm-destructive is required for bulk destructive operations

# This works
jamf-cli pro computers erase --group "Decommissioned" --yes --confirm-destructive

# Unmanage retired iPads
jamf-cli pro mobile-devices unmanage --group "Retired iPads" --yes --confirm-destructive
```

### Flush MDM Command Queue

`flush-commands` removes pending and/or failed MDM commands from a device's queue. Available on both `computers` and `mobile-devices`.

| Flag | Description |
|------|-------------|
| `--status` | Commands to flush: `failed` (default), `pending`, or `both` |
| `--yes` | Skip confirmation prompt (required when `--no-input` is set) |
| `-n`, `--dry-run` | Preview without executing |

Targeting accepts `--serial`, `--name`, `--id`, or `--group`. `--from-file` is not supported — flush targets one device or one group per call.

`--status failed` (the default) is the safe option: it removes stuck commands without discarding commands that have not yet been attempted. Only use `pending` or `both` when you intend to clear the entire queue.

Group flush requires `--yes` — no interactive prompt is offered because the blast radius is too high.

In CI/CD (`--no-input`), `--yes` is always required:

```bash
jamf-cli pro computers flush-commands --serial C02X1234 --no-input --yes
```

## Multi-Instance Commands

```bash
jamf-cli multi pro overview                                  # Interactive profile selection
jamf-cli multi --filter 'pro-*' -- pro computers list -o table    # Glob filter
jamf-cli multi --profiles a,b,c -- pro overview              # Explicit list
jamf-cli multi --from-file instances.txt -- pro computers list    # From file (names or URLs)
jamf-cli multi --filter 'pro-*' -- pro report patch-status   # Aggregated report across instances
jamf-cli multi --filter 'pro-*' --sequential -- pro overview # Per-instance output (no aggregation)
```

Report commands (`pro report *`) are automatically aggregated when run via `multi`: summaries are combined and detail rows from all instances are merged with a profile column. Use `--sequential` to disable aggregation and see each instance's output in sequence.

## Backup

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

### Backup flags

| Flag | Default | Description |
|------|---------|-------------|
| `--output` | (required) | Destination directory |
| `--format` | `yaml` | Output format: `yaml` or `json` |
| `--resources` | (all) | Comma-separated resource filter (e.g., `policies,scripts`) |
| `--include-ids` | false | Retain server-generated IDs in output |
| `--concurrency` | `10` | Max parallel API requests |

## Diff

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

### Diff flags

| Flag | Description |
|------|-------------|
| `--source` | Source: config profile name or backup directory path (required) |
| `--target` | Target: config profile name or backup directory path (required) |
| `--resources` | Comma-separated resource filter (e.g., `policies,scripts`) |

## Bulk Operations

`pro bulk` performs bulk mutations across policies, computer groups, and MDM commands. Default behavior is dry-run — no changes are made unless `--yes` is provided.

### Enable/disable policies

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

#### Scope filter flags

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

### Add/remove from groups

```bash
# Add a list of computers to a group (dry-run)
jamf-cli pro bulk add-to-group --group "All Macs" --from-file serials.txt

# Execute
jamf-cli pro bulk add-to-group --group "All Macs" --from-file serials.txt --yes

# Remove from a group
jamf-cli pro bulk remove-from-group --group "Test Macs" --from-file serials.txt --yes
```

### Send MDM command to a group

```bash
# Preview — no changes
jamf-cli pro bulk send-command --command BlankPush --group "All Macs"

# Execute
jamf-cli pro bulk send-command --command BlankPush --group "All Macs" --yes

# Destructive command (requires --confirm-destructive)
jamf-cli pro bulk send-command --command EraseDevice --group "Decommissioned" --yes --confirm-destructive
```

## Upload Commands

Files can be uploaded directly to Jamf Pro using the `upload` subcommand on the relevant resource.

### Package upload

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

### Script upload

```bash
# Upload a script file
jamf-cli pro scripts upload --file /path/to/myscript.sh

# Upload with a custom name and execution priority
jamf-cli pro scripts upload --file /path/to/myscript.sh --name "Deploy Agent" --priority BEFORE

# Replace existing script with the same name
jamf-cli pro scripts upload --file /path/to/myscript.sh --yes
```

### Configuration profile upload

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

## Additional MDM Commands

### Computer settings &amp; admin password

```bash
# Configure device settings (bluetooth, timezone, software update cadence)
jamf-cli pro computers settings --serial C02X1234 --yes

# Set the auto admin password (LAPS) — password via --password-file or interactive prompt
jamf-cli pro computers set-auto-admin-password --serial C02X1234 --password-file /path/to/pw --yes
```

### Mobile device commands

```bash
# Device settings (default browser, bluetooth, device name, roaming, timezone, etc.)
jamf-cli pro mobile-devices settings --serial F4K3SER1AL --yes

# AirPlay mirroring
jamf-cli pro mobile-devices request-mirroring --serial F4K3SER1AL --yes
jamf-cli pro mobile-devices stop-mirroring --serial F4K3SER1AL --yes

# eSIM management
jamf-cli pro mobile-devices refresh-cellular-plans --serial F4K3SER1AL --yes

# App Store
jamf-cli pro mobile-devices apply-redemption-code --serial F4K3SER1AL --yes

# Shared iPad user management
jamf-cli pro mobile-devices delete-user --serial F4K3SER1AL --yes
jamf-cli pro mobile-devices log-out-user --serial F4K3SER1AL --yes
jamf-cli pro mobile-devices unlock-user-account --serial F4K3SER1AL --yes
```

## Classic API Commands

Resources that have no modern API equivalent are available via the Classic API (`/JSSResource/`). All classic commands use the `classic-` prefix.

Classic resources support standard actions (`list`, `get`, `create`, `update`, `delete`) with `--name` for name-based lookups, and `apply` for name-based upsert where available. Some read-only resources (e.g., `classic-accounts`, `classic-computer-history`) only support `list` and `get`.

Common classic command areas include computer management, mobile device management, policies, configuration profiles, packages, patch management, network segments, printers, removable MAC addresses, and administration. Run `jamf-cli commands -o table` to see the full list.

### Removable MAC Addresses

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

## Optimistic Locking (Prestages)

Prestage resources (`computer-prestages`, `mobile-device-prestages`) use optimistic locking via a `versionLock` field in their JSON body. The CLI handles this automatically — when you run `update` or `apply` on a prestage, the CLI fetches the current version lock from the server and injects it into your request before sending. You never need to manage `versionLock` values manually.

- **Update:** The CLI GETs the current resource, extracts all `versionLock` fields (including nested ones in `locationInformation`, `purchasingInformation`, `accountSettings`), and injects them into your request body before sending the PUT.
- **Apply (create):** Version locks are automatically set to `0` for new resources.
- **Apply (replace):** Same GET-then-inject pattern as update.
- **Scope operations:** `create-scope`, `update-scope`, and `delete-multiple` on prestage scopes also fetch and inject the current version lock.

This means you can safely export a prestage, edit it, and pipe it back to `update` or `apply` — the stale `versionLock` in your export is automatically replaced with the current server value.

If a genuine concurrent modification occurs between the CLI's GET and PUT, the server returns an HTTP 409 Conflict error.

## Auth Token

Print a valid Jamf Pro access token. The token is automatically refreshed if expired. Useful for debugging API calls with `curl` or feeding a token into another tool without managing the OAuth2 flow yourself.

```bash
# Print token as JSON (includes expiry for oauth2/platform auth)
jamf-cli pro auth token

# Extract just the token string for scripting
jamf-cli pro auth token --field token

# Use in a curl command
curl -H "Authorization: Bearer $(jamf-cli pro auth token --field token)" \
  https://jamf.company.com/api/v1/buildings

# Force a fresh token exchange (ignores cache)
jamf-cli pro auth token --refresh
```

Output:

```json
{
  "token": "eyJhbGciOi...",
  "expires_at": "2026-04-15T15:30:00Z"
}
```

For `--auth-method token` (pre-existing bearer token), `expires_at` is omitted since no expiry information is available.

| Flag | Description |
|------|-------------|
| `--refresh` | Force a new token exchange, ignoring any cached token |

## Utility Commands

```bash
jamf-cli config list --status              # List profiles with health check
jamf-cli config show                       # Show resolved configuration
jamf-cli pro setup                         # Bootstrap OAuth2 credentials
jamf-cli platform setup                    # Configure platform gateway profile
jamf-cli completion install                # Install shell completions
jamf-cli version                           # Print version info
```
