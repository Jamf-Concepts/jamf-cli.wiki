# Platform Workflows

Copy-paste recipes for Platform API administration. Requires platform gateway authentication — see [[Setup Guide#Jamf Pro Quick Start — Platform Gateway (Recommended)]]. For command details, see [[Platform API Commands]]. For shared patterns (apply, scaffold, export), see [[CLI Patterns]].

## Blueprint Management

```bash
# List all blueprints
jamf-cli pro blueprints list

# Create a blueprint from a JSON file
jamf-cli pro blueprints apply --from-file blueprint.json

# Generate a scaffold template, edit, then create
jamf-cli pro blueprints apply --scaffold > blueprint.json
# ... edit blueprint.json ...
jamf-cli pro blueprints apply --from-file blueprint.json

# Deploy a blueprint to its target groups
# (Platform commands take a positional <id> — use --name to look up by name)
jamf-cli pro blueprints deploy --name "macOS Standard"

# Check deployment status
jamf-cli pro blueprints report --name "macOS Standard"

# Undeploy (remove from devices)
jamf-cli pro blueprints undeploy --name "macOS Standard"

# Clone a blueprint for testing (clone is the exception — names positionally)
jamf-cli pro blueprints clone "macOS Standard" "macOS Standard - Staging"

# Export / import round-trip
jamf-cli pro blueprints export --name "macOS Standard" -o yaml > bp.yaml
# ... edit, transfer to another tenant ...
jamf-cli pro blueprints apply --from-file bp.yaml --yes
```

## Import a Classic Configuration Profile as a Blueprint

The fastest path from a legacy mobileconfig to a native DDM blueprint. Compatible payloads are automatically converted to native DDM components; the rest are wrapped in a configuration-profile component.

```bash
# Import a macOS config profile, auto-converting compatible DDM payloads
jamf-cli pro blueprints import-profile "Passcode Policy"

# Import and strip Apple defaults (reduces noise from UI-generated profiles)
jamf-cli pro blueprints import-profile "My Restrictions" --strip-defaults

# Import a mobile device profile
jamf-cli pro blueprints import-profile "MDM Restrictions" --type mobile

# Skip DDM conversion and wrap all payloads as a legacy configuration-profile component
jamf-cli pro blueprints import-profile "My Restrictions" --legacy

# Override the blueprint name
jamf-cli pro blueprints import-profile "FileVault Settings" --blueprint-name "FileVault Blueprint"

# Set the blueprint scope explicitly — required when the profile isn't scoped to any device group
jamf-cli pro blueprints import-profile "Software Update" --computer-group "All Managed Macs"

# Target a specific profile by Classic API ID when display names collide
jamf-cli pro blueprints import-profile 42
```

> **Since v1.24.0:** import-profile skips the payload types blueprints hard-disables (with a warning; `--include-unsupported` sends them anyway) and requires the resulting scope to include at least one device group — use `--computer-group` / `--mobile-device-group` to set or override it.
>
> **Since v1.27.0:** display names are not unique in Jamf Pro, so `import-profile` also accepts a Classic API **ID** positionally — an all-digit argument is an ID, anything else a display name (use `--name` for a profile literally named `"2024"`). An ambiguous name prompts you to pick; under `--no-input` it errors with the matching IDs. `components configuration-profile` takes `--id` for the same purpose.
>
> **Since v1.25.2:** a payload whose type the blueprints API doesn't accept standalone — `com.apple.MCX`, `com.apple.Safari`, `com.apple.SoftwareUpdate`, `com.apple.Terminal`, third-party preference domains, and ~35 others — is now delivered as Application & Custom Settings (MCX) instead of failing the whole import with an opaque `Failed to validate configuration.` 400. Stock Restrictions and Login Window profiles that previously created nothing now import cleanly. MCX unwrapping is also narrower and no longer makes a live GitHub call. See [[Platform API Commands#How payload types are actually delivered — v1.25.2+]] for the full model.

## Blueprint Component Scaffolds

DDM component JSON scaffolds are available offline (no API call needed):

```bash
# List all available DDM component types
jamf-cli pro blueprints components list

# Print the configuration JSON scaffold for a component (no auth required)
jamf-cli pro blueprints components scaffold passcode-settings
jamf-cli pro blueprints components scaffold software-update-settings
jamf-cli pro blueprints components scaffold com.jamf.ddm.safari-settings

# Convert a local .mobileconfig to a configuration-profile component
jamf-cli pro blueprints components configuration-profile --from-file profile.mobileconfig

# Download and convert a profile from Jamf Pro by ID or name
jamf-cli pro blueprints components configuration-profile --id 42
jamf-cli pro blueprints components configuration-profile --name "Firewall Settings"
jamf-cli pro blueprints components configuration-profile --name "Managed Restrictions" --type mobile

# Strip Apple-default keys before converting (fetches schemas from GitHub)
jamf-cli pro blueprints components configuration-profile --from-file profile.mobileconfig --strip-defaults

# Convert a raw preference-domain plist (no Apple payload metadata)
jamf-cli pro blueprints components configuration-profile-plist \
  --from-file com.apple.dock.plist --payload-type com.apple.dock
```

## Compliance Benchmarks

Manage mSCP compliance benchmarks — create from baselines, monitor compliance, and drill into per-device results.

```bash
# List available mSCP baselines (starting points)
jamf-cli pro baselines list

# Create a benchmark from a baseline
jamf-cli pro compliance-benchmarks apply --from-file benchmark.json

# List benchmarks to find the benchmark ID
jamf-cli pro compliance-benchmarks list

# Show per-rule compliance stats for a benchmark (by ID, or by title with --name since v1.24.0)
jamf-cli pro benchmark-reports rules <benchmark-id>
jamf-cli pro benchmark-reports rules --name "CIS macOS 15"

# Drill into devices for a specific rule
jamf-cli pro benchmark-reports devices <benchmark-id> --rule-id <rule-id>

# Overall compliance percentage
jamf-cli pro benchmark-reports compliance-percentage --name "CIS macOS 15"
```

### Scaffold from Baseline

Generate a pre-populated benchmark scaffold with all rules from a specific baseline, ready to edit and apply:

```bash
# List baselines to find the baseline ID
jamf-cli pro baselines list

# Generate a scaffold pre-populated with all rules from that baseline
jamf-cli pro compliance-benchmarks apply --scaffold-from-baseline "<baseline-id>"

# Edit the scaffold and create
jamf-cli pro compliance-benchmarks apply --scaffold-from-baseline "<baseline-id>" > benchmark.json
# ... edit benchmark.json (title, target groups, rule settings) ...
jamf-cli pro compliance-benchmarks apply --from-file benchmark.json
```

### Export and Clone Benchmarks

Benchmarks are portable across tenants — export replaces device group IDs with names.

```bash
# Export a benchmark as portable YAML (group IDs replaced with names)
jamf-cli pro compliance-benchmarks export "CIS macOS 15" -o yaml > cis-benchmark.yaml

# Apply to another tenant (names are resolved to IDs automatically)
jamf-cli pro compliance-benchmarks apply --from-file cis-benchmark.yaml -p staging-platform

# Clone a benchmark with a new title (copies all rules and configuration)
jamf-cli pro compliance-benchmarks clone "CIS macOS 15" "CIS macOS 15 - Staging"

# Clone and point to different target device groups
jamf-cli pro compliance-benchmarks clone "CIS macOS 15" "CIS macOS 15 - Test" \
  --computer-group "Test Devices"
```

## DDM Declaration Reports

Check Declarative Device Management deployment status across your fleet.

```bash
# Declaration report for a specific device (by device ID) — --filter is required
jamf-cli pro ddm-reports device declarations <device-id> --filter 'active==true'

# List all devices reporting a specific declaration — --filter is required
jamf-cli pro ddm-reports declaration devices "com.apple.configuration.passcode" --filter 'active==true'

# Show only devices with failures and error reasons
jamf-cli pro ddm-reports errors "com.apple.configuration.passcode"
```

> **Note:** `device declarations` and `declaration devices` require `--filter` (RSQL) — without it they fail with `required flag(s) "filter" not set`. Use `--filter 'validityState=="INVALID"'` to see only failing declarations. See [[Platform API Commands#DDM Reports (ddm)]] for the full list of allowed filter fields.

## Platform Reports and Audit

Aggregate Platform API data into operational reports. These work alongside existing Pro reports and aggregate automatically in `multi` mode.

```bash
# Blueprint deployment overview
jamf-cli pro report blueprint-status

# Compliance rule breakdown
jamf-cli pro report compliance-rules "CIS macOS 15"

# Non-compliant devices
jamf-cli pro report compliance-devices "CIS macOS 15"

# DDM declaration health
jamf-cli pro report ddm-status

# Full audit with platform checks
jamf-cli pro audit

# Only platform checks
jamf-cli pro audit --checks platform
```
