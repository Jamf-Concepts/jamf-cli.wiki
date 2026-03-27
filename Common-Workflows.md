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
