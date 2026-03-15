# Common Workflows

Practical recipes for daily use of jamfpro-cli.

## Daily Fleet Check

```bash
# Quick instance health dashboard
jamfpro-cli overview

# Quick overview of your fleet
jamfpro-cli comp list -o table

# Devices that haven't checked in recently
jamfpro-cli comp list -o json \
  | jq '[.[] | select(.lastContactDate < "2025-01-01")] | length'

# Full fleet with all columns
jamfpro-cli comp list -o table --wide
```

## Inventory Export

```bash
# Full computer inventory to CSV
jamfpro-cli comp list -o csv --out-file computers.csv

# Mobile devices to CSV
jamfpro-cli md list -o csv --out-file mobile-devices.csv

# Just the serial numbers (one per line)
jamfpro-cli comp list --field serialNumber

# Specific fields via jq (for multi-field extraction)
jamfpro-cli comp list -o json \
  | jq -r '.[] | [.id, .name, .serialNumber] | @csv' > serials.csv

# All computers (auto-paginate) to JSON file
jamfpro-cli comp list --all -o json --out-file all-computers.json
```

## Multi-Environment Management

```bash
# Compare device counts across environments
echo "Prod:" && jamfpro-cli comp list -p prod -o json | jq length
echo "Staging:" && jamfpro-cli comp list -p staging -o json | jq length

# Check health of all environments
jamfpro-cli config list --status

# Run same command against different profiles
for env in prod staging dev; do
  echo "=== $env ==="
  jamfpro-cli comp list -p "$env" -o table
done
```

## Bulk Operations

```bash
# Delete all scripts by ID (--yes skips confirmation prompts)
jamfpro-cli scr list --field id | while read id; do
  jamfpro-cli scr delete "$id" --yes
done

# Preview bulk deletes with dry-run first
jamfpro-cli scr list --field id | while read id; do
  jamfpro-cli scr delete "$id" --dry-run
done

# Unattended bulk delete in CI/CD (--yes + --no-input)
jamfpro-cli scr list --no-input --field id | while read id; do
  jamfpro-cli scr delete "$id" --yes --no-input
done

# Create a building from the scaffold template
jamfpro-cli buildings create --scaffold > building.json
# ... edit building.json ...
cat building.json | jamfpro-cli buildings create

# Create categories from a list
for name in "Security" "Productivity" "Development"; do
  echo "{\"name\":\"$name\",\"priority\":0}" | jamfpro-cli cat create
done
```

## Dry-Run Previews

Preview what a write command would do without executing:

```bash
# Preview creating a category
echo '{"name":"Test Category","priority":1}' | jamfpro-cli cat create --dry-run

# Preview in a bulk loop
jamfpro-cli scr list -o json | jq -r '.[].id' | while read id; do
  jamfpro-cli scr delete "$id" -n
done
```

Read operations pass through normally; only writes are intercepted.

## Health Monitoring

```bash
# Full instance health dashboard
jamfpro-cli overview

# JSON output for scripting/alerting
jamfpro-cli overview -o json

# Quick status of all configured instances
jamfpro-cli config list --status

# Script-friendly: check a specific environment
jamfpro-cli comp list -p prod -o json > /dev/null 2>&1
if [ $? -eq 0 ]; then
  echo "Prod is reachable and auth works"
elif [ $? -eq 3 ]; then
  echo "Auth failed — check credentials"
else
  echo "Error (exit code $?)"
fi
```

See [[Error Handling & Exit Codes]] for the full exit code table.

## Searching and Filtering

```bash
# Check if a serial number exists
jamfpro-cli comp list -o json | jq -e '.[] | select(.serialNumber=="C02X1234")' > /dev/null \
  && echo "Found" || echo "Not found"

# Find computers running a specific OS
jamfpro-cli comp list -o json \
  | jq '.[] | select(.operatingSystemVersion | startswith("15"))'

# List unmanaged devices
jamfpro-cli comp list -o json | jq '.[] | select(.isManaged == false)'
```

## Scripting Patterns

For reliable scripting, combine these flags:

```bash
# Non-interactive, no color, JSON output
jamfpro-cli comp list --no-input --no-color -o json

# Silent operation (suppress progress output)
jamfpro-cli comp list -q -o json

# Exit code checking in scripts
if ! result=$(jamfpro-cli comp get 42 -o json --no-input 2>/dev/null); then
  echo "Failed to fetch computer 42"
  exit 1
fi
echo "$result" | jq .name
```

See [[CI/CD & Scripting]] for automation-specific patterns.
