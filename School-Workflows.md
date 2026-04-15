# School Workflows

Copy-paste recipes for Jamf School administration. For command details, see [[Jamf School Commands]]. For shared patterns (apply, scaffold, export), see [[CLI Patterns]].

## Instance Overview

```bash
# Full instance dashboard: device counts, users, classes, apps, locations
jamf-cli school overview

# Machine-readable overview for alerting pipelines
jamf-cli school overview -o json
```

## Device Management

```bash
# List all devices
jamf-cli school dev list

# Export device inventory to CSV
jamf-cli school dev list -o csv --out-file devices.csv

# Get a device by name or serial number
jamf-cli school dev get "Student iPad 01"
jamf-cli school dev get "C02X1234"

# Restart a device and clear the passcode
jamf-cli school dev restart "Student iPad 01" --yes --clear-passcode

# Refresh device information
jamf-cli school dev refresh "Student iPad 01"

# Erase a device and clear activation lock
jamf-cli school dev erase "Decommissioned iPad" --yes --clear-activation-lock
```

### Soft Delete and Restore

School uses `trash` (soft delete) for devices. Trashed devices can be restored.

```bash
# Move a device to trash
jamf-cli school dev trash "Lost iPad" --yes

# Restore a trashed device
jamf-cli school dev restore "Lost iPad"
```

## Device Group Management

```bash
# List all device groups
jamf-cli school dg list

# Create a device group from a JSON scaffold
jamf-cli school dg apply --scaffold > group.json
# ... edit group.json ...
jamf-cli school dg apply --from-file group.json

# Add devices to a group by UDID
jamf-cli school dg add-devices "Lab iPads" --udids "udid1,udid2,udid3"

# Remove devices from a group
jamf-cli school dg remove-devices "Lab iPads" --udids "udid1"

# List group members
jamf-cli school dg members "Lab iPads"

# Export / import round-trip
jamf-cli school dg export "Lab iPads" > group.json
jamf-cli school dg apply --from-file group.json --yes
```

## User Management

```bash
# List all users
jamf-cli school users list

# Get a user by username or email
jamf-cli school users get "jsmith"
jamf-cli school users get "jsmith@school.edu"

# Create or update a user from a JSON file
jamf-cli school users apply --from-file user.json

# Generate a scaffold template
jamf-cli school users apply --scaffold > user.json

# Delete a user
jamf-cli school users delete "jsmith" --yes
```

## Class Administration

```bash
# List all classes
jamf-cli school cls list

# Create a class
jamf-cli school cls apply --scaffold > class.json
# ... edit class.json ...
jamf-cli school cls apply --from-file class.json

# Assign students and teachers to a class
jamf-cli school cls assign-users "Math 101" --students "101,102,103" --teachers "42"

# List devices in a class
jamf-cli school cls devices "Math 101"

# Export a class for backup
jamf-cli school cls export "Math 101" > math101.json
```

## DEP Enrollment

```bash
# List all DEP devices
jamf-cli school dep list

# Get a DEP device by serial number
jamf-cli school dep get "C02X1234"
```

## Multi-Instance Operations

School profiles work with the `multi` command for managing multiple School instances.

```bash
# Overview across all school instances
jamf-cli multi --filter 'school-*' -- school overview

# List devices across all school instances
jamf-cli multi --filter 'school-*' -- school dev list -o table
```

## Platform API with School

When platform gateway credentials are configured alongside School credentials, Platform commands are available under the `school` namespace.

```bash
# List blueprints
jamf-cli school bp list

# DDM declaration report for a device
jamf-cli school ddm device C02X1234

# Full blueprint management is available — see Platform Workflows
jamf-cli school bp get "iPad Standard"
jamf-cli school bp apply --from-file blueprint.json
```

See [[Platform Workflows]] for full blueprint and DDM report recipes.
