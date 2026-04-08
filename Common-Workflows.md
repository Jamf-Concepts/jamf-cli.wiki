# Common Workflows

Copy-paste recipes for Jamf Pro administration with `jamf-cli`. For flag details and output format options, see [[Command Reference]].

## 1. Instance Health Check

```bash
# Full instance dashboard: version, inventory counts, feature flags, cert expiry, alerts
jamf-cli pro overview

# Machine-readable overview for alerting pipelines
jamf-cli pro overview -o json

# Quick reachability check across all configured profiles
jamf-cli config list --status
```

## 2. Fleet Inventory

```bash
# List all computers (auto-paginates by default)
jamf-cli pro comp list

# Export full computer inventory to CSV
jamf-cli pro comp list -o csv --out-file computers.csv

# Export mobile devices to CSV
jamf-cli pro md list -o csv --out-file mobile-devices.csv

# Extract just serial numbers (one per line)
jamf-cli pro comp list --field serialNumber

# Multi-field extraction via jq
jamf-cli pro comp list -o json \
  | jq -r '.[] | [.id, .name, .serialNumber] | @csv' > inventory.csv

# Single page only (disable auto-pagination)
jamf-cli pro comp list --all=false --page-size 50

# Wide table with all columns
jamf-cli pro comp list -o table -w
```

## 3. Find Stale Devices

```bash
# Computers that haven't checked in for 30+ days
# Uses epoch comparison — works regardless of locale or date format
jamf-cli pro comp list -o json | jq --argjson cutoff "$(date -v-30d +%s)" '
  [ .[]
    | select(.lastContactTime != null)
    | select((.lastContactTime | sub("\\.[0-9]+.*";"") | strptime("%Y-%m-%dT%H:%M:%S") | mktime) < $cutoff)
  ]'

# Just the count
jamf-cli pro comp list -o json | jq --argjson cutoff "$(date -v-30d +%s)" '
  [ .[]
    | select(.lastContactTime != null)
    | select((.lastContactTime | sub("\\.[0-9]+.*";"") | strptime("%Y-%m-%dT%H:%M:%S") | mktime) < $cutoff)
  ] | length'

# Stale device names only
jamf-cli pro comp list -o json | jq -r --argjson cutoff "$(date -v-30d +%s)" '
  .[]
  | select(.lastContactTime != null)
  | select((.lastContactTime | sub("\\.[0-9]+.*";"") | strptime("%Y-%m-%dT%H:%M:%S") | mktime) < $cutoff)
  | .name'

# Linux-compatible cutoff (replace -v-30d with GNU date)
# cutoff=$(date -d '30 days ago' +%s)
```

## 4. Policy & Profile Audit

```bash
# List all Classic API policies
jamf-cli pro classic-policies list

# Count policies
jamf-cli pro classic-policies list -o json | jq length

# List macOS configuration profiles
jamf-cli pro classic-macos-config-profiles list

# List mobile device configuration profiles
jamf-cli pro classic-mobile-config-profiles list

# Count all config management objects at once
echo "Policies:        $(jamf-cli pro classic-policies list -o json --no-input | jq length)"
echo "macOS Profiles:  $(jamf-cli pro classic-macos-config-profiles list -o json --no-input | jq length)"
echo "Mobile Profiles: $(jamf-cli pro classic-mobile-config-profiles list -o json --no-input | jq length)"
echo "Scripts:         $(jamf-cli pro scr list -o json --no-input | jq length)"
echo "Packages:        $(jamf-cli pro packages list -o json --no-input | jq length)"

# Find policies by name pattern
jamf-cli pro classic-policies list -o json | jq '.[] | select(.name | test("patch"; "i"))'

# Export a specific policy's XML for review
jamf-cli pro classic-policies get --name "Install Chrome"
```

## 5. Scope Management

View and modify scope on policies, configuration profiles, and other Classic API resources — without editing raw XML. Scope is a subcommand on each resource that supports it.

```bash
# Check what's in scope for a policy
jamf-cli pro classic-policies scope get "Deploy Chrome" -o table
```

```
RESULTS (4 total)

 SECTION      TYPE             NAME
───────────────────────────────────────────
 target       all_computers    true
 target       computer_group   All Managed Clients
 limitation   network_segment  Corporate
 exclusion    computer_group   Test Machines
```

### Add items to scope

```bash
# Add a computer group to targets
jamf-cli pro classic-policies scope add "Deploy Chrome" --computer-group "Marketing Macs"

# Add a building to exclusions
jamf-cli pro classic-policies scope add "Deploy Chrome" --section exclusion --building "London"

# Add a user group to limitations
jamf-cli pro classic-policies scope add "Deploy Chrome" --section limitation --user-group "Staff"

# Scope a macOS config profile
jamf-cli pro classic-macos-config-profiles scope add "Wi-Fi Settings" --computer-group "All Managed Clients"
jamf-cli pro classic-macos-config-profiles scope add "Wi-Fi Settings" --section exclusion --department "IT"
```

### Remove items from scope

```bash
# Remove a test group from targets
jamf-cli pro classic-policies scope remove "Deploy Chrome" --computer-group "Test Group"

# Remove a building from exclusions
jamf-cli pro classic-policies scope remove "Deploy Chrome" --section exclusion --building "London"
```

### Scope in scripts

```bash
# Add the same exclusion to multiple policies
for policy in "Deploy Chrome" "Deploy Firefox" "Deploy Slack"; do
  jamf-cli pro classic-policies scope add "$policy" \
    --section exclusion --computer-group "Test Machines"
done

# Audit scope across policies — export as JSON for processing
for policy in "Deploy Chrome" "Install Updates" "Security Baseline"; do
  echo "=== $policy ==="
  jamf-cli pro classic-policies scope get "$policy" -o json
done
```

> **Note:** All add/remove operations are idempotent. Adding a group that already exists or removing one that isn't there is a silent no-op — safe to run in loops.

## 6. Apply (Upsert) — Create or Replace by Name

The `apply` command is a name-based upsert. It creates the resource if it doesn't exist, or replaces it if it does (with confirmation). This is the recommended way to manage resources as code.

```bash
# Apply a building — creates if new, replaces if existing
echo '{"name":"HQ","city":"Cupertino"}' | jamf-cli pro buildings apply --yes

# Apply from a file
jamf-cli pro buildings apply --from-file building.json --yes

# Dry-run to see what would happen
jamf-cli pro buildings apply --from-file building.json --dry-run
# → [dry-run] Would create building "HQ"
# → [dry-run] Would replace building "HQ" (id: 42)

# Classic API — same pattern with XML
cat policy.xml | jamf-cli pro classic-policies apply --yes

# Round-trip: export, modify, re-apply
jamf-cli pro buildings get-by-name "HQ" -o json \
  | jq '.city = "San Francisco"' \
  | jamf-cli pro buildings apply --yes
```

### Ensure categories exist (idempotent)

```bash
# Safe to run repeatedly — creates only if missing, replaces if present
for name in "Security" "Productivity" "Development" "Utilities"; do
  echo "{\"name\":\"$name\",\"priority\":0}" | jamf-cli pro cat apply --yes
done
```

### Delete by name

Use `delete-by-name` to remove resources without looking up IDs first:

```bash
# Delete a building by name
jamf-cli pro buildings delete-by-name "Old Office" --yes

# Classic API
jamf-cli pro classic-policies delete-by-name "Legacy Policy" --yes

# Dry-run first
jamf-cli pro classic-printers delete-by-name "Broken Printer" --dry-run
# → [dry-run] Would delete printer "Broken Printer" (id: 7)
```

### Sync resources across environments

```bash
# Export from prod, apply to staging
for name in $(jamf-cli pro buildings list -p prod --field name --no-input); do
  jamf-cli pro buildings get-by-name "$name" -p prod -o json \
    | jamf-cli pro buildings apply -p staging --yes
done
```

## 7. Bulk Operations

**Always preview with `--dry-run` before executing destructive operations.**

```bash
# Delete scripts by ID — always dry-run first
jamf-cli pro scr list --field id | while read id; do
  jamf-cli pro scr delete "$id" --dry-run
done

# Execute deletes (--yes skips per-item confirmation)
jamf-cli pro scr list --field id | while read id; do
  jamf-cli pro scr delete "$id" --yes
done

# Or delete by name — no ID lookup needed
jamf-cli pro scr delete-by-name "Old Script" --yes

# Scaffold a building JSON template, edit it, then create
jamf-cli pro buildings create --scaffold > building.json
# ... edit building.json ...
cat building.json | jamf-cli pro buildings apply --yes

# Clone a resource: get, modify, apply with a new name
jamf-cli pro buildings get 1 -o json | jq '.name = "Branch Office Copy"' | jamf-cli pro buildings apply
```

## 8. Device Actions

Target devices by serial number, name, ID, group, or file. Destructive operations have safety gates.

### Single device (Modern API)

```bash
# Send a blank push to trigger check-in
jamf-cli pro comp blank-push --serial C02X1234

# Redeploy the Jamf management framework
jamf-cli pro comp redeploy-framework --name "Neil's MacBook"

# Force a DDM sync
jamf-cli pro comp ddm-sync --id 42

# Renew MDM profile
jamf-cli pro comp renew-mdm --serial C02X1234

# Erase a computer (requires --yes)
jamf-cli pro comp erase --serial C02X1234 --yes

# Unmanage a mobile device (requires --yes)
jamf-cli pro md unmanage --serial F4K3SER1AL --yes
```

### Additional computer MDM commands

```bash
# Lock a computer (destructive — requires --confirm-destructive)
jamf-cli pro comp lock --serial C02X1234 --yes --confirm-destructive

# Enable/disable Remote Desktop
jamf-cli pro comp enable-remote-desktop --serial C02X1234 --yes
jamf-cli pro comp disable-remote-desktop --serial C02X1234 --yes

# Restart or shut down a computer
jamf-cli pro comp restart --serial C02X1234 --yes
jamf-cli pro comp shutdown --serial C02X1234 --yes

# Set Recovery Lock (Apple Silicon / T2)
jamf-cli pro comp set-recovery-lock --serial C02X1234 --yes
```

### Mobile device MDM commands

```bash
# Restart, shutdown, update inventory
jamf-cli pro md restart --serial F4K3SER1AL --yes
jamf-cli pro md shutdown --serial F4K3SER1AL --yes
jamf-cli pro md update-inventory --serial F4K3SER1AL --yes   # Classic API — no modern equivalent

# Lock a device (destructive — requires --confirm-destructive)
jamf-cli pro md lock --serial F4K3SER1AL --yes --confirm-destructive

# Clear passcode
jamf-cli pro md clear-passcode --serial F4K3SER1AL --yes

# Enable/disable Lost Mode
jamf-cli pro md enable-lost-mode --serial F4K3SER1AL --yes
jamf-cli pro md disable-lost-mode --serial F4K3SER1AL --yes
jamf-cli pro md play-lost-mode-sound --serial F4K3SER1AL --yes

# Clear restrictions password
jamf-cli pro md clear-restrictions-password --serial F4K3SER1AL --yes
```

### Flush MDM command queue

When devices have stuck or failed MDM commands, `flush-commands` clears them without a device wipe.

```bash
# Flush failed commands from a computer (safe default)
jamf-cli pro comp flush-commands --serial C02X1234 --yes

# Flush failed commands from a mobile device
jamf-cli pro md flush-commands --serial F4GH5678 --yes

# Flush both pending and failed (clears entire queue — use with care)
jamf-cli pro comp flush-commands --serial C02X1234 --status both --yes

# Flush failed commands from an entire group (one API call)
jamf-cli pro comp flush-commands --group "Problem Devices" --yes
jamf-cli pro md flush-commands --group "Problem iPads" --yes

# Dry-run to preview what would be flushed
jamf-cli pro comp flush-commands --serial C02X1234 --dry-run
```

The `--status` flag controls which commands are removed:
- `failed` (default) — removes only failed commands, leaves pending commands untouched
- `pending` — removes pending commands that have not yet been delivered
- `both` — clears the entire queue

> **Tip:** Use `failed` in routine maintenance. Only use `pending` or `both` when you explicitly want to cancel queued-but-not-yet-delivered commands.

### Bulk targeting with groups

```bash
# Blank push to all members of a group
jamf-cli pro comp blank-push --group "All Macs" --yes

# DDM sync for a group
jamf-cli pro comp ddm-sync --group "Declarative Devices" --yes
```

### Bulk targeting from a file

Create a file with one serial number or Jamf Pro ID per line (blank lines and `#` comments are ignored):

```
# devices.txt
C02X1234
C02Y5678
C02Z9012
```

```bash
# Redeploy framework on all listed devices
jamf-cli pro comp redeploy-framework --from-file devices.txt --yes
```

### Destructive bulk operations

Destructive actions (`erase`, `remove-mdm`, `unmanage`) in bulk mode require both `--yes` and `--confirm-destructive` to prevent accidents:

```bash
# Preview first
jamf-cli pro comp erase --group "Decommissioned" --dry-run

# Execute — both flags required
jamf-cli pro comp erase --group "Decommissioned" --yes --confirm-destructive

# Unmanage retired mobile devices
jamf-cli pro md unmanage --group "Retired iPads" --yes --confirm-destructive
```

### Custom erase body

For erase commands that need additional options (e.g., Find My PIN), use `--body-file` or `--scaffold`:

```bash
# Print the JSON template
jamf-cli pro comp erase --scaffold

# Erase with a custom body
jamf-cli pro comp erase --serial C02X1234 --yes --body-file erase-opts.json
```

> **Note:** `--body-file` is not compatible with bulk targeting (`--group` or `--from-file`).

### Device deep-dive

```bash
# By serial number, Jamf ID, or name
jamf-cli pro device C02X1234
jamf-cli pro dev 42
jamf-cli pro dev "Neil's MacBook" -o json
```

Shows identity, hardware, OS, security posture (FileVault, SIP, Gatekeeper, firewall), user info, MDM command history, and policy execution logs. Data is fetched in parallel; partial failures appear as stderr warnings.

### Security report

```bash
# Fleet security posture
jamf-cli pro report security -o table

# Machine-readable for alerting
jamf-cli pro report security -o json
```

### Policy execution

```bash
# Dry-run preview (default — no changes)
jamf-cli pro policy-execute "Update Inventory" --target C02X1234

# Execute on a device
jamf-cli pro pe "Update Inventory" --target C02X1234 --yes

# Execute on a group
jamf-cli pro pe "Deploy Config" --group "All Macs" --yes
```

## 9. Multi-Instance Operations

The `multi` command runs any command against multiple profiles in one shot. Profiles can be selected by glob pattern, explicit list, file, or interactively.

```bash
# Interactive profile selection (prompts with numbered list)
jamf-cli multi pro overview

# Run against all pro- profiles (glob pattern)
jamf-cli multi --filter 'pro-*' -- pro comp list -o table

# Explicit profile list
jamf-cli multi --profiles pro-school1,pro-school2 -- pro overview

# From a file (profile names or instance URLs — same file used for setup)
jamf-cli multi --from-file instances.txt -- pro buildings apply --from-file building.json --yes

# Apply a policy change across all MSP instances
jamf-cli multi --filter 'pro-*' -- pro buildings apply --from-file hq.json --yes

# Check version across all instances
jamf-cli multi --filter 'pro-*' -- pro jamf-pro-versions list
```

The interactive picker supports numbers (`1 3 5`), ranges (`1-5`), `all`, and glob patterns (`pro-*`).

Profiles are automatically filtered by product type — running a `pro` command only targets Pro profiles, and `protect` only targets Protect profiles.

### Aggregated reports across instances

Report commands (`pro report *`) are automatically aggregated when run via `multi`. Summaries from all instances are combined and detail rows are merged into a single table with a profile column added. This makes it easy to get a fleet-wide view across an entire MSP customer base.

```bash
# Aggregate patch compliance across all managed instances
jamf-cli multi --filter 'pro-*' -- pro report patch-status

# Fleet-wide security posture
jamf-cli multi --filter 'pro-*' -- pro report security

# Policy health across all instances
jamf-cli multi --filter 'pro-*' -- pro report policy-status
```

Use `--sequential` to disable aggregation and see each instance's output separately:

```bash
jamf-cli multi --filter 'pro-*' --sequential -- pro report patch-status
```

### Single-profile commands

```bash
# Run any command against a specific profile
jamf-cli pro overview -p prod
jamf-cli pro overview -p staging

# Compare device counts across environments
for env in prod staging dev; do
  count=$(jamf-cli pro comp list -p "$env" -o json --no-input 2>/dev/null | jq length)
  echo "$env: $count computers"
done

# Health check all environments
jamf-cli config list --status

# Side-by-side category comparison
diff <(jamf-cli pro cat list -p prod --field name | sort) \
     <(jamf-cli pro cat list -p staging --field name | sort)

# Side-by-side script comparison
diff <(jamf-cli pro scr list -p prod --field name | sort) \
     <(jamf-cli pro scr list -p staging --field name | sort)
```

## 10. Scripting Patterns

Recommended flags for unattended scripts: `--no-input --no-color -o json`

```bash
# Exit code checking — capture rc immediately after the command
jamf-cli pro comp list -p prod -o json --no-input > /dev/null 2>&1
rc=$?
if [ $rc -eq 0 ]; then
  echo "OK"
elif [ $rc -eq 3 ]; then
  echo "Auth failed — check credentials"
elif [ $rc -eq 4 ]; then
  echo "Not found"
else
  echo "Error (exit code $rc)"
fi
```

See [[Error Handling & Exit Codes]] for the full exit code table (0=success, 1=general, 2=usage, 3=auth, 4=not found, 5=permission denied, 6=rate limited).

### Script template

```bash
#!/usr/bin/env bash
set -euo pipefail

# Recommended: non-interactive, no ANSI, JSON output
export NO_COLOR=1
CLI="jamf-cli pro --no-input -o json"
PROFILE="${JAMF_PROFILE:-prod}"

fetch() {
  local result
  if ! result=$($CLI -p "$PROFILE" "$@" 2>/dev/null); then
    echo "FAIL: jamf-cli $*" >&2
    return 1
  fi
  echo "$result"
}

# Example: count computers
count=$(fetch comp list | jq length)
echo "Computers: $count"
```

See [[CI/CD & Scripting]] for pipeline-specific patterns.

## 11. Jamf Protect Instance Overview

```bash
# Full instance dashboard: endpoint counts, security config, data forwarding, roles
jamf-cli protect overview

# Machine-readable overview for alerting pipelines
jamf-cli protect overview -o json
```

## 12. Import Community Analytics and Build a Detection Set

The [jamf/jamfprotect](https://github.com/jamf/jamfprotect) repository provides community-maintained analytics in YAML format. This walkthrough imports the [OpenClaw agentic AI detections](https://github.com/jamf/jamfprotect/tree/main/custom_analytic_detections/agentic_detections), creates an analytic set for them, and wires them together.

### Import the analytics

```bash
# Clone the community repository
git clone --depth 1 https://github.com/jamf/jamfprotect.git

# Import the OpenClaw agentic detections
jamf-cli protect analytics import \
  --dir jamfprotect/custom_analytic_detections/agentic_detections/
```

Output:

```
Created analytic "OpenClawDirectoryCreated"
Created analytic "OpenClawGatewayPersistence"
Created analytic "OpenClawInstallation"
Created analytic "OpenClawOnboard"
Created analytic "OpenClawSkillsInstallClawhub"
```

> **Note:** The `import` command is idempotent — existing analytics (matched by name) are updated, new ones are created. Re-running the same import is safe.

### Create an analytic set with the imported analytics

Analytic sets reference analytics by name, so you can create the set in one step:

```bash
# Create a set referencing the OpenClaw analytics by name
echo '{
  "name": "OpenClaw Detections",
  "description": "Community analytics for detecting OpenClaw agentic AI activity",
  "types": ["Report"],
  "analytics": [
    "OpenClawDirectoryCreated",
    "OpenClawGatewayPersistence",
    "OpenClawInstallation",
    "OpenClawOnboard",
    "OpenClawSkillsInstallClawhub"
  ]
}' | jamf-cli protect analytic-sets apply
```

Alternatively, build the set incrementally:

```bash
# Create an empty set first
echo '{"name":"OpenClaw Detections","description":"OpenClaw agentic AI detections","types":["Report"],"analytics":[]}' \
  | jamf-cli protect analytic-sets apply

# Add analytics one at a time
jamf-cli protect as add-analytic "OpenClaw Detections" --analytic OpenClawDirectoryCreated
jamf-cli protect as add-analytic "OpenClaw Detections" --analytic OpenClawGatewayPersistence
jamf-cli protect as add-analytic "OpenClaw Detections" --analytic OpenClawInstallation
jamf-cli protect as add-analytic "OpenClaw Detections" --analytic OpenClawOnboard
jamf-cli protect as add-analytic "OpenClaw Detections" --analytic OpenClawSkillsInstallClawhub
```

> **Note:** Adding an analytic that already exists in the set is a no-op — safe to run repeatedly.

### Verify

```bash
# Check the set
jamf-cli protect analytic-sets get "OpenClaw Detections" -o table
```

```
RESULTS (1 total)

 NAME                  ANALYTICSCOUNT   DESCRIPTION                                                      MANAGED   TYPES
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 OpenClaw Detections   5                Community analytics for detecting OpenClaw agentic AI activity   false     Report
```

### Add the set to a plan

Plans reference all components by name, so you can export, edit, and re-apply:

```bash
# Export the current plan — all references are human-readable names
jamf-cli protect plans export "Production Plan" > plan.json
```

The exported JSON uses names for all references:

```json
{
  "name": "Production Plan",
  "analyticSets": [
    {"name": "Core Detections", "type": "Report"}
  ],
  "exceptionSets": ["Baseline Exceptions"],
  "actionConfig": "Standard",
  ...
}
```

Add the OpenClaw set to the `analyticSets` array:

```bash
# Add the OpenClaw set using jq
jq '.analyticSets += [{"name": "OpenClaw Detections", "type": "Report"}]' plan.json \
  | jamf-cli protect plans apply --yes
```

The CLI resolves all names to IDs automatically when applying.

### Import other community analytics

The same pattern works for any directory in the community repo:

```bash
# Import all custom analytics
jamf-cli protect analytics import \
  --dir jamfprotect/custom_analytic_detections/

# Import smartcard-related detections only
jamf-cli protect analytics import \
  --dir jamfprotect/custom_analytic_detections/smartcard_config_activity/

# Import a single analytic
jamf-cli protect analytics import \
  --file jamfprotect/custom_analytic_detections/webapp_created.yaml
```

## 13. Export/Import Round-Trip

Back up a configuration, migrate between tenants, or version-control your Protect settings. Exported files use **names** for all references (not IDs/UUIDs), making them portable across tenants and human-readable for review.

```bash
# Export a plan to JSON — all references are names
jamf-cli protect plans export "Production Plan" > plan.json

# Export to YAML
jamf-cli protect plans export "Production Plan" -o yaml > plan.yaml

# Import into another tenant (names are resolved to IDs automatically)
jamf-cli protect plans apply --from-file plan.json --yes -p protect-staging

# Round-trip an analytic set — analytics referenced by name
jamf-cli protect as export "Threat Detection" \
  | jamf-cli protect as apply --yes -p protect-staging

# Export all analytics as individual YAML files
mkdir -p analytics
jamf-cli protect analytics list -o json | jq -r '.[].name' | while read name; do
  jamf-cli protect analytics export "$name" -o yaml > "analytics/${name}.yaml"
done

# Import them all into another tenant
jamf-cli protect analytics import --dir analytics/ -p protect-staging
```

> **Note:** Plans, analytic sets, and all other resources can be exported from one tenant and applied to another as long as the referenced resources (action configs, exception sets, analytics, etc.) exist by the same name in the target tenant.

## 14. Download Installer Package

Download the Jamf Protect agent installer and related artifacts for deployment through Jamf Pro or another MDM.

```bash
# Check available downloads
jamf-cli protect downloads summary

# Download the installer package
jamf-cli protect downloads installer

# Download to a specific path
jamf-cli protect downloads installer -O /tmp/JamfProtect.pkg

# Download the uninstaller
jamf-cli protect downloads uninstaller

# Download all configuration profiles
jamf-cli protect downloads pppc-profile
jamf-cli protect downloads tamper-prevention-profile

# Download certificates
jamf-cli protect downloads root-ca
jamf-cli protect downloads csr
```

## 15. Download Configuration Profiles

Download plan-specific configuration profiles for MDM deployment.

```bash
# Download the mobileconfig for a plan
jamf-cli protect plans config-profile "Default Plan"

# Download a signed profile
jamf-cli protect plans config-profile "Default Plan" --sign

# Exclude specific payloads
jamf-cli protect plans config-profile "Default Plan" --no-pppc --no-system-extension

# Save to a specific path for MDM upload
jamf-cli protect plans config-profile "Default Plan" -O /path/to/deploy.mobileconfig
```

## 16. Manage USB Control Rules

Build and update removable storage control policies from the command line.

```bash
# Create a new USB control set
echo '{"Name":"Corporate USB Policy","DefaultMountAction":"Prevented"}' \
  | jamf-cli protect rscs apply

# Add a vendor exception (allow SanDisk read-only)
jamf-cli protect rscs add-rule "Corporate USB Policy" \
  --type vendor \
  --mount-action ReadOnly \
  --vendors "SanDisk"

# Add an encryption rule (allow encrypted volumes full access)
jamf-cli protect rscs add-rule "Corporate USB Policy" \
  --type encryption \
  --mount-action ReadWrite

# Review the current state
jamf-cli protect rscs get "Corporate USB Policy" -o json

# Remove the vendor rule
jamf-cli protect rscs remove-rule "Corporate USB Policy" --type vendor

# Export the full set for version control
jamf-cli protect rscs export "Corporate USB Policy" > usb-policy.json
```

## 17. Manage Exception Sets

Create and modify exception sets to reduce false positives without editing analytics.

```bash
# Create an exception set for development tools
echo '{"Name":"Developer Tools","Description":"Exceptions for dev workflows"}' \
  | jamf-cli protect es apply

# Add a path exception
jamf-cli protect es add-exception "Developer Tools" \
  --type Path \
  --value "/usr/local/bin/my-tool" \
  --ignore-activity IGNORE_ACTIVITIES

# Add another exception
jamf-cli protect es add-exception "Developer Tools" \
  --type Path \
  --value "/opt/homebrew/bin/brew"

# Review the exception set
jamf-cli protect es get "Developer Tools" -o json

# Remove an exception
jamf-cli protect es remove-exception "Developer Tools" \
  --type Path \
  --value "/opt/homebrew/bin/brew"

# Export for backup
jamf-cli protect es export "Developer Tools" > dev-exceptions.json
```
