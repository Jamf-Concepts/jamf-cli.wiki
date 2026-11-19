# Jamf School Commands

Jamf School commands live under the `school` namespace. Jamf School authenticates with an API key (network ID + API key), and commands reference School resources **by name** where the API allows it. For shared CLI patterns (apply, scaffold, dry-run), see [[CLI Patterns]].

```
jamf-cli school <resource> <action> [flags]
```

## Aliases

| Command | Alias |
|---------|-------|
| `devices` | `dev` |
| `device-groups` | `dg` |
| `classes` | `cls` |
| `locations` | `loc` |
| `dep-devices` | `dep` |
| `ibeacons` | `ib` |
| `blueprints` | `bp` |
| `ddm-reports` | `ddm` |

```bash
jamf-cli school dev list    # same as: jamf-cli school devices list
jamf-cli school dg list     # same as: jamf-cli school device-groups list
jamf-cli school cls list    # same as: jamf-cli school classes list
```

## Overview

The `overview` command fetches every School API endpoint in parallel and prints one summary of the instance:

- **Devices**: device count, device group count
- **Users & Organization**: users, user groups, classes
- **Content**: profiles, apps
- **Infrastructure**: locations, DEP devices
- **Platform** (conditional): blueprint count, shown only when platform gateway auth is configured

```bash
jamf-cli school overview              # table format
jamf-cli school overview -o json      # JSON for scripting
```

## Open the Web Interface

`school open` launches the Jamf School web interface at the URL the profile is configured with. It carries `jamf:no-auth`, makes no request and reads no credentials, so it works on a profile that is only half configured.

```bash
# Open the console for the current profile
jamf-cli school open

# Print the URL instead of launching a browser
jamf-cli school open --print

# Take the URL as data
jamf-cli school open --field url
```

**The URL ladder mirrors `resolveSchoolClient`:** `--url`, then `JAMFSCHOOL_URL`, then the profile. There is no `JAMF_URL` fallback, and the absence is declared rather than left out: an exported `JAMF_URL` names a Jamf Pro instance and must not open it under a Jamf School label.

The URL is printed rather than launched under any of `--print`, `--no-input`, `--dry-run`, `--out-file`, `--field`, `--select`, or a non-terminal stdout, so `jamf-cli school open | pbcopy` and a CI job both get the URL instead of a failed launch; consume it with `-o json` or `--field url`. On the launch path stdout stays empty and the note goes to stderr. `$BROWSER` wins where it is set, otherwise the platform's own opener. A URL that is not absolute `http` or `https` is refused on the print path as well as the launch path: the value arrives from a config profile, a platform opener hands a foreign scheme to the OS handler registry, and a printed bad URL gets pasted.

`pro open` is the same command for Jamf Pro, with 139 named sections and a `--list`; see [[Jamf Pro Commands]].

## Devices (`dev`)

The CLI resolves a device by exact UDID, then serial number, then name. Since v1.32.0 it refuses a value that matches two devices and names each candidate; before, it picked one. A confirmation names the device it resolved by name, serial and UDID. The other School commands that take a name (users, profiles, apps, classes, groups, device groups, locations, iBeacons) refuse a name two records share.

```bash
# List all devices
jamf-cli school devices list
jamf-cli school devices list -o table

# Get a device by name, serial number, or UDID
jamf-cli school devices get "MacBook-Pro"
jamf-cli school devices get "C02X1234"

# Get every device a file names, one ID, serial number or name per line (v1.38.0+)
jamf-cli school devices get --list-file devices.txt
```

### Device actions

All device actions take a positional `<name-or-udid>` argument and require `--yes` for confirmation.

```bash
# Restart a device
jamf-cli school devices restart "MacBook-Pro" --yes

# Restart and clear the passcode
jamf-cli school devices restart "MacBook-Pro" --yes --clear-passcode

# Refresh device information
jamf-cli school devices refresh "MacBook-Pro"

# Refresh and clear pending errors
jamf-cli school devices refresh "MacBook-Pro" --clear-errors

# Unenroll a device (destructive)
jamf-cli school devices unenroll "MacBook-Pro" --yes

# Erase a device (destructive)
jamf-cli school devices erase "MacBook-Pro" --yes

# Erase and clear activation lock
jamf-cli school devices erase "MacBook-Pro" --yes --clear-activation-lock

# Clear activation lock
jamf-cli school devices clear-activation-lock "MacBook-Pro" --yes

# Move a device to trash (soft delete)
jamf-cli school devices trash "MacBook-Pro" --yes

# Restore a trashed device
jamf-cli school devices restore "MacBook-Pro"
```

### Device action flags

| Action | Flags |
|--------|-------|
| `restart` | `--yes`, `--clear-passcode` |
| `refresh` | `--clear-errors` |
| `unenroll` | `--yes` |
| `erase` | `--yes`, `--clear-activation-lock` |
| `clear-activation-lock` | `--yes` |
| `trash` | `--yes` |
| `restore` | (none) |

> **Note:** School uses `trash` (soft delete) instead of `delete` for devices. Use `restore` to recover a trashed device.

## Device Groups (`dg`)

```bash
# List all device groups
jamf-cli school device-groups list

# Get a device group by name
jamf-cli school device-groups get "All iPads"

# Create or update a device group
jamf-cli school device-groups apply --from-file group.json --yes

# Print a JSON scaffold template
jamf-cli school device-groups apply --scaffold

# Export a device group (round-trippable to apply)
jamf-cli school device-groups export "All iPads"

# Delete a device group
jamf-cli school device-groups delete "Test Group" --yes

# List group members (UDIDs)
jamf-cli school device-groups members "All iPads"

# Add devices to a group (by UDID)
jamf-cli school device-groups add-devices "Manual Group" --udids "udid1,udid2,udid3"

# Remove devices from a group
jamf-cli school device-groups remove-devices "Manual Group" --udids "udid1,udid2"
```

## Users

Users are resolved by username or email address.

```bash
# List all users
jamf-cli school users list

# Get a user by username or email
jamf-cli school users get "jsmith"
jamf-cli school users get "jsmith@school.edu"

# Create or update a user (upsert by username)
jamf-cli school users apply --from-file user.json --yes

# Print a JSON scaffold template
jamf-cli school users apply --scaffold

# Export a user
jamf-cli school users export "jsmith"

# Delete a user
jamf-cli school users delete "jsmith" --yes
```

## Groups (User Groups)

```bash
# List all user groups
jamf-cli school groups list

# Get a group by name
jamf-cli school groups get "Teachers"

# Create or update a group
jamf-cli school groups apply --from-file group.json --yes

# Print a JSON scaffold template
jamf-cli school groups apply --scaffold

# Export a group
jamf-cli school groups export "Teachers"

# Delete a group
jamf-cli school groups delete "Old Group" --yes
```

## Classes (`cls`)

```bash
# List all classes
jamf-cli school classes list

# Get a class by name
jamf-cli school classes get "Math 101"

# Create or update a class
jamf-cli school classes apply --from-file class.json --yes

# Print a JSON scaffold template
jamf-cli school classes apply --scaffold

# Export a class
jamf-cli school classes export "Math 101"

# Delete a class
jamf-cli school classes delete "Old Class" --yes

# Assign users to a class
jamf-cli school classes assign-users "Math 101" --students "id1,id2" --teachers "id3"

# List devices in a class
jamf-cli school classes devices "Math 101"
```

### assign-users flags

| Flag | Description |
|------|-------------|
| `--students` | Comma-separated student IDs to assign |
| `--teachers` | Comma-separated teacher IDs to assign |

## Profiles (Read-Only)

```bash
# List all configuration profiles
jamf-cli school profiles list

# Get a profile by name
jamf-cli school profiles get "Wi-Fi Settings"
```

> **Note:** Profiles are read-only in the School API. Use the Jamf School console to create or modify profiles.

## Apps

```bash
# List all apps
jamf-cli school apps list

# Get an app by name
jamf-cli school apps get "Pages"

# Add an app (requires Adam ID from Apple)
jamf-cli school apps create --from-file app.json

# Print a JSON scaffold template
jamf-cli school apps create --scaffold

# Move an app to trash (soft delete)
jamf-cli school apps trash "Unused App" --yes
```

> **Note:** School uses `trash` (soft delete) for apps instead of `delete`. App creation requires an `AdamID` (the Apple App Store identifier).

## Locations (`loc`)

```bash
# List all locations
jamf-cli school locations list

# Get a location by name
jamf-cli school locations get "Main Campus"
```

> **Note:** Locations are read-only in the School API.

## iBeacons (`ib`)

```bash
# List all iBeacons
jamf-cli school ibeacons list

# Get an iBeacon by name
jamf-cli school ibeacons get "Library Beacon"

# Create or update an iBeacon
jamf-cli school ibeacons apply --from-file beacon.json --yes

# Print a JSON scaffold template
jamf-cli school ibeacons apply --scaffold

# Export an iBeacon
jamf-cli school ibeacons export "Library Beacon"

# Delete an iBeacon
jamf-cli school ibeacons delete "Old Beacon" --yes
```

## DEP Devices (`dep`)

```bash
# List all DEP (Automated Device Enrollment) devices
jamf-cli school dep-devices list

# Get a DEP device by serial number
jamf-cli school dep-devices get "C02X1234"
```

> **Note:** DEP devices are read-only. Manage enrollment in the Jamf School console.

## Platform API Commands (Optional)

With platform gateway credentials configured alongside School credentials, the `school` namespace gains the Platform API commands it shares with `pro`: blueprints and DDM reports.

Platform access takes separate credentials (client ID, client secret, tenant ID, gateway URL), set through environment variables or the profile's platform fields. See [[Setup Guide#Jamf School Quick Start]] for configuration details.

> **The `school` resolver takes a tenant ID.** It reads `JAMF_TENANT_ID` or the profile's `tenant-id` and sends `X-Tenant-Id`. `--environment-id` / `JAMF_ENVIRONMENT_ID` reaches no `school` command, even though the specs declare environment scope (`jamf-cli commands -o json` shows `"scopes": ["environment"]` on `school blueprints list`). With no tenant ID resolved, the CLI builds no platform client and sends no request: the command reports `this command requires platform gateway auth`. A profile's scope level travels with that profile's own credentials, so a `JAMF_CLIENT_ID` naming a different integration leaves the profile's level unused; the CLI then appends a note naming the profile and the level it holds. Under `pro`, the same commands take either level.

```bash
# List blueprints (requires platform auth)
jamf-cli school blueprints list

# Get a blueprint: Platform commands take a positional <id>, so look up by --name
jamf-cli school blueprints get --name "iPad Standard"

# DDM declaration report for a device (by device ID); --filter is required
jamf-cli school ddm-reports device declarations <device-id> --filter 'active==true'
```

For full Platform command documentation, see [[Platform API Commands]].

## Auth

School authenticates with an API key, so the namespace has no `auth token` command.
