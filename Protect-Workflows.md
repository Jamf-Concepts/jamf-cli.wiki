# Protect Workflows

Copy-paste recipes for Jamf Protect administration. For command details, see [[Jamf Protect Commands]]. For shared patterns (apply, scaffold, export), see [[CLI Patterns]].

## Instance Overview

```bash
# Full instance dashboard: endpoint counts, security config, alerts, compliance, roles
jamf-cli protect overview

# Machine-readable overview for alerting pipelines
jamf-cli protect overview -o json
```

## Import Community Analytics and Build a Detection Set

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
jamf-cli protect analytic-sets add-analytic "OpenClaw Detections" --analytic OpenClawDirectoryCreated
jamf-cli protect analytic-sets add-analytic "OpenClaw Detections" --analytic OpenClawGatewayPersistence
jamf-cli protect analytic-sets add-analytic "OpenClaw Detections" --analytic OpenClawInstallation
```

> **Note:** Adding an analytic that already exists in the set is a no-op — safe to run repeatedly.

### Add the set to a plan

Plans reference all components by name, so you can export, edit, and re-apply:

```bash
# Export the current plan — all references are human-readable names
jamf-cli protect plans export "Production Plan" > plan.json

# Add the OpenClaw set using jq
jq '.analyticSets += [{"name": "OpenClaw Detections", "type": "Report"}]' plan.json \
  | jamf-cli protect plans apply --yes
```

### Import other community analytics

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

## Export/Import Round-Trip

Back up a configuration, migrate between tenants, or version-control your Protect settings. Exported files use **names** for all references (not IDs/UUIDs), making them portable across tenants and human-readable for review.

```bash
# Export a plan to JSON — all references are names
jamf-cli protect plans export "Production Plan" > plan.json

# Export to YAML
jamf-cli protect plans export "Production Plan" -o yaml > plan.yaml

# Import into another tenant (names are resolved to IDs automatically)
jamf-cli protect plans apply --from-file plan.json --yes -p protect-staging

# Round-trip an analytic set — analytics referenced by name
jamf-cli protect analytic-sets export "Threat Detection" \
  | jamf-cli protect analytic-sets apply --yes -p protect-staging

# Round-trip a unified logging filter set (v1.27.0+) — filters referenced by name
jamf-cli protect ulfs export "Auth Logging" \
  | jamf-cli protect ulfs apply --yes -p protect-staging

# Export all analytics as individual YAML files
mkdir -p analytics
jamf-cli protect analytics list -o json | jq -r '.[].name' | while read name; do
  jamf-cli protect analytics export "$name" -o yaml > "analytics/${name}.yaml"
done

# Import them all into another tenant
jamf-cli protect analytics import --dir analytics/ -p protect-staging
```

> **Note:** Plans, analytic sets, and all other resources can be exported from one tenant and applied to another as long as the referenced resources (action configs, exception sets, analytics, etc.) exist by the same name in the target tenant.

## Download Installer Package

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

## Download Configuration Profiles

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

## Manage USB Control Rules

Build and update removable storage control policies from the command line.

```bash
# Create a new USB control set
echo '{"Name":"Corporate USB Policy","DefaultMountAction":"Prevented"}' \
  | jamf-cli protect removable-storage-control-sets apply

# Add a vendor exception (allow SanDisk read-only)
jamf-cli protect removable-storage-control-sets add-rule "Corporate USB Policy" \
  --type vendor \
  --mount-action ReadOnly \
  --vendors "SanDisk"

# Add an encryption rule (allow encrypted volumes full access)
jamf-cli protect removable-storage-control-sets add-rule "Corporate USB Policy" \
  --type encryption \
  --mount-action ReadWrite

# Review the current state
jamf-cli protect removable-storage-control-sets get "Corporate USB Policy" -o json

# Remove the vendor rule
jamf-cli protect removable-storage-control-sets remove-rule "Corporate USB Policy" --type vendor

# Export the full set for version control
jamf-cli protect removable-storage-control-sets export "Corporate USB Policy" > usb-policy.json
```

## Manage Exception Sets

Create and modify exception sets to reduce false positives without editing analytics.

```bash
# Create an exception set for development tools
echo '{"Name":"Developer Tools","Description":"Exceptions for dev workflows"}' \
  | jamf-cli protect exception-sets apply

# Add a path exception
jamf-cli protect exception-sets add-exception "Developer Tools" \
  --type Path \
  --value "/usr/local/bin/my-tool" \
  --ignore-activity IGNORE_ACTIVITIES

# Add another exception
jamf-cli protect exception-sets add-exception "Developer Tools" \
  --type Path \
  --value "/opt/homebrew/bin/brew"

# Review the exception set
jamf-cli protect exception-sets get "Developer Tools" -o json

# Remove an exception
jamf-cli protect exception-sets remove-exception "Developer Tools" \
  --type Path \
  --value "/opt/homebrew/bin/brew"

# Export for backup
jamf-cli protect exception-sets export "Developer Tools" > dev-exceptions.json
```

## Group Unified Logging Filters into a Set — v1.27.0+

Filter sets let you assign a batch of unified logging filters to a plan as a unit, rather than managing them one by one.

```bash
# Import the filters you want to group (community YAML schema)
jamf-cli protect unified-logging-filters import --dir ./ulf-filters/

# Create an empty set
echo '{"name":"Auth Logging","description":"Authentication and login events","filters":[]}' \
  | jamf-cli protect ulfs apply

# Add filters one at a time (idempotent)
jamf-cli protect ulfs add-filter "Auth Logging" --filter "Auth Events"
jamf-cli protect ulfs add-filter "Auth Logging" --filter "Screen Sharing"

# Attach the set to a plan
jamf-cli protect plans export "Production Plan" > plan.json
jq '.unifiedLoggingFilterSets += ["Auth Logging"]' plan.json \
  | jamf-cli protect plans apply --yes

# Confirm which plans use the set
jamf-cli protect ulfs get "Auth Logging" -o table
```

> **Note:** A set assigned to a plan cannot be deleted until it is detached. Deleting an individual filter removes it from every set automatically.
