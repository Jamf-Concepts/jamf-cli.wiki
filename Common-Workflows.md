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

## 5. Bulk Operations

**Always preview with `--dry-run` before executing destructive operations.**

```bash
# Create categories from a list — dry-run first
for name in "Security" "Productivity" "Development" "Utilities"; do
  echo "{\"name\":\"$name\",\"priority\":0}" | jamf-cli pro cat create --dry-run
done

# Execute for real after verifying
for name in "Security" "Productivity" "Development" "Utilities"; do
  echo "{\"name\":\"$name\",\"priority\":0}" | jamf-cli pro cat create
done

# Delete scripts by ID — always dry-run first
jamf-cli pro scr list --field id | while read id; do
  jamf-cli pro scr delete "$id" --dry-run
done

# Execute deletes (--yes skips per-item confirmation)
jamf-cli pro scr list --field id | while read id; do
  jamf-cli pro scr delete "$id" --yes
done

# Scaffold a building JSON template, edit it, then create
jamf-cli pro buildings create --scaffold > building.json
# ... edit building.json ...
cat building.json | jamf-cli pro buildings create

# Clone a resource: get, modify, re-create
jamf-cli pro buildings get 1 -o json | jq '.name = "Branch Office Copy"' | jamf-cli pro buildings create
```

## 6. Multi-Environment

```bash
# Compare device counts across environments
for env in prod staging dev; do
  count=$(jamf-cli pro comp list -p "$env" -o json --no-input 2>/dev/null | jq length)
  echo "$env: $count computers"
done

# Health check all environments
jamf-cli config list --status

# Run any command against a specific profile
jamf-cli pro overview -p prod
jamf-cli pro overview -p staging

# Side-by-side category comparison
diff <(jamf-cli pro cat list -p prod --field name | sort) \
     <(jamf-cli pro cat list -p staging --field name | sort)

# Side-by-side script comparison
diff <(jamf-cli pro scr list -p prod --field name | sort) \
     <(jamf-cli pro scr list -p staging --field name | sort)
```

## 7. Scripting Patterns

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

## 8. Jamf Protect Instance Overview

```bash
# Full instance dashboard: endpoint counts, security config, data forwarding, roles
jamf-cli protect overview

# Machine-readable overview for alerting pipelines
jamf-cli protect overview -o json
```

## 9. Import Community Analytics and Build a Detection Set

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

### Create an analytic set

```bash
# Create a set to group the OpenClaw detections
echo '{
  "Name": "OpenClaw Detections",
  "Description": "Community analytics for detecting OpenClaw agentic AI activity",
  "Types": ["Report"],
  "Analytics": []
}' | jamf-cli protect analytic-sets apply
```

### Add the analytics to the set

```bash
# Add each OpenClaw analytic to the set
for name in \
  OpenClawDirectoryCreated \
  OpenClawGatewayPersistence \
  OpenClawInstallation \
  OpenClawOnboard \
  OpenClawSkillsInstallClawhub; do
  jamf-cli protect analytic-sets add-analytic "OpenClaw Detections" --analytic "$name"
done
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

To activate the detections, assign the analytic set to a plan. Export the plan, add the set reference, and apply:

```bash
# Export the current plan
jamf-cli protect plans export "Production Plan" > plan.json

# Edit plan.json to add the OpenClaw set UUID to the AnalyticSets array
# (use the UUID from the analytic-sets get output)

# Apply the updated plan
jamf-cli protect plans apply --from-file plan.json --yes
```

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

## 10. Export/Import Round-Trip

Back up a configuration, migrate between tenants, or version-control your Protect settings.

```bash
# Export a plan to JSON
jamf-cli protect plans export "Default Plan" > plan.json

# Export to YAML
jamf-cli protect plans export "Default Plan" -o yaml > plan.yaml

# Import into another tenant
jamf-cli protect plans apply --from-file plan.json --yes -p protect-staging

# Round-trip an analytic set
jamf-cli protect as export "Threat Detection" \
  | jamf-cli protect as apply --yes -p protect-staging

# Export all analytics one by one
jamf-cli protect analytics list -o json | jq -r '.[].name' | while read name; do
  jamf-cli protect analytics export "$name" > "analytics/${name}.yaml"
done
```

## 11. Download Installer Package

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

## 12. Download Configuration Profiles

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

## 13. Manage USB Control Rules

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

## 14. Manage Exception Sets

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
