# Platform API Commands

Platform API commands operate on shared Jamf Platform services — blueprints, compliance benchmarks, DDM reports, and unified device management. These services are not specific to Jamf Pro; they are platform-level capabilities that span tenants. As the Jamf Platform evolves, a single set of API credentials will be able to manage resources across Jamf Pro, Jamf Protect, and Jamf School tenants.

Today, Platform API commands are accessed via `jamf-cli pro` and require platform gateway authentication (`auth-method: platform`). See [[Setup Guide#Jamf Pro Quick Start — Platform Gateway (Recommended)]] for setup instructions.

For shared CLI patterns (apply, scaffold, pagination, dry-run), see [[CLI Patterns]].

> **Note:** The Platform API is currently in **beta**. See the [Platform API documentation](https://developer.jamf.com/platform-api/reference/getting-started-with-platform-api) for details.

Platform commands are always visible in `pro --help`, but return a clear error with setup instructions when platform auth is not configured.

## Aliases

| Command | Alias |
|---------|-------|
| `blueprints` | `bp` |
| `compliance-benchmarks` | `cb` |
| `platform-devices` | `pdev` |
| `platform-device-groups` | `pdg` |
| `ddm-reports` | `ddm` |

## Blueprints (`bp`)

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

### Blueprint Scope Management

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

### Blueprint Components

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

### Import Classic Profile as Blueprint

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

## Compliance Benchmarks (`cb`)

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

## Platform Devices (`pdev`)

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

## Platform Device Groups (`pdg`)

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

## DDM Reports (`ddm`)

Declarative Device Management reporting — check declaration deployment status across your fleet.

```bash
# Get the declaration report for a specific device (by serial or UUID)
jamf-cli pro ddm device C02X1234

# List devices reporting a specific declaration
jamf-cli pro ddm declaration "com.apple.configuration.passcode" --sort deviceName:asc

# List devices with failed/invalid declarations and error reasons
jamf-cli pro ddm errors "com.apple.configuration.passcode"
```

## Platform Reports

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

## Auth Token

Print a valid Jamf Platform Gateway access token. The token is automatically refreshed if expired.

```bash
# Print token as JSON (includes expiry)
jamf-cli platform auth token

# Extract just the token string for scripting
jamf-cli platform auth token --field token

# Force a fresh token exchange (ignores cache)
jamf-cli platform auth token --refresh
```

Output:

```json
{
  "token": "eyJhbGciOi...",
  "expires_at": "2026-04-15T15:30:00Z"
}
```

| Flag | Description |
|------|-------------|
| `--refresh` | Force a new token exchange, ignoring any cached token |

## Platform Audit Checks

When platform gateway auth is active, `pro audit` automatically includes platform-specific checks:

```bash
# Run all audit checks (includes platform when configured)
jamf-cli pro audit

# Run only platform checks
jamf-cli pro audit --checks platform
```

Platform checks include: undeployed blueprints, deployment failures, stale blueprints, benchmark updates needed, monitor-only benchmarks, empty platform scope, and failed DDM declarations.
