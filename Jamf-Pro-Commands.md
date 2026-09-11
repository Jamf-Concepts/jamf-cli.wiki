# Jamf Pro Commands

Jamf Pro commands live under the `pro` namespace. For shared CLI patterns (apply, scaffold, pagination, patch, dry-run, destructive ops), see [[CLI Patterns]].

```
jamf-cli pro &lt;resource&gt; &lt;action&gt; [flags]
```

> **Since v1.27.0** the generated commands are built against the **Jamf Pro 11.31.0** API spec, which adds `pro environment-type get` (cloud services environment type), `pro digicert privilege-check` (DigiCert account permissions), and `pro smtp-server allowed-auth-types`.

> **Since v1.29.0 `pro` resource names come from the API's own tags and URL paths, not from spec filenames.** 38 resources were renamed, 24 merged and 13 split. 100 former names resolve to their replacement until **2027-03-09**, printing a warning that names it — the warning is not silenced by `--quiet` or `--no-hints`. Three refuse instead, their endpoints no longer being ingested, and 48 invocations moved their *operation* as well, so the resource alias resolves and the subcommand then does not exist; each of those refuses with the new invocation named. The full old → new table is in [[Pro Command Renames]]. This page uses the new names throughout.

> **On a platform gateway profile (`auth-method: platform`), 59 `pro` command entries are refused before a request is sent**, with exit code **8** and `Refused by policy`. The MDM device actions are the ones that hurt: `pro computers lock`/`restart`/`shutdown` and sixteen `pro mobile-devices` actions among them. See [Gateway Profiles: Refused Commands](#gateway-profiles-refused-commands) below and [[Platform API GA Migration]].

> **Where the Platform API lives.** Jamf Platform API commands are reached through this same `pro` namespace: blueprints, compliance benchmarks, platform devices, DDM reports. See [[Platform API Commands]]. The three exceptions are **Jamf AI Governance, Jamf Account and platform audit**, which are not Jamf Pro surfaces and live under a top-level `platform` namespace. See [[Jamf Platform Commands]].

## Aliases

These are **curated, permanent and silent**. They are not the same thing as the retired resource names in [[Pro Command Renames]], which also resolve but print a deprecation warning and stop working after 2027-03-09.

| Command | Alias |
|---------|-------|
| `computer-inventory` | `computers`, `comp` |
| `mobile-devices` | `md` |
| `scripts` | `scr` |
| `buildings` | `bld` |
| `categories` | `cat` |
| `departments` | `dept` |
| `group-tools` | `gt` |
| `api-roles` | `ar` |
| `api-integrations` | `ai` |
| `jamf-protect` | `jp` |
| `computer-groups-smart-groups` | `smart-computer-groups` |
| `jamf-cloud-distribution-service` | `jcds` |
| `jamf-cloud-distribution-service-files` | `jcds-files` |
| `device` | `dev` |
| `config` | `cfg` |

`jcds` and `jcds-files` are the one pair that moved *off* the retiring list and onto this one: 37 characters is not a name anyone types. The Platform API resources reached through `pro` carry their own aliases (`bp`, `cb`, `pdev`, `pdg`, `ddm`) — see [[Platform API Commands]].

```bash
jamf-cli pro computers list          # same as: jamf-cli pro comp list
jamf-cli pro mobile-devices list -o table   # same as: jamf-cli pro md list -o table
jamf-cli pro scripts list           # same as: jamf-cli pro scr list
```

## Overview

The `overview` command fetches data from ~39 API endpoints in parallel and displays a consolidated summary of your Jamf Pro instance. When platform gateway auth is active, it also includes Platform API data.

- **Health &amp; Alerts**: active alerts, server health, SLASA/CSA scopes
- **Instance**: server URL, Jamf Pro version, gateway URL (platform auth)
- **Fleet**: managed/unmanaged computer and mobile device counts, check-in frequency
- **Enrollment &amp; Certificates**: ADE instances with per-instance token expiry, VPP locations with per-location token expiry, APNs certificate status, MDM auto-renewal, DEP sync status, prestages
- **Configuration**: policies, config profiles, packages, scripts, patch titles, App Installers, eBooks, webhooks
- **Organization**: sites, buildings, departments, categories, computer smart/static groups, mobile smart/static groups, static user groups
- **Features**: SSO (SAML + Admin), volume purchasing, DEP, cloud deployments, patch management, SMTP

```bash
jamf-cli pro overview              # table format
jamf-cli pro overview -o json      # JSON for scripting
```

## Computers (`comp`)

> **These commands send `/v4/computers-inventory`**, and `get` reads the v4 detail endpoint. The generated subcommands retry the lower versions in descending order on a `404` (`/v3`, then `/v2`, then `/v1`) and warn on stderr, so an instance still on an older API keeps working. `pro comp erase` and `pro comp remove-mdm` are hand-written and send `/v4/computers-inventory/{id}/…` with **no** fallback, so an instance that does not serve v4 answers `404`. Flags, targeting and confirmation are unchanged.
>
> Through a gateway profile, `-v` shows the GA path shape (`/pro/v4/…`, with no `/api` segment) and the default section set:
>
> ```
> GET https://eu.api.jamfcloud.com/pro/v4/computers-inventory?section=GENERAL&section=HARDWARE&section=OPERATING_SYSTEM&page=0&page-size=100
> ```

`list` and `get` hit the detail endpoint and return the `GENERAL` section by default. Use `--section` to include additional sections such as `HARDWARE`, `OPERATING_SYSTEM`, `SECURITY`, `USER_AND_LOCATION`, or `DISK_ENCRYPTION`. The flag is repeatable. Run `jamf-cli pro computers list --help` for the full section list supported by the Jamf Pro API.

```bash
jamf-cli pro computers list --all -o table                  # List all computers
jamf-cli pro computers list --sort general.name:asc         # Sorted by name
jamf-cli pro computers list --section HARDWARE --section OPERATING_SYSTEM  # Add hardware + OS columns
jamf-cli pro computers get 42 -o json                       # Get a single computer by ID
jamf-cli pro computers get --name "Neil's MacBook"          # Get by name
jamf-cli pro computers get --serial C02X1234                # Get by serial number
jamf-cli pro computers get 42 --section HARDWARE --section SECURITY  # Include hardware + security detail
jamf-cli pro computers list --field general.name            # Just the names
```

> **Note:** the resource is `computer-inventory`; `computers` and `comp` are permanent aliases of it. `computers-inventory` also still resolves but warns and retires on 2027-03-09. Filter and sort fields live inside sections (e.g. `general.name`, `hardware.serialNumber`). Run `jamf-cli pro computers list --help` for the full list.

> **Inventory collection custom paths are on v2, which narrowed the `scope` enum.** `pro computer-inventory-collection-settings-custom-path create` sends `POST /v2/computer-inventory-collection-settings/custom-path`, whose `scope` accepts **`APP` only** (case-sensitive). The withdrawn v1 accepted `[APP, FONT, PLUGIN]`. The Pro generator renders no allowed-value lists, so nothing in `--help` says so, and a `FONT` or `PLUGIN` path that used to work now answers a `400`.

## Mobile Devices (`md`)

`list` uses the detail endpoint with `--section` support (`get` returns the full device record and does not take `--section`). `list` shows serial number and model columns in the default table by fetching `HARDWARE` for you. Common sections include `GENERAL`, `HARDWARE`, `USER_AND_LOCATION`, `SECURITY`, `APPLICATIONS`, `NETWORK`, and `CERTIFICATES`. Run `jamf-cli pro mobile-devices list --help` for the full list.

```bash
jamf-cli pro mobile-devices list --all -o table            # List all mobile devices (includes hardware by default)
jamf-cli pro mobile-devices list --section USER_AND_LOCATION  # Include assigned user
jamf-cli pro mobile-devices get 7                          # Get a single device by ID
jamf-cli pro mobile-devices get --serial F4K3SER1AL        # Get by serial number
jamf-cli pro mobile-devices get --udid XXXXXXXX-XXXX-...   # Get by UDID
jamf-cli pro mobile-devices list --section SECURITY --section NETWORK  # Multiple detail sections (list only)
```

## Scripts (`scr`)

```bash
jamf-cli pro scripts list -o table                 # List scripts
jamf-cli pro scripts get 15 -o json                # Get a script by ID
jamf-cli pro scripts apply --scaffold > s.json     # Generate template, edit, then apply
cat s.json | jamf-cli pro scripts apply --yes
jamf-cli pro scripts delete --name "Deploy Agent" --yes  # Delete by name
```

## Buildings (`bld`), Categories (`cat`), Departments (`dept`)

```bash
jamf-cli pro buildings list -o table                 # List buildings
jamf-cli pro buildings get --name "HQ" -o yaml       # Get a building by name
jamf-cli pro categories list --field name            # Category names only

# Apply (upsert) — create or replace by name
echo '{"name":"HQ","city":"Cupertino"}' | jamf-cli pro buildings apply --yes
echo '{"name":"Security","priority":1}' | jamf-cli pro categories apply --yes

# Scaffold → edit → apply
jamf-cli pro departments apply --scaffold > d.json
cat d.json | jamf-cli pro departments apply --yes

# Delete by name
jamf-cli pro buildings delete --name "Old Office" --yes
jamf-cli pro categories delete --name "Unused Category" --yes
```

## Classic API Output Formats

Classic API commands (`classic-*`) return raw XML by default, the native wire format. Use `-o` to convert:

| Format | Description |
|--------|-------------|
| (none) / `-o xml` | Pretty-printed XML (default for Classic API) |
| `-o raw` | Exact bytes from the API, no processing |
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

## Classic API Writes: `--from-file`, `--set`, `--scaffold`

Classic `create` and `update` read their XML body from **`--from-file`**, from **`--set`**, or, with neither flag, from stdin. `apply` takes `--from-file` or `--set` the same way.

```bash
# From a file
jamf-cli pro classic-network-segments create --from-file segment.xml

# From stdin
cat segment.xml | jamf-cli pro classic-network-segments create

# Print a complete XML template, edit it, send it
jamf-cli pro classic-network-segments create --scaffold > segment.xml

# Build the whole body from flags — no file, no XML to write
jamf-cli pro classic-network-segments create \
  --set name="Amsterdam Office" \
  --set starting_address=10.1.1.1 \
  --set ending_address=10.1.1.254

# Rename an existing segment and change nothing else
jamf-cli pro classic-network-segments update --name "Amsterdam Office" --set name="AMS Office"
```

`--scaffold` and `--set` are available on **114 of the 117** Classic `create`/`update`/`apply` commands, across 44 of the 45 Classic resources that carry those verbs. The one exception is `classic-computer-configs`, a dead resource that binds no request-body schema; it still takes `--from-file` and stdin, and it is refused on a gateway profile anyway. `classic-patch-titles` was the other exception until the v2082 spec ingest restored its binding, so its writes now carry `--scaffold`, `--set` and enum help.

`--help` on these commands now renders what the wire will not teach you: the required fields, the optional top-level sections, every enum's allowed values, and which fields carry credentials.

> **`--from-file` on `create`/`update` is new.** Previously only `apply` took a file and `create`/`update` were stdin-only, which put them out of reach for callers that hand the CLI a body another way (AutoPkg's `JamfCLIRunner`, for one). A Classic body can carry a credential, so it belongs in a file, never in a flag value or in `argv`.

### `--set` builds the whole body

Classic `--set` is **not** the Platform/Security Cloud `--set`, which overlays onto a `--from-file` body. Classic `--set` builds the entire body, so it is **mutually exclusive with `--from-file`**:

```
--set and --from-file are mutually exclusive; --set builds the whole body, so pass the file
alone or set fields alone
```

That works because **a Classic `PUT` is a partial update**: fields the body omits keep their current values. A body carrying only `<name>` renames a network segment and leaves its address range, its override flags and a group's whole `criteria` array intact, so `--set` alone is a valid update, with no fetch-merge cycle.

Piping XML to stdin *and* passing `--set` is a warning rather than an error (`warning: --set builds the whole body; ignoring stdin`), because an empty stdin is what a CI runner hands every process.

### Why the validation matters more here

The Classic API hides a malformed body rather than reporting it. Wire-checked:

| You send | The API answers |
|----------|-----------------|
| An element the schema does not declare | `201`, and the element is silently dropped |
| A value outside an enum | `201`, and the field reads back as the default (`frequency: "Twice per fortnight"` becomes `Once per computer`) |
| A missing required field | `409`, with the field named inside an **HTML** error page, one field per response |

So `--set` refusing an unknown field and an out-of-enum value is the only validation this CLI performs that the server does not (each refusal exits **1**), and the **Allowed values:** block in `--help` is the part the wire will never teach you. A `[]` suffix on a dotted path there means it is each *element* of an array that is constrained: `account_maintenance.accounts[].action: Create | Reset | Delete | DisableFileVault` on `classic-policies create`, for instance.

```
--set bogus: network_segment_post declares no such field. Settable here: building, department, ...
--set general.frequency: "Twice per fortnight" is not one of Once per computer,
  Once per user per computer, ... (the Classic API accepts an out-of-range value and
  silently substitutes its default, so this is refused here)
```

An **empty** value for an enum field is refused too. `--set general.frequency="$FREQ"` with `FREQ` unset used to send `<frequency></frequency>`, which the API answered `200` while silently resetting the policy's execution frequency to `Once per computer`:

```
$ jamf-cli pro classic-policies create --set general.name=X --set general.frequency=
--set general.frequency: an empty value is not one of Once per computer, Once per user per
computer, Once per user, Once every day, Once every week, Once every month, Ongoing; omit
the flag to leave the field unchanged (a shell variable that expanded to nothing is the
usual cause)
```

A non-enum field still accepts `key=` and renders an empty element, because clearing a field is a legitimate edit.

### Credentials go in a file, never in `--set`

`--set` refuses a credential field outright (exit **1**), and credential fields are kept out of shell completion:

```
$ jamf-cli pro classic-directory-bindings create --set name=X --set password=hunter2
--set password: password carries a credential and cannot be passed as a flag value, where it
would land in shell history, ps output and CI logs; put the whole body in a file and use
--from-file
```

A secret the schema does not declare gets the *unknown-field* refusal instead, which reads differently and is worth being able to tell apart:

```
$ jamf-cli pro classic-distribution-points create --set name=X --set ws_password=hunter2
--set ws_password: distribution_point_post declares no such field. Settable here:
connection_type, context, enable_load_balancing, ... Run --scaffold for the whole shape,
or use --from-file for a field the spec does not know
```

Affected resources include distribution points, SMTP servers, LDAP servers, directory bindings, VPP accounts, disk-encryption configurations (the institutional FileVault recovery keystore and its key material included) and JWT configurations (the signing key). Each command's `--help` lists its own under **Credential fields (`--from-file` only, never `--set`)**.

### A policy scaffold cannot be sent unedited

`jamf-cli pro classic-policies create --scaffold` fills every optional section with one specimen entry so the shape is visible. Those specimens reference objects that do not exist on your instance:

- `general.category.id` renders the spec's example `0`, which answers `409 No match found for category 0`.
- `scope` and `account_maintenance` answer **500**, because their specimen references point at nothing.

Delete the sections you do not need before sending.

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

### Deploying from a .mobileconfig file

Use `--mobileconfig-file` to inject a `.mobileconfig` file into the profile payload on `create`, `update`, or `apply`:

```bash
# Apply (upsert) a macOS config profile — create or replace by name
cat > profile-meta.xml <<EOF
<os_x_configuration_profile>
  <general>
    <name>Wi-Fi Settings</name>
    <category><name>Network</name></category>
  </general>
</os_x_configuration_profile>
EOF
jamf-cli pro classic-macos-config-profiles apply \
  --from-file profile-meta.xml \
  --mobileconfig-file /path/to/wifi.mobileconfig \
  --yes
```

> **Note:** On `update` and `apply` (replace), the CLI injects `<redeploy_on_update>All</redeploy_on_update>` so devices receive the updated profile without a re-enrol. It also preserves the existing `PayloadUUID` and `PayloadIdentifier` so the profile renews cleanly on device.

### Deploying from a preference plist (custom payload)

`--custom-payload-file` wraps a preference plist (XML or binary) into a `com.apple.ManagedClient.preferences` payload and injects it as the profile's mobileconfig payload. The preference domain is inferred from the filename by default.

This flag is available on `create`, `update`, and `apply`. It is mutually exclusive with `--mobileconfig-file`.

```bash
# Create a profile from a plist — name defaults to the plist filename (without extension)
jamf-cli pro classic-macos-config-profiles create \
  --custom-payload-file /path/to/com.example.app.plist

# Override the profile name
jamf-cli pro classic-macos-config-profiles apply \
  --custom-payload-file /path/to/com.example.app.plist \
  --name "Example App Settings" \
  --yes

# Override the preference domain (useful when the filename doesn't match the bundle ID)
jamf-cli pro classic-macos-config-profiles apply \
  --custom-payload-file /path/to/settings.plist \
  --custom-payload-domain com.example.app \
  --name "Example App Settings" \
  --yes

# Bundle multiple plists into a single profile (domain inferred per file)
jamf-cli pro classic-macos-config-profiles apply \
  --custom-payload-file /path/to/com.example.app.plist \
  --custom-payload-file /path/to/com.example.other.plist \
  --name "Multi-domain Settings" \
  --yes
```

| Flag | Description |
|------|-------------|
| `--custom-payload-file` | Path to a preference plist (XML or binary). Repeatable. Mutually exclusive with `--mobileconfig-file`. |
| `--custom-payload-domain` | Preference domain override. Only valid with exactly one `--custom-payload-file`; inferred from filename when omitted. |
| `--name` | Profile name override. Useful when the plist filename is not a meaningful profile name. |

### Payload wire handling (v1.26.0+)

The Classic API's `<payloads>` field does not behave the way its own XML says it does: the server entity-decodes the submitted payload one extra time and **rejects the write with HTTP 409 "Unable to update the database"** if the result contains a bare `&` or `<`. Because a plist must encode those characters, that meant any profile containing something as ordinary as `<string>R&amp;D</string>` could not be uploaded at all, and a backup round-trip (`get` XML piped back into `apply`) failed the same way. This is Jamf PI-827.

Since v1.26.0 the CLI handles the whole wire dance for you on `create`, `update`, and `apply` for both `classic-macos-config-profiles` and `classic-mobile-config-profiles`. No new flags, and profiles that used to 409 now upload:

```bash
# A profile with & or < in a value now uploads instead of returning 409
jamf-cli pro classic-macos-config-profiles apply \
  --from-file profile-meta.xml \
  --mobileconfig-file /path/to/rnd-settings.mobileconfig \
  --yes

# get → apply round-trips (backup restore) work too
jamf-cli pro classic-macos-config-profiles get 22 -o xml > profile.xml
jamf-cli -p target pro classic-macos-config-profiles apply --from-file profile.xml --yes
```

What the CLI does for you:

| Input | Handling |
|---|---|
| Any `&` or `<` in a payload value | Escaped to the one form the server accepts, then wrapped in CDATA |
| A GET/backup XML body piped back in | Entity-decoded first, so the true plist is recovered before re-escaping |
| A **CMS-signed** `.mobileconfig` | The inner profile is extracted and uploaded, with a note on stderr, because the Classic API cannot preserve a signature |
| A **binary** plist (`bplist00` header) | Converted to XML |
| An embedded `]]>` or CDATA section inside the plist | Rewritten as escaped character data so it cannot terminate the wrapper early |

**Post-write verification.** After every successful write, the CLI re-fetches the stored payload and compares it against what you submitted. Where the server stored something different, it names the exact dotted paths on stderr:

```
warning: the server stored 2 payload value(s) differently than submitted (Jamf PI-827 — no wire format stores this mix of payload types faithfully): PayloadContent[3].LoginwindowText, PayloadContent[3].AdminHostInfo
```

That warning is not a CLI bug and there is no flag that fixes it. The server's storage behaviour is **per payload type**: the types it re-renders (`com.apple.ManagedClient.preferences`, covering Custom Settings values *and* dict keys, and `com.apple.notificationsettings`) store byte-exact, while every other macOS payload type and **all** mobile device payloads keep one extra entity layer, so a value containing a literal `&` or `<` arrives on device as `&amp;` / `&lt;`. No client can store those faithfully through this API; Jamf Pro's own UI-created exports cannot be re-uploaded intact either. The warning exists so you find out at upload time rather than from a user. Where the value matters, deliver it as a Custom Settings (MCX) payload, or manage the profile through the Platform blueprints API instead.

> **Since v1.27.0:** the comparison normalises CR and CRLF line endings before diffing. The server rewrites `\r` to `\n` on ingest, which made every multi-line value (a login window banner, a script body, anything authored in Jamf Pro's own UI) report as stored unfaithfully. U+2028/U+2029/U+0085 are still compared strictly, because those do round-trip byte-exact and a difference there is real corruption.

> **Note:** The escaping and verification deliberately apply to configuration profiles only. `classic-mobile-apps --appconfig-file` was wire-probed on the same tenants and is spec-compliant; escaping *there* would corrupt values (`A & B` stored as `A &amp; B`), so AppConfig is left alone. The signed/binary/`]]>` handling in the table above still applies to it. Separately, `classic-mac-apps --appconfig-file` is accepted by the server and then silently discarded (a subsequent `get` returns no `app_configuration`): Mac App Store AppConfig is deprecated server-side, so the flag exists but is inert on current Jamf Pro.

## Packages (Classic API)

```bash
jamf-cli pro classic-packages list -o table           # List all packages
jamf-cli pro classic-packages get 50                  # Get package by ID
jamf-cli pro classic-packages get --name "Firefox"     # Get by name
```

## Accounts (Classic API)

List and manage Jamf Pro local accounts and groups via the Classic API. Both subcommands support full CRUD.

```bash
# User accounts
jamf-cli pro classic-account-users list
jamf-cli pro classic-account-users get 10
cat user.xml | jamf-cli pro classic-account-users create
cat user.xml | jamf-cli pro classic-account-users update 10
jamf-cli pro classic-account-users delete 10 --yes

# Local groups
jamf-cli pro classic-account-groups list
jamf-cli pro classic-account-groups get 5
cat group.xml | jamf-cli pro classic-account-groups create
cat group.xml | jamf-cli pro classic-account-groups update 5
jamf-cli pro classic-account-groups delete 5 --yes
```

> **Note:** Dedicated `classic-account-users` and `classic-account-groups` subcommands were added in v1.11.0. The combined `classic-accounts list` (which returns both users and groups in one payload) still works for the overview case.

## Groups (Classic API, v1.18.0+)

`classic-computer-groups` and `classic-mobile-device-groups` manage both smart and static groups through the Classic API. Each supports the full CRUD set (`list`, `get`, `create`, `update`, `delete`) plus name-based `apply` (upsert). `get`, `update`, and `delete` accept `--name` in place of a numeric ID.

```bash
# Computer groups (smart + static)
jamf-cli pro classic-computer-groups list
jamf-cli pro classic-computer-groups get --name "All Managed Clients"
cat group.xml | jamf-cli pro classic-computer-groups apply --yes   # create or replace by name
jamf-cli pro classic-computer-groups delete --name "Old Group" --yes

# Mobile device groups (smart + static)
jamf-cli pro classic-mobile-device-groups list
jamf-cli pro classic-mobile-device-groups get --name "All iPads"
jamf-cli pro classic-mobile-device-groups apply --from-file ipads.xml --yes
```

> Four Modern API equivalents are also available and return JSON: `computer-groups-smart-groups` (alias `smart-computer-groups`), `computer-groups-static-groups`, `mobile-device-groups-smart-groups`, and `mobile-device-groups-static-groups`. Use the Classic commands when you need the XML group payload (e.g. smart-group criteria) or are managing groups alongside other Classic resources.
>
> `pro static-computer-groups` was a separate command built from the withdrawn v2 endpoint and was refused on a gateway profile. Since v1.29.0 every version of an endpoint lands in one resource, so the name is a retiring alias of `pro computer-groups-static-groups` (the v3 endpoint the gateway publishes) rather than a command of its own, and it is **no longer refused**. Verified on a gateway profile: `pro static-computer-groups list` warns about the name and returns the groups.

## Advanced Searches (Classic API, v1.18.0+)

`classic-advanced-mobile-device-searches` manages saved advanced mobile device searches via the Classic API, joining the existing `classic-advanced-computer-searches`. Full CRUD plus name-based `apply`, with `--name` lookup on `get`/`update`/`delete`.

```bash
jamf-cli pro classic-advanced-mobile-device-searches list
jamf-cli pro classic-advanced-mobile-device-searches get --name "Out of Compliance"
jamf-cli pro classic-advanced-mobile-device-searches apply --from-file search.xml --yes
```

## Patch Reports (Classic API)

> **Served again on a gateway profile.** The gateway's Classic API withdrew the `/patchreports`, `/patchsoftwaretitles` and `/patchpolicies` collection endpoints at spec build v1993, which refused `pro classic-patch-reports get`, five `pro classic-patch-titles` subcommands and `pro classic-patch-policies list` for one spec build. Build v2082 restored the whole family. Verified on a gateway profile: `pro classic-patch-titles list` and `pro classic-patch-policies list` both return XML at exit 0, and `pro classic-patch-reports get <id>` reaches Jamf Pro (a missing title answers its own `404`, exit 4, not the policy refusal's exit 8).

```bash
# Get a specific patch report by software title ID
# (Classic API exposes no list endpoint — reports are fetched by ID)
jamf-cli pro classic-patch-reports get 3
```

## Device History (Classic API, v1.24.0+)

`classic-computer-history` and `classic-mobile-history` fetch a device's Classic API history record: management commands, policy logs, audits and user/location history among them. Both are `get`-only (no `list`); `get` looks up a device by `id`, `--name`, `--serialnumber` (or its new `--serial` alias), `--macaddress`, or `--udid`.

```bash
# Get a computer's full history by ID
jamf-cli pro classic-computer-history get 42

# Look up by serial number (--serial is an alias for --serialnumber)
jamf-cli pro classic-computer-history get --serial C02X1234

# Return only one section of the record, server-side, with --subset (tab-completable)
jamf-cli pro classic-computer-history get --serial C02X1234 --subset Commands
jamf-cli pro classic-mobile-history get --name "Lab iPad 12" --subset ManagementCommands
```

`--subset` narrows the response to a single section server-side (one value; the API's `&`-combined multi-subset syntax isn't supported here yet). Tab-complete to see the valid sections:

- **Computer history:** `General`, `ComputerUsageLogs`, `Audits`, `PolicyLogs`, `CasperRemoteLogs`, `ScreenSharingLogs`, `CasperImagingLogs`, `Commands`, `UserLocation`, `MacAppStoreApplications`
- **Mobile device history:** `General`, `ManagementCommands`, `UserLocation`, `Audits`, `Applications`, `Ebooks`

> **Note:** When `--subset` is combined with a non-ID lookup (e.g. `--serial`), the CLI first resolves the record's ID, then requests the subset by ID, the only form the Platform Gateway's Classic proxy allows. The `--serial` alias for `--serialnumber` is also available on `classic-mobile-devices get`.

## Application Usage (Classic API, v1.25.0+)

`classic-computer-app-usage` fetches per-day application usage for one computer over a date range. There is no Modern API equivalent, and the Classic endpoint carries its date range in the URL path (`/JSSResource/computerapplicationusage/id/{id}/{start}_{end}`), so this is a single hand-written command rather than the usual `list`/`get` pair.

Identify the computer with **exactly one** of `--id`, `--serial`, `--udid`, or `--name`. Non-ID identifiers are resolved to a computer ID via inventory search first. Supply the range with either `--start` **and** `--end` (`yyyy-mm-dd`), or `--last` for a rolling window ending today.

```bash
# Fixed range, by ID
jamf-cli pro classic-computer-app-usage --id 42 --start 2026-06-01 --end 2026-06-30

# Rolling window, by serial number
jamf-cli pro classic-computer-app-usage --serial C02XL0ABCDEF --last 30d

# Two weeks, by computer name, as CSV
jamf-cli pro classic-computer-app-usage --name "Neil's MacBook" --last 2w -o csv
```

| Flag | Description |
|------|-------------|
| `--id` | Computer ID (used directly, no lookup) |
| `--serial` | Computer serial number (resolved via inventory search) |
| `--udid` | Computer UDID |
| `--name` | Computer name (resolved via inventory search) |
| `--start` | Range start date, `yyyy-mm-dd` (use with `--end`) |
| `--end` | Range end date, `yyyy-mm-dd` (use with `--start`) |
| `--last` | Rolling window ending today, e.g. `30d` or `2w` (instead of `--start`/`--end`) |

The response is flattened to one row per (date, application) in every output format: `date`, `name`, `version`, `foreground`, `open`. **foreground** is minutes in the foreground and **open** is the launch count, so `-o json` pipes into `jq` without walking the API's per-day nesting.

> **Note:** Unlike most `classic-*` commands, this one negotiates JSON with the server (that is the only way the endpoint returns its array-shaped body), so its output is JSON-shaped rather than XML.

## App Installers

`app-installers` (with its nested `global-settings` group), `app-installers-deployments` and `app-installers-titles` cover every App Installer endpoint: per-deployment computers, installation summaries, history, version updates and retry operations.

The App Installer endpoints are published in the gateway's Jamf Pro API, so **every one of these commands works on a platform gateway profile as well as on an instance profile**. Start with the feature probe: it reports whether App Installers is available, the Cloud Services Connection state, and which App Installer capabilities the environment has.

```bash
jamf-cli pro app-installers get
```

```json
{
  "cloudServicesEnabled": true,
  "features": [
    "CONTROL_DEPLOYMENT_PROCESS",
    "M2M_INTEGRATION"
  ]
}
```

```bash
# List all App Installer deployments
jamf-cli pro app-installers-deployments list

# Get a deployment by name
jamf-cli pro app-installers-deployments get --name "Slack"

# Create or replace a deployment
jamf-cli pro app-installers-deployments apply --from-file slack-deployment.json --yes

# Update a deployment's fields in place (fetch-merge-put with --set)
jamf-cli pro app-installers-deployments update --name "Slack" --set <key>=<value>

# Delete a deployment
jamf-cli pro app-installers-deployments delete --name "Slack" --yes

# Export all deployment configurations as CSV
jamf-cli pro app-installers-deployments export --out-file deployments.csv

# List computers in a deployment (by name or ID)
jamf-cli pro app-installers-deployments computers --name "Slack"

# Get installation summary for a deployment
jamf-cli pro app-installers-deployments installation-summary --name "Slack"
```

### Object history

```bash
# Get a deployment's object history (notes + change details, paginated)
jamf-cli pro app-installers-deployments history --name "Slack"

# Filter history with RSQL over username, date, note, details
jamf-cli pro app-installers-deployments history --name "Slack" --filter 'username=="admin"'

# Add a note to a deployment's object history (body piped via stdin)
jamf-cli pro app-installers-deployments add-history-note --name "Slack" --scaffold   # show the body template: {"note":""}
echo '{"note":"Approved for production"}' | jamf-cli pro app-installers-deployments add-history-note --name "Slack"
```

### Version updates and retries (v1.23.0)

```bash
# Trigger a version update for a deployment's app title
jamf-cli pro app-installers-deployments version-update --name "Slack"

# Retry all failed installations for one deployment
jamf-cli pro app-installers-deployments installation-retry --name "Slack"

# Retry failed installations across EVERY deployment in a single server-side call
jamf-cli pro app-installers-deployments installation-retry --all --yes

# Retry a failed installation on a single computer within a deployment
#   args: <deployment-id> <computerId>
jamf-cli pro app-installers-deployments installation-retry-by-computer-id 12 345
```

> **Note:** `installation-retry --all` hits the collection-level retry endpoint, retrying failures across all deployments in one request instead of iterating per deployment. `--yes` skips its confirmation prompt.

### Titles

```bash
# List available App Installer titles
jamf-cli pro app-installers-titles list

# Get a title by ID, or by name (matched against the catalogue's titleName)
jamf-cli pro app-installers-titles get 001
jamf-cli pro app-installers-titles get --name "Adobe Creative Cloud"

# Get a specific version of a title (default: the newest)
jamf-cli pro app-installers-titles get 001 --version 6.5.0

# List the versions available for a title (server-ordered)
jamf-cli pro app-installers-titles versions 001
jamf-cli pro app-installers-titles versions --name "Adobe Creative Cloud"

# Only versions above a floor
jamf-cli pro app-installers-titles versions 001 --start-version 6.0.0
```

> **`--name` matches the catalogue's `titleName`.** The titles collection declares no server-side `filter`, so a name lookup re-fetches and matches client-side, and the field it matches is `titleName` rather than `name`. Wire-checked against a 363-title catalogue: `get --name "Adobe Creative Cloud"` returns title `001` with `titleName`, `bundleId`, `publisher`, `iconUrl`, `version` and `installationPathShared`.

### Global settings

`app-installers global-settings` is a nested command group on the `app-installers` singleton, so it takes no IDs. `/v1/app-installers/global-settings` carries a `PUT` on itself, which is what makes it a sub-resource with its own plain verbs rather than a flattened `update` on the parent — see [Sub-Resource Command Groups](#sub-resource-command-groups).

The former name `pro app-installer-global-settings` still resolves two tokens deep and warns:

```
$ jamf-cli pro app-installer-global-settings get
warning: `app-installer-global-settings` is a deprecated name for `app-installers global-settings` and
stops working after 2027-03-09. Use `pro app-installers global-settings`.
```

```bash
# Get the settings object
jamf-cli pro app-installers global-settings get

# Update it (run with --scaffold to see the field paths)
jamf-cli pro app-installers global-settings update --set <key>=<value>

# Read the default Global Deployment Process Controls
# -> {"commandsBatchSize": 10000, "batchFrequencyInMinutes": 15,
#     "daysOfWeek": ["MONDAY", "TUESDAY", ...], ...}
jamf-cli pro app-installers global-settings deployment-controls

# Object history for the settings (paginated; RSQL over username, date, note, details)
jamf-cli pro app-installers global-settings history
jamf-cli pro app-installers global-settings history --filter 'username!=admin'

# Add a note to that history
jamf-cli pro app-installers global-settings add-history-note --scaffold   # {"note":""}
echo '{"note":"Enabled cloud services"}' | jamf-cli pro app-installers global-settings add-history-note
```

### App Installer API behaviour worth knowing

None of these are stated in the spec:

- **An identifier must be a positive numeric string, or `-1`, and the shape is checked before the lookup.** `app-installers-deployments get 0` answers `400 INVALID_ID` (`id field must be string of positive numeric value or -1`), not a `404`, so a deliberately-doomed ID probe fails for the wrong reason.
- **`-1` is the no-assignment sentinel.** An omitted `smartGroupId` reads back as `"-1"`, never `""`. The same holds for `categoryId` and `siteId`, which document it for themselves.
- **A create's `href` is not callable through the gateway.** It is built from the Jamf Pro *instance* hostname with an `/api` prefix, neither of which exists on the gateway base URL. Take the `id` from the response and build your own path; never dereference the `href`.
- **Both retries answer `404` with an empty `errors` array when there is nothing to retry**, on a deployment that `get` answers `200` for in the same run. That is Jamf Pro's own response, not a routing gap.

## Scope Management

Classic API resources that support scope have a `scope` subcommand with `get`, `add`, and `remove` operations. You read and change scope without writing XML.

Scope is available on: `classic-policies`, `classic-macos-config-profiles`, `classic-mobile-config-profiles`, `classic-restricted-software`, `classic-mac-apps`, `classic-mobile-apps`, `classic-ebooks`, `classic-vpp-assignments`, `classic-vpp-invitations`, `classic-user-groups`.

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

| Flag | Target | Limitation | Exclusion | Notes |
|------|--------|------------|-----------|-------|
| `--computer` | Yes | No | Yes | Individual computer (id, name, or UDID) |
| `--computer-group` | Yes | No | Yes | |
| `--mobile-device` | Yes | No | Yes | Individual mobile device (id, name, or UDID) |
| `--mobile-device-group` | Yes | No | Yes | |
| `--building` | Yes | No | Yes | |
| `--department` | Yes | No | Yes | |
| `--jss-user` | Yes | No | Yes | Individual JSS user (name) |
| `--jss-user-group` | Yes | No | Yes | JSS user group |
| `--network-segment` | No | Yes | Yes | |
| `--user` | No | Yes | Yes | LDAP/directory user (free-text username) |
| `--user-group` | No | Yes | Yes | LDAP/directory user group |

> **Note:** `--user-group` targets LDAP/directory groups and is only valid for limitations and exclusions. Use `--jss-user-group` to target a JSS user group in the `target` section.

> **Note:** Restricted software accepts no limitations and only `--computer`, `--computer-group`, `--building`, and `--department` for targets and exclusions.

> **v1.18.0:** Individual `--computer` and `--mobile-device` values are resolved by format: a 40-character hex string is treated as a UDID, a plain integer as a numeric Jamf Pro ID, and anything else as a device name. (Serial numbers are not resolved by the scope subcommand; use the name, UDID, or numeric ID.)

After every `scope add` or `scope remove`, the CLI re-fetches the resource and verifies the change took effect, so a server silent-drop surfaces as an error instead of a false success.

Operations are idempotent: adding an item that already exists is a no-op, and removing an item that isn't present is a no-op. Both print a message to stderr and return success.

## Sub-Resource Command Groups

A single OpenAPI tag can cover several path roots. Flattening them into one resource gave the parent a plain CRUD verb that belonged to a sub-path: `pro sso-settings delete` sent `DELETE /v2/sso/cert` and deleted the SSO **certificate**, and `pro managed-software-updates-plans update` sent `PUT /v1/managed-software-updates/plans/feature-toggle` on a resource whose `list`, `get` and `create` are real plan CRUD.

Since v1.29.0 a sub-path that carries `PUT`, `PATCH` or `DELETE` **on itself** is a separately-writable object and gets a command group of its own, with its own plain verbs. Nine qualify:

| Command group | Endpoint |
|---|---|
| `pro activation-code organization-name` | `/v1/activation-code/organization-name` |
| `pro app-installers global-settings` | `/v1/app-installers/global-settings` |
| `pro csa token` | `/v1/csa/token` |
| `pro enrollment adue-session-token-settings` | `/v1/adue-session-token-settings` |
| `pro local-admin-password settings` | `/v2/local-admin-password/settings` |
| `pro managed-software-updates-plans feature-toggle` | `/v1/managed-software-updates/plans/feature-toggle` |
| `pro self-service settings` | `/v1/self-service/settings` |
| `pro self-service-plus settings` | `/v1/self-service-plus/settings` |
| `pro sso-settings cert` | `/v2/sso/cert` |

```bash
jamf-cli pro csa token get
jamf-cli pro local-admin-password settings get
jamf-cli pro self-service settings get
jamf-cli pro managed-software-updates-plans feature-toggle get
jamf-cli pro enrollment adue-session-token-settings get
```

### SSO settings and the SSO certificate

`pro sso-settings` is the SSO configuration (`/v3/sso`). The certificate is a group beneath it, and both halves have a `download`, which is the pair most easily confused:

| Command | Sends | Returns |
|---|---|---|
| `pro sso-settings get` / `update` | `GET`/`PUT /v3/sso` | the SSO configuration |
| `pro sso-settings download` | `GET /v3/sso/metadata/download` | the Jamf Pro **SAML metadata** file |
| `pro sso-settings cert get` / `create` / `update` / `delete` | `/v2/sso/cert` | the SSO **certificate** |
| `pro sso-settings cert download` | `GET /v2/sso/cert/download` | the certificate keystore |
| `pro sso-settings cert parse` | `POST /v2/sso/cert/parse` | a parsed keystore, without storing it |
| `pro sso-settings failover` | `GET /v1/sso/failover` | the failover URL |

`pro sso-settings delete` no longer exists. It used to delete the certificate; use `pro sso-settings cert delete`.

### Three former leaves are now group parents

`pro csa token`, `pro local-admin-password settings` and `pro managed-software-updates-plans feature-toggle` returned data before the split. A bare invocation now prints help and exits 0, which is this CLI's convention for every command group — so an invocation that asked for **data** is refused instead of feeding a usage message to `jq`:

```
$ jamf-cli pro csa token -o json
message: `pro csa token` is a command group and returns no data; it returned data before the sub-resource split
hint:    run `jamf-cli pro csa token get`
```

Exit 2. The refusal fires on `-o`/`--output`, `--field`, `--select` and `--out-file`. A bare invocation, and a typo beneath it, are unchanged.

## Restored Write Operations

Two operations deriving the same command name used to be resolved by keeping one and **discarding the other**, with a warning on stderr and exit 0. On a merged resource the loser was repeatedly the resource's own root, so 19 write operations were being deleted at generate time. They all ship now.

The resource's own root keeps `create`, `update` and `delete`; a sub-path's write is qualified by the segment that owns it.

```bash
# The customization's own CRUD — POST /v2/enrollment-customizations
cat customization.json | jamf-cli pro enrollment-customization create

# The panel writes, which used to hold the plain verbs
jamf-cli pro enrollment-customization ldap-create <id>        # POST /v1/enrollment-customization/{id}/ldap
jamf-cli pro enrollment-customization ldap-update <id> <panel-id>
jamf-cli pro enrollment-customization ldap-delete <id> <panel-id>
jamf-cli pro enrollment-customization sso-create  <id>        # sso-update / sso-delete likewise
jamf-cli pro enrollment-customization text-create <id>        # text-update / text-delete likewise
jamf-cli pro enrollment-customization all-delete  <id> <panel-id>
```

| Command | Endpoint |
|---|---|
| `pro computer-inventory attachments-delete <id> <attachmentId>` | `DELETE /v4/computers-inventory/{id}/attachments/{attachmentId}` |
| `pro packages manifest-delete [<id>]` | `DELETE /v1/packages/{id}/manifest` |
| `pro venafi proxy-trust-store-create` / `proxy-trust-store-delete <id>` | `POST`/`DELETE /v1/pki/venafi/{id}/proxy-trust-store` |
| `pro patch-software-title-configurations dashboard-delete [<id>]` | `DELETE /v3/patch-software-title-configurations/{id}/dashboard` |
| `pro computer-prestages create-scope` / `update-scope` | `POST`/`PUT /v2/computer-prestages/{id}/scope` |
| `pro mobile-device-prestages create-scope` / `update-scope` | `POST`/`PUT /v2/mobile-device-prestages/{id}/scope` |

Every path above is wire-confirmed with `-v`. One of them cannot succeed yet: **`pro venafi proxy-trust-store-create` sends `application/json`** and the endpoint declares `application/pem-certificate-chain`, so it answers `415 Content-Type 'application/json' is not supported` before it looks at the ID. The read (`proxy-trust-store`) and the delete work. Upload the chain through Jamf Pro's own UI until the content type is fixed.

> **`pro enrollment-customization-panels create`/`update`/`delete` are refused rather than left to run.** Both `enrollment-customizations` and `enrollment-customization-panels` resolve onto the one `enrollment-customization` resource, and only one spelling can keep the plain verb — it is the resource's own root. So those three under the *panels* spelling name the panel command instead:
>
> ```
> $ jamf-cli pro enrollment-customization-panels update 1 2
> message: `pro enrollment-customization-panels update` no longer names this operation:
>          `enrollment-customization-panels` and `enrollment-customization` are one resource
>          now, and its plain verbs are the resource's own
> hint:    run `jamf-cli pro enrollment-customization ldap-update`
> ```
>
> Exit 2. The panel **reads** under that spelling (`all`, `ldap`, `sso`, `text`, `markdown`, `parse-markdown`) are unchanged.

### `--scaffold` on commands that take positionals

`--scaffold` prints the request-body template and exits without sending anything, so it does not need the positionals the command declares. Cobra validates `Args` before `RunE`, which used to make it unreachable on 26 modern Pro `patch` and action leaves: the command declared an exact positional count, so `--scaffold` with no positionals failed cobra's arity check and never reached the template. The positional **floor** is relaxed under `--scaffold` now; the declared **ceiling** still applies, so a scaffold with too many positionals is still refused (`accepts at most 2 arg(s), received 3`) rather than printing the template and silently discarding them.

```bash
jamf-cli pro enrollment-customization ldap-update --scaffold
jamf-cli pro venafi patch --scaffold
```

## Device Deep-Dive

`pro device` aggregates one device's record into a single view: identity, hardware, OS, security posture, user info, MDM command history and policy execution logs.

The device can be identified by Jamf Pro ID, serial number, or name. Resolution cascades: ID → serial → name.

```bash
jamf-cli pro device C02X1234                          # By serial number
jamf-cli pro device 42                                # By Jamf ID
jamf-cli pro device "Neil's MacBook"                  # By name
jamf-cli pro device C02X1234 -o json                    # JSON output (alias: dev)
```

MDM and policy history are fetched in parallel. When platform gateway auth is active, the report adds blueprint assignments, compliance benchmark status and DDM declaration state for the device. On a partial failure (missing Classic API privileges, say) the CLI warns on stderr and finishes the rest of the report.

> **Since v1.23.0:** MDM command history and policy execution rows show a completion timestamp (`dateCompleted`) alongside status, so you can see when each command or policy finished.

## Reports

`pro report` has subcommands that aggregate Jamf Pro data into operational summaries. All report commands default to table output.

| Subcommand | Description |
|------------|-------------|
| `security` | Fleet security posture: FileVault, Gatekeeper, SIP, firewall, OS distribution |
| `patch-status` | Patch compliance percentages per title; `--scan-failures` for per-policy failure detail |
| `device-compliance` | Devices with stale check-ins or outdated OS versions |
| `inventory-summary` | Hardware model and OS version breakdown |
| `software-installs` | Installed software version distribution; `--title` filters, `--bundle-id` and `--path` add a column and group by it |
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

- **Security Summary**: encryption rate, Gatekeeper/SIP/firewall compliance percentages
- **Flagged Devices**: devices with security gaps (missing FileVault, firewall off, etc.)
- **OS Version Distribution**: count and percentage per OS version

### `software-installs` flags

| Flag | Description |
|------|-------------|
| `--title` | Filter to application names containing this substring (case-insensitive) |
| `--include-system` | Include system apps from `/System/` and `/Library/` (excluded by default) |
| `--bundle-id` | Add a `bundle_id` column and group by bundle ID |
| `--path` | Add a `path` column and group by install path |

Default columns are `title`, `version`, `device_count`. Each of `--bundle-id` and `--path` adds its column **and** becomes part of the grouping, so one title and version spanning several bundle IDs or install paths reports a row for each instead of a single merged row. Neither is on by default, so the default output is unchanged.

```bash
jamf-cli pro report software-installs --title Safari -o csv
# device_count,title,version
# 1,Safari.app,26.0.1
# 2,Safari.app,17.5

jamf-cli pro report software-installs --title Safari --bundle-id --path -o csv
# bundle_id,device_count,path,title,version
# com.apple.Safari,1,/Applications/Safari.app,Safari.app,26.0.1
# com.apple.Safari,2,/Applications/Safari.app,Safari.app,17.5
```

Two apps sharing a display name — a relocated copy, or a repackaged vendor app under a different bundle ID — merge into one row without these flags. That is what they exist to separate.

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

Run report commands through `multi` and it **aggregates output from all instances**: summaries are combined, and detail rows from each instance merge into a single table with a profile column added. Use `--sequential` to see per-instance output instead.

```bash
# Aggregate patch compliance across all MSP instances
jamf-cli multi --filter 'pro-*' -- pro report patch-status

# See each instance's output separately
jamf-cli multi --filter 'pro-*' --sequential -- pro report security
```

## Group Tools

`group-tools` inspects computer groups: filtering, membership listing, unused-group detection and export.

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

Device action commands live under `pro computers` (the `computer-inventory` resource) and `pro mobile-devices`. They target devices by serial number, name, ID, group, or file. Destructive operations sit behind extra confirmation flags.

> **A destructive generated action now sends its own HTTP method and names its own action.** The bulk block was shared between a plain `delete` and an `x-action` that happens to be destructive, and it hardcoded `DELETE`: `pro mobile-device-groups erase --from-file ids.txt` sent `DELETE /v2/mobile-device-groups/{id}/erase` to a `POST`-only endpoint and reported `Deleted` for each entry. Present in v1.28.0 and earlier. Verified on the wire: the bulk request is now `POST /api/v2/mobile-device-groups/{id}/erase`.
>
> The confirmation follows the same rule. A `DELETE` still reads `This will delete …`; anything else quotes its own action name, because there is no English verb for `remove-mdm-profile` and inventing one is how a prompt comes to describe a different action from the one it performs:
>
> ```
> $ jamf-cli pro mobile-device-groups erase 67
> ⚠️  This will run "erase" on mobile-device-group 67. Type 'yes' to confirm:
>
> $ jamf-cli pro mobile-device-groups erase --from-file ids.txt
> ⚠️  This will run "erase" on 2 mobile-device-groups. Type 'yes' to confirm:
>
> $ jamf-cli pro mobile-device-groups erase --from-file ids.txt --dry-run
> [dry-run] Would run "erase" on mobile-device-group "67" (id: 67)
> [dry-run] Would run "erase" on mobile-device-group "66" (id: 66)
> ```
>
> The `--from-file` and `--group` help text follows it too. This affects the **generated** group and resource actions. The hand-written `pro computers`/`pro mobile-devices` actions below name their own operation as well — `⚠️  This will remove-mdm computer "FVFC41HCLYWP" (serial: FVFC41HCLYWP, id: 5)` — and always did.

> **Most MDM device actions are refused on a platform gateway profile**, with exit code **8**. They are issued through `POST /v2/mdm/commands`, which is not in the gateway's published Jamf Pro API: the gateway declares `GET` on that path but not `POST`. An admin who moves to a gateway profile loses the ability to lock, restart or shut down a device from the CLI until they add a second `oauth2` profile pointed at the Jamf Pro instance.
>
> | | Refused on a gateway profile | Still served |
> |---|---|---|
> | `pro computers` | `lock`, `restart`, `shutdown`, `enable-remote-desktop`, `disable-remote-desktop`, `set-recovery-lock`, `set-auto-admin-password`, `settings` | `blank-push`, `redeploy-framework`, `ddm-sync`, `renew-mdm`, `remove-mdm`, `erase`, `flush-commands` |
> | `pro mobile-devices` | `lock`, `restart`, `shutdown`, `enable-lost-mode`, `disable-lost-mode`, `play-lost-mode-sound`, `clear-passcode`, `clear-restrictions-password`, `delete-user`, `log-out-user`, `unlock-user-account`, `apply-redemption-code`, `refresh-cellular-plans`, `request-mirroring`, `stop-mirroring`, `settings` | `erase`, `unmanage`, `update-inventory`, `flush-commands` |
>
> `erase` and `remove-mdm` on computers are hand-written commands on a published path, which is why they survive; don't generalise the refusal to "all device actions". `pro mdm commands`, the generic command-issuing endpoint, is refused too.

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

`--group` and `--from-file` enable bulk mode. The CLI lists every resolved device before executing.

```bash
# Blank push to all members of a group
jamf-cli pro computers blank-push --group "All Macs" --yes

# Redeploy framework from a file of serials
jamf-cli pro computers redeploy-framework --from-file devices.txt --yes
```

> **Since v1.27.0:** a `--from-file` line that resolves to no device is named on stderr, skipped, and counted as a failure in the summary and exit code (`--allow-partial-failure` downgrades that to a warning). A file where *nothing* resolves now fails instead of reporting a clean run over zero devices. Lookups are batched, so a large file costs roughly one request per 100 entries.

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

Targeting accepts `--serial`, `--name`, `--id`, or `--group`. `--from-file` is not supported: flush targets one device or one group per call.

`--status failed` (the default) is the safe option: it removes stuck commands without discarding commands that have not yet been attempted. Only use `pending` or `both` when you intend to clear the entire queue.

Group flush requires `--yes` and offers no interactive prompt, because the blast radius is too high.

In CI/CD (`--no-input`), `--yes` is always required:

```bash
jamf-cli pro computers flush-commands --serial C02X1234 --no-input --yes
```

## Jamf Protect Deployment Tasks

Jamf Protect deployment tasks are the per-computer install/verification records Jamf Pro creates when a Jamf Protect plan (configuration profile) is deployed to devices via the tenant's Cloud Services Connection to Jamf Protect.

> **Since v1.29.0 the plans and the deployment tasks are one resource, `pro jamf-protect` (alias `jp`).** `pro jamf-protect-plans` and `pro jamf-protect-deployment-tasks` are retiring aliases of it and every verb from both survives unchanged: `list` (plans), `get`, `create`, `update`, `delete`, `sync`, `tasks`, `retry`, `retry-failed`, `history`, `add-history-note`.

```bash
# Find the deployment UUID for a Protect plan (the "uuid" field)
jamf-cli pro jamf-protect list

# List raw deployment tasks for that deployment, all statuses
jamf-cli pro jamf-protect tasks <deployment-uuid>
```

### retry-failed (v1.22.0+)

`retry-failed` retries failed install tasks for a deployment, resolving a target device (or the whole deployment) to task IDs for you. The raw generated `pro jamf-protect retry <deployment-id>` command takes task IDs directly and has no lookup logic of its own.

```bash
# Retry the failed task for one computer, by serial number
jamf-cli pro jamf-protect retry-failed <deployment-uuid> --serial C02X1234ABCD

# Retry by management ID or UDID
jamf-cli pro jamf-protect retry-failed <deployment-uuid> --management-id 6f2c1e3a-...
jamf-cli pro jamf-protect retry-failed <deployment-uuid> --udid 00008030-001A2D...

# Retry every failed task in the deployment (requires --yes)
jamf-cli pro jamf-protect retry-failed <deployment-uuid> --all-failed --yes

# Retry specific deployment task IDs directly, skipping lookup
jamf-cli pro jamf-protect retry-failed <deployment-uuid> --task-ids 82,83

# Preview without executing
jamf-cli pro jamf-protect retry-failed <deployment-uuid> --all-failed --dry-run
```

| Flag | Description |
|------|-------------|
| `--serial` | Target one computer by serial number |
| `--management-id` | Target one computer by management ID (UUID) |
| `--udid` | Target one computer by UDID |
| `--all-failed` | Retry every failed task in the deployment (requires `--yes`) |
| `--task-ids` | Retry specific deployment task IDs directly (advanced; skips lookup) |
| `--include-succeeded` | With `--serial`/`--management-id`/`--udid`, match that computer's task regardless of status |

Exactly one of `--serial`, `--management-id`, `--udid`, `--all-failed`, or `--task-ids` is required. `<deployment-uuid>` is the Protect plan's deployment UUID (the `uuid` field from `pro jamf-protect list`), not the config profile's numeric ID. Only `--all-failed` requires `--yes`; single-device targeting and `--task-ids` run without confirmation.

> **Note:** the Jamf Pro API's `status` filter on this endpoint returns HTTP 500 regardless of value, so `retry-failed` fetches every task for the deployment unfiltered and matches failed tasks (`status == GAVE_UP`) client-side.

> **`retry-failed --help` still names the retired spellings** in its own description and examples (`jamf-cli pro jamf-protect-plans list`, `jamf-cli pro jamf-protect-deployment-tasks retry-failed …`). Those resolve and warn, so the examples run; the current names are the ones above.

## Multi-Instance Commands

```bash
jamf-cli multi pro overview                                  # Interactive profile selection
jamf-cli multi --filter 'pro-*' -- pro computers list -o table    # Glob filter
jamf-cli multi --profiles a,b,c -- pro overview              # Explicit list
jamf-cli multi --from-file instances.txt -- pro computers list    # From file (names or URLs)
jamf-cli multi --filter 'pro-*' -- pro report patch-status   # Aggregated report across instances
jamf-cli multi --filter 'pro-*' --sequential -- pro overview # Per-instance output (no aggregation)
```

`multi` aggregates report commands (`pro report *`): summaries are combined, and detail rows from all instances merge with a profile column. Use `--sequential` to disable aggregation and see each instance's output in sequence.

## Backup

`pro backup` exports all configuration objects from a Jamf Pro instance to a local directory. It writes each object as its own YAML or JSON file, and strips server-generated fields (IDs, timestamps) by default for clean version-control diffs. Partial failures are tolerated: the backup records failed objects in `_failures.yaml` and carries on.

```bash
# Export all resources to a directory
jamf-cli pro backup --output ./jamf-backup

# Export as JSON instead of YAML
jamf-cli pro backup --output ./jamf-backup --format json

# Export a subset of resources
jamf-cli pro backup --output ./jamf-backup --resources policies,scripts

# Retain server-generated IDs in output
jamf-cli pro backup --output ./jamf-backup --include-ids

# Control concurrency (default: 3, ceiling 10)
jamf-cli pro backup --output ./jamf-backup --concurrency 5

# Also download JCDS-hosted package binaries (not just metadata)
jamf-cli pro backup --output ./jamf-backup --download-packages

# What can --resources be set to?
jamf-cli pro backup list-resources
```

### Backup flags

| Flag | Default | Description |
|------|---------|-------------|
| `--output` | (required) | Destination directory |
| `--format` | `yaml` | Output format: `yaml` or `json` |
| `--resources` | (all) | Comma-separated resource filter (e.g., `policies,scripts`). Tokens: `pro backup list-resources`. Shell-completes. |
| `--include-ids` | false | Retain server-generated IDs in output |
| `--concurrency` | `3` | Max parallel API requests (ceiling 10) |
| `--download-packages` | false | Also download package binaries hosted on JCDS to `packages/files/` (v1.23.0+) |

### `list-resources` (v1.29.0+)

`pro backup list-resources` prints every token `--resources` accepts, on `pro backup` and on `pro diff` alike. **It is the authoritative list** — the rows and their order are derived from the same table the flag validates against, so a token the flag accepts cannot go unlisted. Before it, the only ways to learn the vocabulary were to read the source or to pass a wrong value and read the error.

It needs no credentials and writes nothing to disk.

```bash
jamf-cli pro backup list-resources            # table: resource, source
jamf-cli pro backup list-resources -o json    # adds an `objects` column: the backing commands
jamf-cli pro backup list-resources -o csv --out-file tokens.csv
```

25 tokens as of v1.29.0:

| Token | Source |
|---|---|
| `accounts` | classic api |
| `advanced-searches` | classic api, pro api |
| `blueprints` | platform sdk |
| `buildings` | pro api |
| `categories` | pro api |
| `compliance-benchmarks` | platform sdk |
| `departments` | pro api |
| `disk-encryption` | classic api |
| `dock-items` | classic api |
| `extension-attributes` | classic api, pro api |
| `inventory-preloads` | csv download |
| `mac-apps` | classic api |
| `mobile-apps` | classic api |
| `network-segments` | classic api |
| `packages` | classic api |
| `patch-titles` | pro api |
| `policies` | classic api |
| `prestages` | pro api |
| `printers` | classic api |
| `profiles` | classic api |
| `restricted-software` | classic api |
| `scripts` | pro api |
| `sites` | pro api |
| `smart-groups` | pro api |
| `static-groups` | pro api |

`--output` on `list-resources` is the **root format flag**, not the destination directory `pro backup --output` takes one level up: the parent's is local to it and is not inherited. An unrecognised value renders a table, so `list-resources --output ./tokens.txt` prints the listing and creates no file. Use `--out-file` to write one. `--wide` changes nothing — it selects every column of a table row, and `objects` is not part of the table shape.

> **`advanced-searches` is new in v1.29.0.** One token, two halves: advanced **computer** searches come from the Classic API and advanced **mobile device** searches from the Pro API, because no modern advanced-computer-searches spec exists. Smart *groups* are a different object and are captured under `smart-groups`.

### What a wrong `--resources` value does

A filter where **nothing** matches fails, rather than reporting a clean backup of zero objects:

```
$ jamf-cli pro backup --output ./out --resources advanced-search
message: no resources match filter "advanced-search"
exit 1
```

An unrecognised token **alongside a recognised one is still silently ignored** — `--resources policies,bogus` backs up policies and says nothing about `bogus`. Check spelling against `list-resources`, or let completion fill it in.

A stray positional is refused, which it was not before v1.29.0. `pro backup /tmp/out` used to start a full backup and discard the directory that `--output` takes; it now exits 2 and writes nothing. A subcommand typo is refused the same way, with a suggestion:

```
$ jamf-cli pro backup list-resourcez
message: unknown command "list-resourcez" for "jamf-cli pro backup"

Did you mean this?
	list-resources
hint:    run jamf-cli pro backup --help to list its subcommands
```

Run `jamf-cli pro backup --resources inventory-preloads` to export inventory preload data as `inventory-preloads/inventory-preload-all.csv`. Unlike JSON resources, inventory preloads are downloaded as a single CSV from `/v2/inventory-preload/csv`.

> **Since v1.21.0:** `prestages` backs up computer and mobile device prestage enrollments and, for each one, fetches its per-ID device scope endpoint and embeds the sorted assigned serial numbers under a `scope` key, so a prestage's config and its device assignments travel together in one diff-friendly file instead of two.

> **Since v1.23.0:** `--download-packages` additionally downloads the package binaries backing the `packages` resource, saved to `packages/files/`. Only packages hosted on the Jamf Cloud Distribution Service (JCDS) can be downloaded this way. Packages on other distribution points (on-prem file share, third-party cloud) have no reliable download path, and the backup skips them with a warning.

## Diff

`diff` compares configuration objects between two sources. Each source can be a config profile name (live instance) or a local backup directory.

```bash
# Compare two live instances
jamf-cli pro diff --source staging --target production

# Compare a backup to a live instance
jamf-cli pro diff --source ./backup-2026-01 --target production

# Compare two backup directories
jamf-cli pro diff --source ./old-backup --target ./new-backup

# Filter to specific resource types
jamf-cli pro diff --source staging --target production --resources policies,scripts
```

Output shows `added`, `removed`, and `modified` resources. Modified entries include the field name, old value, and new value.

> **Note:** `diff` does not require auth when both sources are local backup directories. When either source is a profile name, auth resolves normally.

### Diff flags

| Flag | Description |
|------|-------------|
| `--source` | Source: config profile name or backup directory path (required) |
| `--target` | Target: config profile name or backup directory path (required) |
| `--resources` | Comma-separated resource filter (e.g., `policies,scripts`). Same vocabulary as `pro backup`: `pro backup list-resources`. Shell-completes. |

> **`pro diff` takes no positionals.** `pro diff staging production` used to run a diff with both values discarded; it now exits 2 and names the flags that are still unset: `"jamf-cli pro diff" takes no positional arguments, but got "staging" (required flag(s) "source", "target" not set)`.

## Bulk Delete

All generated `delete` commands support bulk mode via `--from-file` (a file of IDs, names, or alternate identifiers) or `--group` (`computer-inventory` and `mobile-devices` only).

```bash
# Delete computers from a file of serial numbers
jamf-cli pro computer-inventory delete --from-file decommissioned.txt --yes

# Delete all members of a computer group
jamf-cli pro computer-inventory delete --group "Decommissioned Macs" --yes

# Delete all members of a mobile device group
jamf-cli pro mobile-devices delete --group "Retired iPads" --yes

# Delete scripts by name from a file
jamf-cli pro scripts delete --from-file old-scripts.txt --yes

# Preview without executing
jamf-cli pro buildings delete --from-file buildings.txt --dry-run
```

The file accepts IDs, names and alternate identifiers:

```text
# decommissioned.txt
C02X1234
C02Y5678
42
Neil's MacBook
```

For the full flag reference, see [[CLI Patterns#Bulk delete (--from-file and --group)]].

> **Note:** `mobile-devices delete` uses the Classic API under the hood, because the modern mobile devices API has no DELETE operation.

## Bulk Operations

`pro bulk` performs bulk mutations across policies, computer groups, and MDM commands. Default behavior is dry-run: nothing changes unless you pass `--yes`.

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

`--target-group` names the **static** group to modify. The targets come from either `--from-file` (one computer ID or serial per line) or `--group` (the members of another computer group). The two are mutually exclusive.

```bash
# Add a list of computers to a static group (dry-run)
jamf-cli pro bulk add-to-group --target-group "Quarantine" --from-file serials.txt

# Execute
jamf-cli pro bulk add-to-group --target-group "Quarantine" --from-file serials.txt --yes

# Use another group's members as the targets
jamf-cli pro bulk add-to-group --target-group "Quarantine" --group "Failed Patch Macs" --yes

# Remove from a static group
jamf-cli pro bulk remove-from-group --target-group "Quarantine" --from-file serials.txt --yes
```

> **Since v1.27.0:** serials in `--from-file` are resolved to computer IDs first. Previously each line was passed straight through as a numeric ID, so a file of serials (the advertised input) returned 409 "Unable to match computer". A line matching no computer is named on stderr and skipped, and counts as a failure in the summary and the exit code (tolerate it with `--allow-partial-failure`); if nothing resolves, or the file is empty, the command fails without changing anything. Lookups are batched (~one request per 100 entries), so large files no longer cost one request per line. The same applies to `send-command`.

### Send MDM command to a group

```bash
# Preview — no changes
jamf-cli pro bulk send-command --command BlankPush --group "All Macs"

# Execute
jamf-cli pro bulk send-command --command BlankPush --group "All Macs" --yes

# Destructive command (requires --confirm-destructive)
jamf-cli pro bulk send-command --command EraseDevice --group "Decommissioned" --yes --confirm-destructive
```

## File Uploads

Files are uploaded in two different ways, depending on the resource.

### File-based fields on create / update / apply

Most file-carrying resources use a dedicated **file flag** on `create`, `update`, and `apply`. The file's contents populate a single body field, and you supply any metadata (name, category, scope, etc.) in the normal JSON/XML body. The CLI handles encoding, companion fields and name fallback. If the request body already contains the target field, the file flag wins; companion fields and name fallback only fill when absent.

| Resource | Flag | Field populated |
|----------|------|-----------------|
| `scripts` | `--script-file` | `scriptContents` |
| `computer-extension-attributes` | `--script-file` | `scriptContents` (only for `SCRIPT` inputType) |
| `volume-purchasing-locations` | `--token-file` | `serviceToken` (raw; `.vpptoken` is already base64-encoded JSON). Also works on `patch`. |
| `device-enrollments` | `--token-file` | `encodedToken` + auto-fills `tokenFileName`. Use `apply --name <name> --token-file <path>` to create or rotate a DEP token in one step; `apply` composes the token upload and the metadata PUT for you. |
| `classic-macos-config-profiles` | `--mobileconfig-file` | `<general><payloads>` (CDATA-wrapped; PayloadUUID preserved on update). Or use `--custom-payload-file` to build the payload from a preference plist; see [Configuration Profiles](#configuration-profiles-classic-api). |
| `classic-mobile-config-profiles` | `--mobileconfig-file` | `<general><payloads>` (CDATA-wrapped; PayloadUUID preserved on update) |
| `classic-mac-apps` | `--appconfig-file` | `<app_configuration><preferences>` (fetch-merge-put; other fields untouched) |
| `classic-mobile-apps` | `--appconfig-file` | `<app_configuration><preferences>` (fetch-merge-put; other fields untouched) |

Prefer `apply` for file-field workflows: it creates or replaces by name in a single call, so you don't have to branch on whether the resource already exists.

```bash
# Apply (upsert) a script by name — create or replace
echo '{"name":"Deploy Agent"}' \
  | jamf-cli pro scripts apply --script-file /path/to/deploy.sh --yes

# Extension attribute populated from a script file (SCRIPT inputType).
# --scaffold prints the JSON template for the rest of the body.
jamf-cli pro computer-extension-attributes apply --scaffold

# Apply (upsert) a VPP location by name
jamf-cli pro volume-purchasing-locations apply --name "ACME Engineering" \
  --token-file /path/to/acme.vpptoken --yes

# Patch a VPP location's token (merge-patch — other fields untouched)
jamf-cli pro volume-purchasing-locations patch --name "ACME Engineering" \
  --token-file /path/to/acme.vpptoken

# Create or rotate a DEP server token
jamf-cli pro device-enrollments apply --name "ACME Production" \
  --token-file /path/to/server_token.p7m --yes

# Apply (upsert) a macOS configuration profile from a .mobileconfig file.
# On replace, the existing PayloadUUID is preserved so the profile renews cleanly.
cat > profile-meta.xml <<EOF
<os_x_configuration_profile>
  <general>
    <name>Wi-Fi Settings</name>
    <category><name>Network</name></category>
  </general>
</os_x_configuration_profile>
EOF
jamf-cli pro classic-macos-config-profiles apply \
  --from-file profile-meta.xml \
  --mobileconfig-file /path/to/wifi.mobileconfig \
  --yes

# Update AppConfig for an existing Mac App by name — scope, category, and
# every other attribute are preserved (fetch-merge-put)
jamf-cli pro classic-mac-apps apply \
  --name "Slack" \
  --appconfig-file /path/to/slack-appconfig.plist \
  --yes
```

If you need finer control, `create` and `update` are still generated for each of these resources. `patch` is useful when you want to change one field without re-submitting the whole body (e.g. rotating a VPP token without re-sending the location name, country code, etc.). The legacy `upload-token` / `upload-token-by-id` DEP subcommands and the `--rename` flag were removed in v1.12.0.

### Upload subcommands (attachments and binary files)

Resources with a dedicated upload endpoint still expose an `upload` subcommand. These upload a binary file to a separate upload URL, not a body field on the main resource.

> **A `.pkg` upload through a platform gateway profile is currently refused.** The gateway sits behind a CDN/WAF that inspects `.pkg` content and blocks it before it reaches Jamf Pro. Upload through an instance profile (`auth-method: oauth2` or `token`) instead. The CLI now reports this as what it is rather than as `permission denied (HTTP 403)` with an HTML page in the message:
>
> ```
> This is the gateway's CDN/WAF, not Jamf and not your API privileges, so no role change
> will help. Known triggers: "file://" anywhere in the request body (a legitimate value in
> some Classic payloads), .pkg upload content, and a burst of writes. The response cannot
> say which one fired. There is no client-side fix — retry a single request cold, and
> report it to Jamf.
> ```
>
> The response is CloudFront's own error page, so it cannot say which rule fired and carries no trace ID. There is deliberately no client-side workaround: rewriting a caller-supplied body to dodge a WAF rule would be silent and lossy.

```bash
# Upload a package file
jamf-cli pro packages upload --file /path/to/app.pkg

# Upload with a custom display name
jamf-cli pro packages upload --file /path/to/app.pkg --name "My App 1.2"

# Upload to a specific category
jamf-cli pro packages upload --file /path/to/app.pkg --category-id 5

# Set installation priority (1–20; default: 10)
jamf-cli pro packages upload --file /path/to/app.pkg --priority 1

# Replace existing package with the same name (skip confirmation)
jamf-cli pro packages upload --file /path/to/app.pkg --yes

# Other file-bearing resources with dedicated upload endpoints
jamf-cli pro icon upload --file /path/to/icon.png
jamf-cli pro inventory-preload upload --file /path/to/preload.csv
jamf-cli pro computer-inventory upload --serial C02X1234 --file /path/to/attachment.pdf
jamf-cli pro computer-extension-attributes upload --file /path/to/script.sh
jamf-cli pro enrollment-customization-images upload --file /path/to/branding.png
jamf-cli pro mobile-device-prestages upload --name "Standard iPad" --file /path/to/image.png
jamf-cli pro self-service upload --file /path/to/logo.png
```

> **Note:** The standalone `pro scripts upload` and `pro classic-*-config-profiles upload` subcommands were removed in v1.11.0. Use the file-based field flags (`--script-file`, `--mobileconfig-file`) on `create`/`update`/`apply` instead. They give you control over every body field (category, scope, priority, etc.) rather than the hard-coded upload behaviour.

### Sync packages from cloud storage

`packages sync` (also available as `jcds sync`) mirrors the Jamf Cloud Distribution Service (JCDS) to a local directory. Downloads missing files, re-downloads files whose SHA3-512 checksum has changed, and optionally removes local files no longer on JCDS. Designed for scheduled runs on file-share distribution points.

```bash
# Sync to /Volumes/Packages (safe — never deletes local files)
jamf-cli pro packages sync --dir /Volumes/Packages

# Sync and remove local files not present on JCDS
jamf-cli pro packages sync --dir /Volumes/Packages --delete

# Preview what would change without modifying anything
jamf-cli pro packages sync --dir /Volumes/Packages --delete --dry-run

# Increase parallel download concurrency (default: 4)
jamf-cli pro packages sync --dir /Volumes/Packages --concurrency 8
```

Output is a JSON report with a `summary` and a `files` array:

```bash
# Show summary counts
jamf-cli pro packages sync --dir /Volumes/Packages | jq '.summary'

# Show only failed files
jamf-cli pro packages sync --dir /Volumes/Packages \
  | jq '[.files[] | select(.status == "failed")]'
```

| Flag | Default | Description |
|------|---------|-------------|
| `--dir` | _(required)_ | Local directory to sync into |
| `--delete` | `false` | Delete local files not present on JCDS |
| `--dry-run` / `-n` | `false` | Preview changes without executing |
| `--concurrency` | `4` | Number of parallel downloads |

File status values in the report: `downloaded`, `updated`, `skipped`, `deleted`, `failed` (live run); `would-download`, `would-update`, `would-delete` (dry run).

### Download a single JCDS file

`jcds download` retrieves a single file from the Jamf Cloud Distribution Service by fetching a pre-signed URL and streaming it to disk.

```bash
# Download by filename (output path defaults to the filename)
jamf-cli pro jcds download MyPackage.pkg

# Download to an explicit output path
jamf-cli pro jcds download MyPackage.pkg --output /tmp/MyPackage.pkg

# Equivalent using --name
jamf-cli pro jcds download --name MyPackage.pkg
```

| Flag | Description |
|------|-------------|
| `--name` | Name of the file to download (alternative to positional argument) |
| `--output` / `-O` | Output file path (default: `<fileName>` in the current directory) |

## Additional MDM Commands

> **`pro computers settings`, `pro computers set-auto-admin-password` and `pro mobile-devices settings` are refused on a gateway profile**. See the table under [Device Actions](#device-actions). They need an instance (`oauth2` or `token`) profile.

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

Classic resources support standard actions (`list`, `get`, `create`, `update`, `delete`) with `--name` for name-based lookups, and `apply` for name-based upsert where available. Some read-only resources support only a subset: `classic-accounts` is `list`-only, while `classic-computer-history` and `classic-mobile-history` are `get`-only. A few Classic endpoints whose shape can't be generated are hand-written and take flags instead of a subcommand. `classic-computer-app-usage` (see [above](#application-usage-classic-api-v1250)) carries its date range in the URL path, so it has no `list`/`get` pair at all.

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

## eBooks (Classic API)

`classic-ebooks` exposes full CRUD plus scope management for eBook resources.

```bash
# List all eBooks
jamf-cli pro classic-ebooks list -o table

# Get an eBook by ID or name
jamf-cli pro classic-ebooks get 5
jamf-cli pro classic-ebooks get --name "iPad User Guide"

# Create or replace by name
cat ebook.xml | jamf-cli pro classic-ebooks apply --yes

# Delete by name
jamf-cli pro classic-ebooks delete --name "Outdated Guide" --yes

# Scope management
jamf-cli pro classic-ebooks scope get "iPad User Guide"
jamf-cli pro classic-ebooks scope add "iPad User Guide" --mobile-device-group "All iPads"
jamf-cli pro classic-ebooks scope remove "iPad User Guide" --section exclusion --building "London"
```

## JSS User Groups (Classic API)

`classic-user-groups` manages JSS user groups. These groups are referenced in policy and eBook scope limitations.

```bash
# List all JSS user groups
jamf-cli pro classic-user-groups list -o table

# Get a group by ID or name
jamf-cli pro classic-user-groups get 3
jamf-cli pro classic-user-groups get --name "Staff"

# Create or replace by name
cat user-group.xml | jamf-cli pro classic-user-groups apply --yes

# Delete by name
jamf-cli pro classic-user-groups delete --name "Old Group" --yes
```

## LDAP Servers (Classic API, v1.21.0+)

`classic-ldap-servers` manages on-prem LDAP server connections (connection settings + attribute mappings) via the Classic API. This is the only way to create, update, or delete an LDAP server from the CLI; the modern `classic-ldaps get` command is a read-only mappings view with no create/update/delete.

```bash
# List all LDAP servers
jamf-cli pro classic-ldap-servers list -o table

# Get by ID or name
jamf-cli pro classic-ldap-servers get 3
jamf-cli pro classic-ldap-servers get --name "Corporate AD"

# Create or replace by name
cat ldap-server.xml | jamf-cli pro classic-ldap-servers apply --yes

# Delete by name
jamf-cli pro classic-ldap-servers delete --name "Decommissioned LDAP" --yes
```

## Optimistic Locking (Prestages)

Prestage resources (`computer-prestages`, `mobile-device-prestages`) use optimistic locking via a `versionLock` field in their JSON body. When you run `update` or `apply` on a prestage, the CLI fetches the current version lock from the server and injects it into your request before sending. You never set a `versionLock` value yourself.

- **Update:** The CLI GETs the current resource, extracts all `versionLock` fields (including nested ones in `locationInformation`, `purchasingInformation`, `accountSettings`), and injects them into your request body before sending the PUT.
- **Apply (create):** the CLI sets version locks to `0` for new resources.
- **Apply (replace):** Same GET-then-inject pattern as update.
- **Scope operations:** `create-scope`, `update-scope`, and `delete-multiple` on prestage scopes also fetch and inject the current version lock.

> **`create-scope` and `update-scope` did not ship before v1.29.0**, on either prestage resource. `GET`, `POST` and `PUT` all sit on `/v2/<resource>/{id}/scope`, and the collection-level `GET .../scope` took the `scope` name, so the generator gave all three the same derived name and discarded two of them with a warning and exit 0. Verified: `pro computer-prestages create-scope 1` sends `POST /v2/computer-prestages/1/scope` and `update-scope` sends the `PUT`, each carrying the fetched `versionLock`. On the mobile side, `delete-multiple` is now `scope-delete-multiple` (`POST /v2/mobile-device-prestages/{id}/scope/delete-multiple`) and `attachments-delete-multiple` (`POST /v3/mobile-device-prestages/{id}/attachments/delete-multiple`); the bare `delete-multiple` used to be the attachments one, and both old invocations refuse and name both replacements.

So you can export a prestage, edit it and pipe it back to `update` or `apply`: the CLI replaces the stale `versionLock` in your export with the current server value.

If a genuine concurrent modification occurs between the CLI's GET and PUT, the server returns an HTTP 409 Conflict error.

## Auth Token

Print a valid Jamf Pro access token. The CLI refreshes the token if it has expired. Useful for debugging API calls with `curl` or feeding a token into another tool without managing the OAuth2 flow yourself.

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

## Gateway Profiles: Refused Commands

On a platform gateway profile (`auth-method: platform`), **59 `pro` command entries are refused before a request is sent**, with exit code **8** (`Refused by policy`). They are outside the gateway's published Jamf Pro or Classic API. Several of them still answer today. That is transitional, and being refused now is cheaper than the eventual bare `403 BAD_PERMISSIONS` with nothing saying a withdrawal caused it.

Ask the binary in hand rather than trusting a list in a wiki page:

```bash
jamf-cli commands -o json \
  | jq -r '.[] | select(.gateway=="unserved") | .command + "\t" + .gatewayBasis'
```

A refused row carries `gateway` (`"unserved"`), `gatewayBasis` (why it is refused; every current entry is `unpublished`, meaning the published spec does not declare it) and `gatewayDetail` (the spec version that omits it, or the method it omits).

> **The count fell from 75 to 59 in v1.29.0, and the gateway un-refused none of them.** Spec-derived resource naming folded the withdrawn versions of the computer-group and computer-inventory families into the resource whose served version wins, so `pro static-computer-groups` and the deprecated v1 device actions stopped *existing* rather than being refused (six and two entries). Two were `pro policy-properties`, whose unversioned legacy twin `/settings/obj/policyProperties` is no longer ingested while the `/v1/policy-properties` it shared a tag with is published. The remaining eight came back when spec build v2082 restored the whole Classic patch family. Nothing on the wire changed for any of them.

Verified on a live gateway profile (`-p platform-mockingbird`, EU, environment-scoped):

| Command | Result |
|---|---|
| `pro api-roles list` | exit **8**, `not part of the Jamf Platform gateway's published API` |
| `pro environment-type get` | exit **8**, same |
| `pro mdm commands` | exit **8**, detail *"The gateway's Jamf Pro API 11.31.0 declares GET on this path but not POST."* |
| `pro mobile-devices lock --serial <serial> --yes --confirm-destructive` | exit **8**, same method-specific detail |
| `pro static-computer-groups list` | exit **0** — returns the groups, warning only that the name retires on 2027-03-09 |
| `pro classic-patch-titles list` | exit **0**, returns XML |
| `pro classic-patch-policies list` | exit **0**, returns XML |
| `pro policy-properties get` | exit **0**, returns JSON |

The refusal names the resolved credentials in its `hint` rather than the command's own `--help` line, so an env-var CI job gets the same answer as a profile:

```
$ jamf-cli -p platform-mockingbird pro api-roles list
hint:    auth-method platform against the gateway, from profile "platform-mockingbird"
```

The command's own `--help` carries the caveat too, so `--help` is enough to check before writing a script:

```
$ jamf-cli -p platform-mockingbird pro api-roles list --help
Get roles with Search Criteria

Through the Jamf Platform gateway: outside the published API and refused. Not declared by
the gateway's Jamf Pro API 11.31.0. The gateway may still route it today, but that is
transitional. Requires a profile pointed at a Jamf Pro instance (auth-method oauth2 or
token).
```

**No refused command currently names a successor.** The curated table of replacements is empty — its one entry was `pro static-computer-groups`, which is no longer a command of its own, and every other refused command was checked and has no gateway-served substitute. So no refused `--help` or refusal carries a *use this instead* sentence, and no refused row in `commands -o json` carries a `gatewaySuccessor` key (it is omitted when empty). The mechanism is intact and reads from one table, so expect an entry to reappear at a future spec ingest rather than treating its absence as permanent.

The families affected, all 59:

| Refused | Count | Notes |
|---------|-------|-------|
| `pro mobile-devices` MDM actions | 16 | `apply-redemption-code`, `clear-passcode`, `clear-restrictions-password`, `delete-user`, `disable-lost-mode`, `enable-lost-mode`, `lock`, `log-out-user`, `play-lost-mode-sound`, `refresh-cellular-plans`, `request-mirroring`, `restart`, `settings`, `shutdown`, `stop-mirroring`, `unlock-user-account`. See [Device Actions](#device-actions) |
| `pro api-integrations` | 7 | `apply`, `client-credentials`, `create`, `delete`, `get`, `list`, `update` |
| `pro classic-computer-configs` | 7 | The resource and its six verbs. Dead resource; the instance 404s it too |
| `pro api-authentication` | 6 | `current`, `invalidate-token`, `keep-alive`, `list`, `oauth-token`, `token` — the instance's own `/v1/auth` endpoints |
| `pro api-roles` | 6 | `apply`, `create`, `delete`, `get`, `list`, `update`. Use Jamf Pro's own UI or an instance profile |
| `pro computer-inventory` MDM actions | 8 | `disable-remote-desktop`, `enable-remote-desktop`, `lock`, `restart`, `set-auto-admin-password`, `set-recovery-lock`, `settings`, `shutdown`. `erase`, `remove-mdm` and `flush-commands` still work |
| `pro jamf-pro-initialization` | 3 | `initialize`, `initialize-database-connection`, `platform-initialize` — bootstraps an on-prem Jamf Pro from an activation code; not applicable to a cloud tenant |
| `pro api-role-privileges` | 2 | `list`, `search` |
| `pro environment-type get` | 1 | |
| `pro macos-managed-software-updates list` | 1 | |
| `pro mdm commands` | 1 | The generic command-issuing endpoint |
| `pro sso-oauth-session-tokens list` | 1 | The instance's own session-token endpoint |

`pro auth token` and `platform auth token` are hand-written and are **not** refused; use those to print a token.

Seven of the 59 are Classic (`pro classic-computer-configs`), and their `gatewayDetail` reads *"not declared by the gateway's Classic API 11.28.0, which trails the Pro API's version"*. That resource is dead rather than merely undocumented — the instance 404s it too — but the version skew is the case to watch: a Classic resource added since 11.28 would be indistinguishable here from one withdrawn, and would be refused on a stale spec.

**The remedy is a second profile.** Keep the gateway profile for Platform API work and add an `oauth2` profile pointed at the Jamf Pro instance for the refused commands:

```bash
jamf-cli -p my-instance pro computers lock --serial C02X1234 --yes --confirm-destructive
```

`JAMF_CLI_ALLOW_UNPUBLISHED=1` downgrades an *unpublished* refusal to a stderr warning and sends the request anyway. It is a stopgap for one job, not a mode to settle into: the warning it substitutes cannot be silenced by `--quiet` or `--no-hints`, and the route it depends on is going away. It has no effect on a refusal whose basis is `probe`, because there is no route to reach.

The reverse direction is refused the same way: a Platform-only command on an instance profile exits **8**, naming the profile, its resolved auth method and `platform setup`.

Full detail, including the base URL change and the three scope levels, is in [[Platform API GA Migration]].

### What a 403 tells you

A `403` now names the permission it wanted **in the vocabulary of the API that answered**:

- **An instance request** (`oauth2` / `token` profile) names Jamf Pro API-role privileges, as Jamf Pro's own picker spells them: `Read Categories`.
- **A gateway request** names Jamf Account capability permissions, plus the section and permission name Jamf Account's Platform API integration picker shows, so `categories:read` renders as *Organizational context > Categories: Read*. An integration can only be created in Jamf Account, whose picker is searched by name and shows a slug nowhere.

The two are not interchangeable and neither is derivable from the other, so `commands -o json` carries both: `privileges` (Jamf Pro API-role names), `gatewayPrivileges` (capability slugs), `gatewayPermissions` (those rendered as the picker's words), and `api` naming the serving API.

```bash
# What does this command need, and from which API?
jamf-cli commands -o json \
  | jq '.[] | select(.command=="pro categories list")
        | {api, privileges, gatewayPrivileges, gatewayPermissions}'
```

## Diagnostic Command

`doctor` diagnoses local config, credentials, and server reachability without requiring auth, which makes it most useful when auth is broken.

```bash
# Diagnose the active profile
jamf-cli doctor

# Diagnose a specific profile by name
jamf-cli doctor my-profile

# Machine-readable output
jamf-cli doctor -o json
```

Output sections:
- **CONFIG**: path to the config file and whether it exists
- **ACTIVE PROFILE**: name, URL, auth method, and credential references (secrets shown as `abcd••••` fingerprints only). Flags any credential shadowed by an environment variable at runtime.
- **ENVIRONMENT**: all credential-related env vars and their state
- **CONNECTIVITY**: unauthenticated HEAD probe of the profile URL with HTTP status and latency

`doctor` performs no auth; the connectivity probe is a bare HEAD request to test DNS/TLS reachability.

## Utility Commands

```bash
jamf-cli config list --status              # List profiles with health check
jamf-cli config show                       # Show resolved configuration
jamf-cli pro setup                         # Bootstrap OAuth2 credentials (see below)
jamf-cli platform setup                    # Configure platform gateway profile
jamf-cli completion install                # Install shell completions
jamf-cli version                           # Print version info
jamf-cli version -v                        # Include spec provenance (file + SHA256 for each generated command source)
jamf-cli version -o json                   # Structured version report
```

`version` reports the CLI version, build commit/date, and (v1.18.0+) the **Jamf Pro spec version** the commands were generated against (`specProVersion`, `11.31.0` in v1.29.0). With `-v` it also prints spec provenance, the source file and SHA256 hash for each generated command group (`pro`, `proClassic`, `platform`), which helps when diagnosing why a command 404s against an older instance. Pass `-o json` or `-o yaml` for a structured, machine-readable report.

### `pro setup` credential sources (v1.29.0+)

`pro setup` writes OAuth2 client credentials for a Jamf Pro instance as a config profile, from one of two sources. Every credential is typed at an interactive prompt — no flag, environment variable or stdin route accepts one, so nothing lands in shell history, `ps` output or a CI log.

| Flag | Default | Description |
|------|---------|-------------|
| `--credentials` | `existing` | `existing`: you supply the client ID and secret for an API client you already created in Jamf Pro (Settings > API roles and clients); its own API role decides what the CLI can do. `create`: authenticates with a Jamf Pro account, creates an API role and client, and generates credentials. The username and password are never stored. |
| `--scope` | `standard` | `read-only`, `standard` or `full-admin`. Scopes the role `--credentials create` builds. Refused with `existing`. |
| `--rotate-credentials` | false | Regenerate client credentials for an existing integration. `--credentials create` only. |
| `--profile-name` | `default` | Profile name to write. Ignored with `--from-file`. |
| `--url` | | Jamf Pro server URL |
| `--from-file` | | File of one Jamf Pro URL per line, for multi-instance setup. Profiles are auto-named `pro-<subdomain>`. |

With `--credentials existing`, the pair is exchanged for a token **before** anything is written, so a mistyped secret fails at setup rather than on the first command. With `--from-file`, `existing` asks for a client per instance, because Jamf Pro issues an API client against the instance it lives on.

A flag that cannot apply to the chosen source is refused rather than ignored, with exit **2** and nothing written:

```
$ jamf-cli pro setup --credentials existing --scope full-admin
--scope cannot be used with --credentials existing: the privileges come from the API role
already attached to your client in Jamf Pro

$ jamf-cli pro setup --credentials existing --rotate-credentials
--rotate-credentials cannot be used with --credentials existing: jamf-cli did not issue the
client and cannot rotate its secret; generate a new secret in Jamf Pro and re-run setup

$ jamf-cli pro setup --credentials bogus
invalid --credentials "bogus": must be one of: existing, create
```

`--no-input` is refused on both sources, because both read every secret from a prompt.

> **`--credentials create` is on a deprecation path that is not this CLI's.** Local Jamf Pro accounts, SAML and LDAP/directory administrator authentication are deprecated for cloud-hosted Jamf Pro, with an estimated removal in the second half of 2027; self-hosted instances are not affected. When those accounts go, this path has no account left to authenticate with. Prefer an existing API client, or `jamf-cli platform setup` for the Platform API. `pro setup --help` carries the notice and the Jamf link.

Full walkthrough: [[Setup Guide]].

### Tenant version compatibility check (v1.18.0+)

On the first authenticated command against a profile, the CLI probes the tenant's Jamf Pro version endpoint (`/api/v1/jamf-pro-version`) and compares it against the spec version the binary was built from. If the tenant is running an **older** Jamf Pro than the spec version, it prints a one-line warning to **stderr**:

```
warning: tenant is on Jamf Pro 11.20.0; this CLI was built against 11.31.0 — some commands may not be available
```

The result is cached for 24 hours per profile (`~/.config/jamf-cli/.version-cache.json`), so the probe costs at most one extra request per profile per day. The check is a non-blocking warning: commands still run, and it never touches stdout. Skip it entirely with `--no-version-check` or `JAMF_NO_VERSION_CHECK=1` (useful in CI/CD or against tenants that don't expose the version endpoint).

> **The mirror case (v1.26.0+):** this warns when the *tenant* is behind the CLI. For the opposite case, the CLI itself being behind its latest release, see [[Configuration & Profiles#Release Update Notice (v1.26.0+)]], which follows the same conventions (stderr only, 24-hour cache, three opt-outs, never in CI).
