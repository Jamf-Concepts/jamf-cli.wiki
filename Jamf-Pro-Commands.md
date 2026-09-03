# Jamf Pro Commands

Jamf Pro commands live under the `pro` namespace. For shared CLI patterns (apply, scaffold, pagination, patch, dry-run, destructive ops), see [[CLI Patterns]].

```
jamf-cli pro &lt;resource&gt; &lt;action&gt; [flags]
```

> **Since v1.27.0** the generated commands are built against the **Jamf Pro 11.31.0** API spec, which adds `pro environment-type get` (cloud services environment type), `pro digi-cert-settings privilege-check` (DigiCert account permissions), and `pro smtp-server allowed-auth-types`.

> **On a platform gateway profile (`auth-method: platform`), 75 `pro` command entries are refused before a request is sent** — exit code **8**, `Refused by policy`. The MDM device actions are the ones that hurt: `pro computers lock`/`restart`/`shutdown` and sixteen `pro mobile-devices` actions among them. See [Gateway Profiles — Refused Commands](#gateway-profiles--refused-commands) below and [[Platform API GA Migration]].

> **Where the Platform API lives.** Jamf Platform API commands are reached through this same `pro` namespace — blueprints, compliance benchmarks, platform devices, DDM reports; see [[Platform API Commands]]. The three exceptions are **Jamf AI Governance, Jamf Account and platform audit**, which are not Jamf Pro surfaces at all and live under a top-level `platform` namespace: see [[Jamf Platform Commands]].

## Aliases

| Command | Alias |
|---------|-------|
| `computers` | `comp` |
| `mobile-devices` | `md` |
| `scripts` | `scr` |
| `buildings` | `bld` |
| `categories` | `cat` |
| `departments` | `dept` |
| `group-tools` | `gt` |
| `api-roles` | `ar` |
| `api-integrations` | `ai` |
| `jamf-connects` | `jamf-connect` |
| `jamf-protect` | `jp` |
| `device` | `dev` |
| `config` | `cfg` |

```bash
jamf-cli pro computers list          # same as: jamf-cli pro comp list
jamf-cli pro mobile-devices list -o table   # same as: jamf-cli pro md list -o table
jamf-cli pro scripts list           # same as: jamf-cli pro scr list
```

## Overview

The `overview` command fetches data from ~39 API endpoints in parallel and displays a consolidated summary of your Jamf Pro instance. When platform gateway auth is active, it also includes Platform API data.

- **Health &amp; Alerts** -- Active alerts, server health, SLASA/CSA scopes
- **Instance** -- Server URL, Jamf Pro version, gateway URL (platform auth)
- **Fleet** -- Managed/unmanaged computer and mobile device counts, check-in frequency
- **Enrollment &amp; Certificates** -- ADE instances with per-instance token expiry, VPP locations with per-location token expiry, APNs certificate status, MDM auto-renewal, DEP sync status, prestages
- **Configuration** -- Policies, config profiles, packages, scripts, patch titles, App Installers, eBooks, webhooks
- **Organization** -- Sites, buildings, departments, categories, computer smart/static groups, mobile smart/static groups, static user groups
- **Features** -- SSO (SAML + Admin), volume purchasing, DEP, cloud deployments, patch management, SMTP

```bash
jamf-cli pro overview              # table format
jamf-cli pro overview -o json      # JSON for scripting
```

## Computers (`comp`)

> **These commands send `/v4/computers-inventory`**, and `get` reads the v4 detail endpoint. The generated subcommands retry the `/v1` path once on a `404` and warn on stderr, so an instance still on an older API keeps working. `pro comp erase` and `pro comp remove-mdm` are hand-written and send `/v4/computers-inventory/{id}/…` with **no** fallback — an instance that does not serve v4 answers `404`. Flags, targeting and confirmation are unchanged.
>
> Through a gateway profile, `-v` shows the GA path shape — `/pro/v4/…`, with no `/api` segment — and the default section set:
>
> ```
> GET https://eu.api.jamfcloud.com/pro/v4/computers-inventory?section=GENERAL&section=HARDWARE&section=OPERATING_SYSTEM&page=0&page-size=100
> ```

`list` and `get` hit the detail endpoint and return the `GENERAL` section by default. Use `--section` to include additional sections such as `HARDWARE`, `OPERATING_SYSTEM`, `SECURITY`, `USER_AND_LOCATION`, or `DISK_ENCRYPTION`. The flag is repeatable. Run `jamf-cli pro computers list --help` for the full section list supported by the Jamf API.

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

> **Note:** `computers` and `computers-inventory` are now aliases of the same resource. `comp` remains the short alias. Filter and sort fields live inside sections (e.g. `general.name`, `hardware.serialNumber`) — see `jamf-cli pro computers list --help` for the full list.

> **Inventory collection custom paths are on v2, which narrowed the `scope` enum.** `pro computer-inventory-collection-settings custom-path` sends `/v2/…`, whose `scope` accepts **`APP` only** (case-sensitive). The withdrawn v1 accepted `[APP, FONT, PLUGIN]`. Nothing in `--help` says so — the Pro generator renders no allowed-value lists — so a `FONT` or `PLUGIN` path that used to work now answers a `400`.

## Mobile Devices (`md`)

`list` uses the detail endpoint with `--section` support (`get` returns the full device record and does not take `--section`). `list` shows serial number and model columns in the default table by fetching `HARDWARE` automatically. Common sections include `GENERAL`, `HARDWARE`, `USER_AND_LOCATION`, `SECURITY`, `APPLICATIONS`, `NETWORK`, and `CERTIFICATES`. Run `jamf-cli pro mobile-devices list --help` for the full list.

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

Classic API commands (`classic-*`) return raw XML by default — the native wire format. Use `-o` to convert:

| Format | Description |
|--------|-------------|
| (none) / `-o xml` | Pretty-printed XML (default for Classic API) |
| `-o raw` | Exact bytes from the API — no processing |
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

## Classic API Writes — `--from-file`, `--set`, `--scaffold`

Classic `create` and `update` read their XML body from **`--from-file`**, from **`--set`**, or — with neither flag — from stdin. `apply` takes `--from-file` or `--set` the same way.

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

`--scaffold` and `--set` are available on 111 of the 117 Classic `create`/`update`/`apply` commands, across 43 of the 54 Classic resources. The exceptions are `classic-computer-configs` (a dead resource) and `classic-patch-titles`, which bind no request-body schema; both still take `--from-file` and stdin, and both are refused on a gateway profile anyway.

`--help` on these commands now renders what the wire will not teach you: the required fields, the optional top-level sections, every enum's allowed values, and which fields carry credentials.

> **`--from-file` on `create`/`update` is new.** Previously only `apply` took a file and `create`/`update` were stdin-only — unreachable for callers that hand the CLI a body another way (AutoPkg's `JamfCLIRunner`, for one). A Classic body can carry a credential, so it belongs in a file, never in a flag value or in `argv`.

### `--set` builds the whole body

Classic `--set` is **not** the Platform/Security Cloud `--set`, which overlays onto a `--file` body. Classic `--set` builds the entire body, so it is **mutually exclusive with `--from-file`**:

```
--set and --from-file are mutually exclusive; --set builds the whole body, so pass the file
alone or set fields alone
```

That works because **a Classic `PUT` is a partial update**: fields the body omits keep their current values. A body carrying only `<name>` renames a network segment and leaves its address range, its override flags and a group's whole `criteria` array intact — so `--set` alone is a valid update, with no fetch-merge cycle.

Piping XML to stdin *and* passing `--set` is a warning rather than an error (`warning: --set builds the whole body; ignoring stdin`), because an empty stdin is what a CI runner hands every process.

### Why the validation matters more here

The Classic API hides a malformed body rather than reporting it. Wire-checked:

| You send | The API answers |
|----------|-----------------|
| An element the schema does not declare | `201` — and the element is silently dropped |
| A value outside an enum | `201` — and the field reads back as the default (`frequency: "Twice per fortnight"` becomes `Once per computer`) |
| A missing required field | `409`, with the field named inside an **HTML** error page, one field per response |

So `--set` refusing an unknown field and an out-of-enum value is the only validation this CLI performs that the server does not (each refusal exits **1**), and the **Allowed values:** block in `--help` is the part the wire will never teach you. A `[]` suffix on a dotted path there means it is each *element* of an array that is constrained — `account_maintenance.accounts[].action: Create | Reset | Delete | DisableFileVault` on `classic-policies create`, for instance.

```
--set bogus: network_segment_post declares no such field. Settable here: building, department, ...
--set general.frequency: "Twice per fortnight" is not one of Once per computer,
  Once per user per computer, ... (the Classic API accepts an out-of-range value and
  silently substitutes its default, so this is refused here)
```

An **empty** value for an enum field is refused too — `--set general.frequency="$FREQ"` with `FREQ` unset used to send `<frequency></frequency>`, which the API answered `200` while silently resetting the policy's execution frequency to `Once per computer`:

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

A secret the schema does not declare at all gets the *unknown-field* refusal instead, which reads differently — worth being able to tell apart:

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

> **Note:** On `update` and `apply` (replace), `<redeploy_on_update>All</redeploy_on_update>` is automatically injected so devices receive the updated profile without a re-enrol. The existing `PayloadUUID` and `PayloadIdentifier` are also preserved so the profile renews cleanly on device.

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

### Payload wire handling — v1.26.0+

The Classic API's `<payloads>` field does not behave the way its own XML says it does: the server entity-decodes the submitted payload one extra time and **rejects the write with HTTP 409 "Unable to update the database"** if the result contains a bare `&` or `<`. Because a plist must encode those characters, that meant any profile containing something as ordinary as `<string>R&amp;D</string>` could not be uploaded at all — and a backup round-trip (`get` XML piped back into `apply`) failed the same way. This is Jamf PI-827.

Since v1.26.0 the CLI handles the whole wire dance for you on `create`, `update`, and `apply` for both `classic-macos-config-profiles` and `classic-mobile-config-profiles`. No new flags — profiles that used to 409 now just upload:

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

What now happens automatically:

| Input | Handling |
|---|---|
| Any `&` or `<` in a payload value | Escaped to the one form the server accepts, then wrapped in CDATA |
| A GET/backup XML body piped back in | Entity-decoded first, so the true plist is recovered before re-escaping |
| A **CMS-signed** `.mobileconfig` | The inner profile is extracted and uploaded, with a note on stderr — the Classic API cannot preserve a signature |
| A **binary** plist (`bplist00` header) | Converted to XML |
| An embedded `]]>` or CDATA section inside the plist | Rewritten as escaped character data so it cannot terminate the wrapper early |

**Post-write verification.** After every successful write, the CLI re-fetches the stored payload and compares it against what you submitted. Where the server stored something different, it names the exact dotted paths on stderr:

```
warning: the server stored 2 payload value(s) differently than submitted (Jamf PI-827 — no wire format stores this mix of payload types faithfully): PayloadContent[3].LoginwindowText, PayloadContent[3].AdminHostInfo
```

That warning is not a CLI bug and there is no flag that fixes it. The server's storage behaviour is **per payload type**: types it re-renders — `com.apple.ManagedClient.preferences` (Custom Settings, values *and* dict keys) and `com.apple.notificationsettings` — store byte-exact, while every other macOS payload type and **all** mobile device payloads keep one extra entity layer, so a value containing a literal `&` or `<` arrives on device as `&amp;` / `&lt;`. No client can store those faithfully through this API — Jamf's own UI-created exports cannot be re-uploaded intact either. The warning exists so you find out at upload time rather than from a user. Where the value matters, deliver it as a Custom Settings (MCX) payload, or manage the profile through the Platform blueprints API instead.

> **Since v1.27.0:** the comparison normalises CR and CRLF line endings before diffing. The server rewrites `\r` to `\n` on ingest, which made every multi-line value — a login window banner, a script body, anything authored in Jamf Pro's own UI — report as stored unfaithfully. U+2028/U+2029/U+0085 are still compared strictly, because those do round-trip byte-exact and a difference there is real corruption.

> **Note:** The escaping and verification deliberately apply to configuration profiles only. `classic-mobile-apps --appconfig-file` was wire-probed on the same tenants and is fully spec-compliant — escaping *there* would corrupt values (`A & B` stored as `A &amp; B`), so AppConfig is left alone. The signed/binary/`]]>` handling in the table above still applies to it. Separately, `classic-mac-apps --appconfig-file` is accepted by the server and then silently discarded (a subsequent `get` returns no `app_configuration` at all) — Mac App Store AppConfig is deprecated server-side, so the flag exists but is effectively inert on current Jamf Pro.

## Packages (Classic API)

```bash
jamf-cli pro classic-packages list -o table           # List all packages
jamf-cli pro classic-packages get 50                  # Get package by ID
jamf-cli pro classic-packages get --name "Firefox"     # Get by name
```

## Accounts (Classic API)

List and manage Jamf Pro local accounts and groups via the Classic API. Full CRUD is supported on both subcommands.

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

## Groups (Classic API) — v1.18.0+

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

> The Modern API equivalents — `computer-groups-smart-groups` (alias `smart-computer-groups`), `computer-groups-static-groups`, `mobile-device-groups-smart-groups`, and `mobile-device-groups-static-groups` — are also available and return JSON. Use the Classic commands when you need the XML group payload (e.g. smart-group criteria) or are managing groups alongside other Classic resources.
>
> The older `pro static-computer-groups` resource is the withdrawn v2 endpoint and is **refused on a gateway profile**. Use `pro computer-groups-static-groups`, which is the same resource on the v3 endpoint the gateway publishes.

## Advanced Searches (Classic API) — v1.18.0+

`classic-advanced-mobile-device-searches` manages saved advanced mobile device searches via the Classic API, joining the existing `classic-advanced-computer-searches`. Full CRUD plus name-based `apply`, with `--name` lookup on `get`/`update`/`delete`.

```bash
jamf-cli pro classic-advanced-mobile-device-searches list
jamf-cli pro classic-advanced-mobile-device-searches get --name "Out of Compliance"
jamf-cli pro classic-advanced-mobile-device-searches apply --from-file search.xml --yes
```

## Patch Reports (Classic API)

> **Refused on a gateway profile.** The gateway's Classic API no longer declares the `/patchreports` subtree, so `pro classic-patch-reports get` needs an instance profile. Five `pro classic-patch-titles` subcommands and `pro classic-patch-policies list` are refused for the same reason — see [Gateway Profiles — Refused Commands](#gateway-profiles--refused-commands).

```bash
# Get a specific patch report by software title ID
# (Classic API exposes no list endpoint — reports are fetched by ID)
jamf-cli pro classic-patch-reports get 3
```

## Device History (Classic API) — v1.24.0+

`classic-computer-history` and `classic-mobile-history` fetch a device's Classic API history record — management commands, policy logs, audits, user/location history, and more. Both are `get`-only (no `list`); `get` looks up a device by `id`, `--name`, `--serialnumber` (or its new `--serial` alias), `--macaddress`, or `--udid`.

```bash
# Get a computer's full history by ID
jamf-cli pro classic-computer-history get 42

# Look up by serial number (--serial is an alias for --serialnumber)
jamf-cli pro classic-computer-history get --serial C02X1234

# Return only one section of the record, server-side, with --subset (tab-completable)
jamf-cli pro classic-computer-history get --serial C02X1234 --subset Commands
jamf-cli pro classic-mobile-history get --name "Lab iPad 12" --subset ManagementCommands
```

`--subset` narrows the response to a single section server-side (one value — the API's `&`-combined multi-subset syntax isn't supported here yet). Tab-complete to see the valid sections:

- **Computer history:** `General`, `ComputerUsageLogs`, `Audits`, `PolicyLogs`, `CasperRemoteLogs`, `ScreenSharingLogs`, `CasperImagingLogs`, `Commands`, `UserLocation`, `MacAppStoreApplications`
- **Mobile device history:** `General`, `ManagementCommands`, `UserLocation`, `Audits`, `Applications`, `Ebooks`

> **Note:** When `--subset` is combined with a non-ID lookup (e.g. `--serial`), the CLI first resolves the record's ID, then requests the subset by ID — the only form the Platform Gateway's Classic proxy allows. The `--serial` alias for `--serialnumber` is also available on `classic-mobile-devices get`.

## Application Usage (Classic API) — v1.25.0+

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

The response is flattened to one row per (date, application) in every output format: `date`, `name`, `version`, `foreground`, `open` — where **foreground** is minutes in the foreground and **open** is the launch count. That makes `-o json` directly pipeable into `jq` without walking the API's per-day nesting.

> **Note:** Unlike most `classic-*` commands, this one negotiates JSON with the server (that is the only way the endpoint returns its array-shaped body), so its output is JSON-shaped rather than XML.

## App Installers

`app-installers`, `app-installer-deployments`, `app-installer-titles`, and `app-installer-global-settings` expose the full set of App Installer endpoints, including per-deployment computers, installation summaries, history, version updates, and retry operations.

The App Installer endpoints are published in the gateway's Jamf Pro API, so **every one of these commands works on a platform gateway profile as well as on an instance profile**. Start with the feature probe: it reports whether App Installers is available at all, the Cloud Services Connection state, and which App Installer capabilities the environment has.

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
jamf-cli pro app-installer-deployments list

# Get a deployment by name
jamf-cli pro app-installer-deployments get --name "Slack"

# Create or replace a deployment
jamf-cli pro app-installer-deployments apply --from-file slack-deployment.json --yes

# Update a deployment's fields in place (fetch-merge-put with --set)
jamf-cli pro app-installer-deployments update --name "Slack" --set <key>=<value>

# Delete a deployment
jamf-cli pro app-installer-deployments delete --name "Slack" --yes

# Export all deployment configurations as CSV
jamf-cli pro app-installer-deployments export --out-file deployments.csv

# List computers in a deployment (by name or ID)
jamf-cli pro app-installer-deployments computers --name "Slack"

# Get installation summary for a deployment
jamf-cli pro app-installer-deployments installation-summary --name "Slack"
```

### Object history

```bash
# Get a deployment's object history (notes + change details, paginated)
jamf-cli pro app-installer-deployments history --name "Slack"

# Filter history with RSQL over username, date, note, details
jamf-cli pro app-installer-deployments history --name "Slack" --filter 'username=="admin"'

# Add a note to a deployment's object history (body piped via stdin)
jamf-cli pro app-installer-deployments add-history-note --name "Slack" --scaffold   # show the body template: {"note":""}
echo '{"note":"Approved for production"}' | jamf-cli pro app-installer-deployments add-history-note --name "Slack"
```

### Version updates and retries (v1.23.0)

```bash
# Trigger a version update for a deployment's app title
jamf-cli pro app-installer-deployments version-update --name "Slack"

# Retry all failed installations for one deployment
jamf-cli pro app-installer-deployments installation-retry --name "Slack"

# Retry failed installations across EVERY deployment in a single server-side call
jamf-cli pro app-installer-deployments installation-retry --all --yes

# Retry a failed installation on a single computer within a deployment
#   args: <deployment-id> <computerId>
jamf-cli pro app-installer-deployments installation-retry-by-computer-id 12 345
```

> **Note:** `installation-retry --all` hits the collection-level retry endpoint, retrying failures across all deployments in one request instead of iterating per deployment. `--yes` skips its confirmation prompt.

### Titles

```bash
# List available App Installer titles
jamf-cli pro app-installer-titles list

# Get a title by ID, or by name (matched against the catalogue's titleName)
jamf-cli pro app-installer-titles get 001
jamf-cli pro app-installer-titles get --name "Adobe Creative Cloud"

# Get a specific version of a title (default: the newest)
jamf-cli pro app-installer-titles get 001 --version 6.5.0

# List the versions available for a title (server-ordered)
jamf-cli pro app-installer-titles versions 001
jamf-cli pro app-installer-titles versions --name "Adobe Creative Cloud"

# Only versions above a floor
jamf-cli pro app-installer-titles versions 001 --start-version 6.0.0
```

> **`--name` matches the catalogue's `titleName`.** The titles collection declares no server-side `filter`, so a name lookup re-fetches and matches client-side, and the field it matches is `titleName` rather than `name`. Wire-checked against a 363-title catalogue: `get --name "Adobe Creative Cloud"` returns title `001` with `titleName`, `bundleId`, `publisher`, `iconUrl`, `version` and `installationPathShared`.

### Global settings

`app-installer-global-settings` is a singleton — no IDs.

```bash
# Get the settings object
jamf-cli pro app-installer-global-settings get

# Update it (run with --scaffold to see the field paths)
jamf-cli pro app-installer-global-settings update --set <key>=<value>

# Read the default Global Deployment Process Controls
# -> {"commandsBatchSize": 10000, "batchFrequencyInMinutes": 15,
#     "daysOfWeek": ["MONDAY", "TUESDAY", ...], ...}
jamf-cli pro app-installer-global-settings deployment-controls

# Object history for the settings (paginated; RSQL over username, date, note, details)
jamf-cli pro app-installer-global-settings history
jamf-cli pro app-installer-global-settings history --filter 'username!=admin'

# Add a note to that history
jamf-cli pro app-installer-global-settings add-history-note --scaffold   # {"note":""}
echo '{"note":"Enabled cloud services"}' | jamf-cli pro app-installer-global-settings add-history-note
```

### App Installer API behaviour worth knowing

None of these are stated in the spec:

- **An identifier must be a positive numeric string, or `-1`, and the shape is checked before the lookup.** `app-installer-deployments get 0` answers `400 INVALID_ID` (`id field must be string of positive numeric value or -1`), not a `404` — so a deliberately-doomed ID probe fails for the wrong reason.
- **`-1` is the no-assignment sentinel.** An omitted `smartGroupId` reads back as `"-1"`, never `""`. The same holds for `categoryId` and `siteId`, which document it for themselves.
- **A create's `href` is not callable through the gateway.** It is built from the Jamf Pro *instance* hostname with an `/api` prefix, neither of which exists on the gateway base URL. Take the `id` from the response and build your own path; never dereference the `href`.
- **Both retries answer `404` with an empty `errors` array when there is nothing to retry** — on a deployment that `get` answers `200` for in the same run. That is Jamf Pro's own response, not a routing gap.

## Scope Management

Classic API resources that support scope have a `scope` subcommand with `get`, `add`, and `remove` operations. This lets you view and modify scope without touching XML directly.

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

> **v1.18.0:** Individual `--computer` and `--mobile-device` values are resolved by format — a 40-character hex string is treated as a UDID, a plain integer as a numeric Jamf Pro ID, and anything else as a device name. (Serial numbers are not resolved by the scope subcommand; use the name, UDID, or numeric ID.)

After every `scope add` or `scope remove`, the CLI re-fetches the resource and verifies the change took effect — surfacing any server silent-drops as a clear error instead of a false-success message.

Operations are idempotent: adding an item that already exists is a no-op, and removing an item that isn't present is a no-op. Both print a message to stderr and return success.

## Device Deep-Dive

`pro device` shows a comprehensive, aggregated view of a single device — identity, hardware, OS, security posture, user info, MDM command history, and policy execution logs.

The device can be identified by Jamf Pro ID, serial number, or name. Resolution cascades: ID → serial → name.

```bash
jamf-cli pro device C02X1234                          # By serial number
jamf-cli pro device 42                                # By Jamf ID
jamf-cli pro device "Neil's MacBook"                  # By name
jamf-cli pro device C02X1234 -o json                    # JSON output (alias: dev)
```

MDM and policy history are fetched in parallel. When platform gateway auth is active, additional sections are included: blueprint assignments, compliance benchmark status, and DDM declaration state for the device. Partial failures (e.g., missing Classic API privileges) are shown as warnings on stderr without blocking the rest of the report.

> **Since v1.23.0:** MDM command history and policy execution rows show a completion timestamp (`dateCompleted`) alongside status, so you can see when each command or policy actually finished.

## Reports

`pro report` has subcommands that aggregate Jamf Pro data into operational summaries. All report commands default to table output.

| Subcommand | Description |
|------------|-------------|
| `security` | Fleet security posture: FileVault, Gatekeeper, SIP, firewall, OS distribution |
| `patch-status` | Patch compliance percentages per title; `--scan-failures` for per-policy failure detail |
| `device-compliance` | Devices with stale check-ins or outdated OS versions |
| `inventory-summary` | Hardware model and OS version breakdown |
| `software-installs` | Installed software version distribution |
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

- **Security Summary** — encryption rate, Gatekeeper/SIP/firewall compliance percentages
- **Flagged Devices** — devices with security gaps (missing FileVault, firewall off, etc.)
- **OS Version Distribution** — count and percentage per OS version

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

When running report commands via `multi`, output from all instances is **automatically aggregated**: summaries are combined and detail rows from each instance are merged into a single table with a profile column added. Use `--sequential` to see per-instance output instead.

```bash
# Aggregate patch compliance across all MSP instances
jamf-cli multi --filter 'pro-*' -- pro report patch-status

# See each instance's output separately
jamf-cli multi --filter 'pro-*' --sequential -- pro report security
```

## Group Tools

`group-tools` provides analysis and inspection tools for computer groups — filtering, membership inspection, unused-group detection, and full export.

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

Device action commands live under `pro computers` and `pro mobile-devices`. They target devices by serial number, name, ID, group, or file — and include safety gates for destructive operations.

> **Most MDM device actions are refused on a platform gateway profile**, with exit code **8**. They are issued through `POST /v2/mdm/commands`, which is not in the gateway's published Jamf Pro API — the gateway declares `GET` on that path but not `POST`. An admin who moves to a gateway profile loses the ability to lock, restart or shut down a device from the CLI until they add a second `oauth2` profile pointed at the Jamf Pro instance.
>
> | | Refused on a gateway profile | Still served |
> |---|---|---|
> | `pro computers` | `lock`, `restart`, `shutdown`, `enable-remote-desktop`, `disable-remote-desktop`, `set-recovery-lock`, `set-auto-admin-password`, `settings` | `blank-push`, `redeploy-framework`, `ddm-sync`, `renew-mdm`, `remove-mdm`, `erase`, `flush-commands` |
> | `pro mobile-devices` | `lock`, `restart`, `shutdown`, `enable-lost-mode`, `disable-lost-mode`, `play-lost-mode-sound`, `clear-passcode`, `clear-restrictions-password`, `delete-user`, `log-out-user`, `unlock-user-account`, `apply-redemption-code`, `refresh-cellular-plans`, `request-mirroring`, `stop-mirroring`, `settings` | `erase`, `unmanage`, `update-inventory`, `flush-commands` |
>
> `erase` and `remove-mdm` on computers are hand-written commands on a published path, which is why they survive; don't generalise the refusal to "all device actions". `pro mdm-commands commands`, the generic command-issuing endpoint, is refused too.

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

`--group` and `--from-file` enable bulk mode. All resolved devices are listed before execution.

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

Targeting accepts `--serial`, `--name`, `--id`, or `--group`. `--from-file` is not supported — flush targets one device or one group per call.

`--status failed` (the default) is the safe option: it removes stuck commands without discarding commands that have not yet been attempted. Only use `pending` or `both` when you intend to clear the entire queue.

Group flush requires `--yes` — no interactive prompt is offered because the blast radius is too high.

In CI/CD (`--no-input`), `--yes` is always required:

```bash
jamf-cli pro computers flush-commands --serial C02X1234 --no-input --yes
```

## Jamf Protect Deployment Tasks

Jamf Protect deployment tasks are the per-computer install/verification records Jamf Pro creates when a Jamf Protect plan (configuration profile) is deployed to devices via the tenant's Cloud Services Connection to Jamf Protect.

```bash
# Find the deployment UUID for a Protect plan (the "uuid" field)
jamf-cli pro jamf-protect-plans list

# List raw deployment tasks for that deployment, all statuses
jamf-cli pro jamf-protect-deployment-tasks tasks <deployment-uuid>
```

### retry-failed — v1.22.0+

`retry-failed` retries failed install tasks for a deployment, resolving a target device (or the whole deployment) to task IDs for you — the raw generated `retry <deployment-id>` command takes task IDs directly and has no lookup logic of its own.

```bash
# Retry the failed task for one computer, by serial number
jamf-cli pro jamf-protect-deployment-tasks retry-failed <deployment-uuid> --serial C02X1234ABCD

# Retry by management ID or UDID
jamf-cli pro jamf-protect-deployment-tasks retry-failed <deployment-uuid> --management-id 6f2c1e3a-...
jamf-cli pro jamf-protect-deployment-tasks retry-failed <deployment-uuid> --udid 00008030-001A2D...

# Retry every failed task in the deployment (requires --yes)
jamf-cli pro jamf-protect-deployment-tasks retry-failed <deployment-uuid> --all-failed --yes

# Retry specific deployment task IDs directly, skipping lookup
jamf-cli pro jamf-protect-deployment-tasks retry-failed <deployment-uuid> --task-ids 82,83

# Preview without executing
jamf-cli pro jamf-protect-deployment-tasks retry-failed <deployment-uuid> --all-failed --dry-run
```

| Flag | Description |
|------|-------------|
| `--serial` | Target one computer by serial number |
| `--management-id` | Target one computer by management ID (UUID) |
| `--udid` | Target one computer by UDID |
| `--all-failed` | Retry every failed task in the deployment — requires `--yes` |
| `--task-ids` | Retry specific deployment task IDs directly (advanced; skips lookup) |
| `--include-succeeded` | With `--serial`/`--management-id`/`--udid`, match that computer's task regardless of status |

Exactly one of `--serial`, `--management-id`, `--udid`, `--all-failed`, or `--task-ids` is required. `<deployment-uuid>` is the Protect plan's deployment UUID (the `uuid` field from `jamf-protect-plans list`) — not the config profile's numeric ID. Only `--all-failed` requires `--yes`; single-device targeting and `--task-ids` run without confirmation.

> **Note:** the Jamf Pro API's `status` filter on this endpoint returns HTTP 500 regardless of value, so `retry-failed` fetches every task for the deployment unfiltered and matches failed tasks (`status == GAVE_UP`) client-side.

## Multi-Instance Commands

```bash
jamf-cli multi pro overview                                  # Interactive profile selection
jamf-cli multi --filter 'pro-*' -- pro computers list -o table    # Glob filter
jamf-cli multi --profiles a,b,c -- pro overview              # Explicit list
jamf-cli multi --from-file instances.txt -- pro computers list    # From file (names or URLs)
jamf-cli multi --filter 'pro-*' -- pro report patch-status   # Aggregated report across instances
jamf-cli multi --filter 'pro-*' --sequential -- pro overview # Per-instance output (no aggregation)
```

Report commands (`pro report *`) are automatically aggregated when run via `multi`: summaries are combined and detail rows from all instances are merged with a profile column. Use `--sequential` to disable aggregation and see each instance's output in sequence.

## Backup

`pro backup` exports all configuration objects from a Jamf Pro instance to a local directory. Each object is saved as an individual YAML or JSON file. Server-generated fields (IDs, timestamps) are stripped by default for clean version-control diffs. Partial failures are tolerated — failed objects are recorded in `_failures.yaml` and the backup continues.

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
```

### Backup flags

| Flag | Default | Description |
|------|---------|-------------|
| `--output` | (required) | Destination directory |
| `--format` | `yaml` | Output format: `yaml` or `json` |
| `--resources` | (all) | Comma-separated resource filter (e.g., `policies,scripts`) |
| `--include-ids` | false | Retain server-generated IDs in output |
| `--concurrency` | `3` | Max parallel API requests (ceiling 10) |
| `--download-packages` | false | Also download package binaries hosted on JCDS to `packages/files/` (v1.23.0+) |

### Backup resource filter names

Common filter names for `--resources`:

| Filter | What's backed up |
|--------|-----------------|
| `policies` | Classic policies |
| `profiles` | macOS and iOS config profiles |
| `scripts` | Scripts |
| `extension-attributes` | Computer, mobile, and user extension attributes |
| `smart-groups` | Smart computer and mobile device groups |
| `static-groups` | Static computer and mobile device groups |
| `categories` | Categories |
| `buildings` | Buildings |
| `departments` | Departments |
| `mac-apps` | Mac App Store apps (`classic-mac-apps`) |
| `mobile-apps` | Mobile App Store apps (`classic-mobile-apps`) |
| `packages` | Classic packages metadata |
| `inventory-preloads` | Inventory preload records (exported as a single CSV file) |
| `prestages` | Computer and mobile device prestage enrollments, each with its device scope embedded (v1.21.0+) |
| `blueprints` | Platform API blueprints (requires platform auth) |
| `compliance-benchmarks` | Platform API compliance benchmarks (requires platform auth) |

Run `jamf-cli pro backup --resources inventory-preloads` to export inventory preload data as `inventory-preloads/inventory-preload-all.csv`. Unlike JSON resources, inventory preloads are downloaded as a single CSV from `/v2/inventory-preload/csv`.

> **Since v1.21.0:** `prestages` backs up computer and mobile device prestage enrollments and, for each one, fetches its per-ID device scope endpoint and embeds the sorted assigned serial numbers under a `scope` key — so a prestage's config and its device assignments travel together in one diff-friendly file instead of two.

> **Since v1.23.0:** `--download-packages` additionally downloads the package binaries backing the `packages` resource, saved to `packages/files/`. Only packages hosted on the Jamf Cloud Distribution Service (JCDS) can be downloaded this way — packages on other distribution points (on-prem file share, third-party cloud) have no reliable download path and are skipped with a warning.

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
| `--resources` | Comma-separated resource filter (e.g., `policies,scripts`) |

## Bulk Delete

All generated `delete` commands support bulk mode via `--from-file` (a file of IDs, names, or alternate identifiers) or `--group` (computers-inventory and mobile-devices only).

```bash
# Delete computers from a file of serial numbers
jamf-cli pro computers-inventory delete --from-file decommissioned.txt --yes

# Delete all members of a computer group
jamf-cli pro computers-inventory delete --group "Decommissioned Macs" --yes

# Delete all members of a mobile device group
jamf-cli pro mobile-devices delete --group "Retired iPads" --yes

# Delete scripts by name from a file
jamf-cli pro scripts delete --from-file old-scripts.txt --yes

# Preview without executing
jamf-cli pro buildings delete --from-file buildings.txt --dry-run
```

File format — IDs, names, and alternate identifiers are all accepted:

```text
# decommissioned.txt
C02X1234
C02Y5678
42
Neil's MacBook
```

For the full flag reference, see [[CLI Patterns#Bulk delete (--from-file and --group)]].

> **Note:** `mobile-devices delete` uses the Classic API under the hood — the modern mobile devices API has no DELETE operation.

## Bulk Operations

`pro bulk` performs bulk mutations across policies, computer groups, and MDM commands. Default behavior is dry-run — no changes are made unless `--yes` is provided.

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

`--target-group` names the **static** group to modify. The targets come from either `--from-file` (one computer ID or serial per line) or `--group` (the members of another computer group) — the two are mutually exclusive.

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

> **Since v1.27.0:** serials in `--from-file` are resolved to computer IDs first. Previously each line was passed straight through as a numeric ID, so a file of serials — the advertised input — returned 409 "Unable to match computer". A line matching no computer is named on stderr and skipped, and counts as a failure in the summary and the exit code (tolerate it with `--allow-partial-failure`); if nothing resolves, or the file is empty, the command fails without changing anything. Lookups are batched (~one request per 100 entries), so large files no longer cost one request per line. The same applies to `send-command`.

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

Most file-carrying resources use a dedicated **file flag** on `create`, `update`, and `apply` — the file's contents populate a single body field, and you supply any metadata (name, category, scope, etc.) in the normal JSON/XML body. The CLI handles encoding, companion fields, and name fallback automatically. If the request body already contains the target field, the file flag wins; companion fields and name fallback only fill when absent.

| Resource | Flag | Field populated |
|----------|------|-----------------|
| `scripts` | `--script-file` | `scriptContents` |
| `computer-extension-attributes` | `--script-file` | `scriptContents` (only for `SCRIPT` inputType) |
| `vpp-locations` | `--token-file` | `serviceToken` (raw; `.vpptoken` is already base64-encoded JSON). Also works on `patch`. |
| `device-enrollment-instances` | `--token-file` | `encodedToken` + auto-fills `tokenFileName`. Use `apply --name <name> --token-file <path>` to create or rotate a DEP token in one step — `apply` composes the token upload and the metadata PUT for you. |
| `classic-macos-config-profiles` | `--mobileconfig-file` | `<general><payloads>` (CDATA-wrapped; PayloadUUID preserved on update). Alternatively, use `--custom-payload-file` to build the payload from a preference plist — see [Configuration Profiles](#configuration-profiles-classic-api). |
| `classic-mobile-config-profiles` | `--mobileconfig-file` | `<general><payloads>` (CDATA-wrapped; PayloadUUID preserved on update) |
| `classic-mac-apps` | `--appconfig-file` | `<app_configuration><preferences>` (fetch-merge-put; other fields untouched) |
| `classic-mobile-apps` | `--appconfig-file` | `<app_configuration><preferences>` (fetch-merge-put; other fields untouched) |

Prefer `apply` for file-field workflows — it creates or replaces by name in a single call, so you don't have to branch on whether the resource already exists.

```bash
# Apply (upsert) a script by name — create or replace
echo '{"name":"Deploy Agent"}' \
  | jamf-cli pro scripts apply --script-file /path/to/deploy.sh --yes

# Extension attribute populated from a script file (SCRIPT inputType).
# --scaffold prints the JSON template for the rest of the body.
jamf-cli pro computer-extension-attributes apply --scaffold

# Apply (upsert) a VPP location by name
jamf-cli pro vpp-locations apply --name "ACME Engineering" \
  --token-file /path/to/acme.vpptoken --yes

# Patch a VPP location's token (merge-patch — other fields untouched)
jamf-cli pro vpp-locations patch --name "ACME Engineering" \
  --token-file /path/to/acme.vpptoken

# Create or rotate a DEP server token
jamf-cli pro device-enrollment-instances apply --name "ACME Production" \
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

> **A `.pkg` upload through a platform gateway profile is currently refused.** The gateway sits behind a CDN/WAF that inspects `.pkg` content and blocks it before Jamf sees the request. Upload through an instance profile (`auth-method: oauth2` or `token`) instead. The CLI now reports this as what it is rather than as `permission denied (HTTP 403)` with an HTML page in the message:
>
> ```
> This is the gateway's CDN/WAF, not Jamf and not your API privileges, so no role change
> will help. Known triggers: "file://" anywhere in the request body (a legitimate value in
> some Classic payloads), .pkg upload content, and a burst of writes. The response cannot
> say which one fired. There is no client-side fix — retry a single request cold, and
> report it to Jamf.
> ```
>
> The response is CloudFront's own error page, so it cannot say which rule fired and carries no trace ID. There is deliberately no client-side workaround — rewriting a caller-supplied body to dodge a WAF rule would be silent and lossy.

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
jamf-cli pro icons upload --file /path/to/icon.png
jamf-cli pro inventory-preloads upload --file /path/to/preload.csv
jamf-cli pro computers-inventory upload --serial C02X1234 --file /path/to/attachment.pdf
jamf-cli pro computer-extension-attributes upload --file /path/to/script.sh
jamf-cli pro enrollment-customizations upload --file /path/to/branding.png
jamf-cli pro mobile-device-prestages upload --name "Standard iPad" --file /path/to/image.png
jamf-cli pro self-service-branding-images upload --file /path/to/logo.png
```

> **Note:** The standalone `pro scripts upload` and `pro classic-*-config-profiles upload` subcommands were removed in v1.11.0. Use the file-based field flags (`--script-file`, `--mobileconfig-file`) on `create`/`update`/`apply` instead — they give you full control over all body fields (category, scope, priority, etc.) rather than the hard-coded upload behaviour.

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

> **`pro computers settings`, `pro computers set-auto-admin-password` and `pro mobile-devices settings` are refused on a gateway profile** — see the table under [Device Actions](#device-actions). They need an instance (`oauth2` or `token`) profile.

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

Classic resources support standard actions (`list`, `get`, `create`, `update`, `delete`) with `--name` for name-based lookups, and `apply` for name-based upsert where available. Some read-only resources support only a subset of these — e.g. `classic-accounts` is `list`-only, while `classic-computer-history` and `classic-mobile-history` are `get`-only. A few Classic endpoints whose shape can't be generated are hand-written and take flags instead of a subcommand — `classic-computer-app-usage` (see [above](#application-usage-classic-api--v1250)) carries its date range in the URL path, so it has no `list`/`get` pair at all.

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

## LDAP Servers (Classic API) — v1.21.0+

`classic-ldap-servers` manages on-prem LDAP server connections (connection settings + attribute mappings) via the Classic API. This is the only way to create, update, or delete an LDAP server from the CLI — the modern `classic-ldaps get` command is a read-only mappings view and has no create/update/delete.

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

Prestage resources (`computer-prestages`, `mobile-device-prestages`) use optimistic locking via a `versionLock` field in their JSON body. The CLI handles this automatically — when you run `update` or `apply` on a prestage, the CLI fetches the current version lock from the server and injects it into your request before sending. You never need to manage `versionLock` values manually.

- **Update:** The CLI GETs the current resource, extracts all `versionLock` fields (including nested ones in `locationInformation`, `purchasingInformation`, `accountSettings`), and injects them into your request body before sending the PUT.
- **Apply (create):** Version locks are automatically set to `0` for new resources.
- **Apply (replace):** Same GET-then-inject pattern as update.
- **Scope operations:** `create-scope`, `update-scope`, and `delete-multiple` on prestage scopes also fetch and inject the current version lock.

This means you can safely export a prestage, edit it, and pipe it back to `update` or `apply` — the stale `versionLock` in your export is automatically replaced with the current server value.

If a genuine concurrent modification occurs between the CLI's GET and PUT, the server returns an HTTP 409 Conflict error.

## Auth Token

Print a valid Jamf Pro access token. The token is automatically refreshed if expired. Useful for debugging API calls with `curl` or feeding a token into another tool without managing the OAuth2 flow yourself.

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

## Gateway Profiles — Refused Commands

On a platform gateway profile (`auth-method: platform`), **75 `pro` command entries are refused before a request is sent**, with exit code **8** (`Refused by policy`). They are outside the gateway's published Jamf Pro or Classic API. Several of them still answer today — that is transitional, and being refused now is cheaper than the eventual bare `403 BAD_PERMISSIONS` with nothing saying a withdrawal caused it.

Ask the binary in hand rather than trusting a list in a wiki page:

```bash
jamf-cli commands -o json \
  | jq -r '.[] | select(.gateway=="unserved") | .command + "\t" + .gatewayBasis'
```

A refused row carries `gateway` (`"unserved"`), `gatewayBasis` (why it is refused — every current entry is `unpublished`, meaning the published spec does not declare it) and `gatewayDetail` (the spec version that omits it).

Verified on a live gateway profile: `pro api-roles list` exits **8**; `pro static-computer-groups list` exits 8 and prints the successor sentence; `pro mobile-devices lock 1 --yes` exits 8 with the method-specific detail *"The gateway's Jamf Pro API 11.31.0 declares GET on this path but not POST."*

Where a working replacement exists, the command's own `--help` and the runtime refusal name it:

```
$ jamf-cli pro static-computer-groups list --help
Through the Jamf Platform gateway: outside the published API and refused. Not declared by
the gateway's Jamf Pro API 11.31.0. ... Use `jamf-cli pro computer-groups-static-groups`
instead — the same resource on the v3 endpoint the gateway publishes.
```

The families affected:

| Refused | Notes |
|---------|-------|
| `pro mobile-devices` — 16 MDM actions | See the table under [Device Actions](#device-actions) |
| `pro computers` — 8 MDM actions | Same table; `erase`, `remove-mdm` and `flush-commands` still work |
| `pro mdm-commands commands` | The generic command-issuing endpoint |
| `pro api-roles`, `pro api-integrations`, `pro api-roles-privileges` | API role and integration management; use Jamf Pro's own UI or an instance profile |
| `pro authentications`, `pro oauth-token-sessions` | The instance's own `/v1/auth` and session endpoints. `pro auth token` and `platform auth token` are hand-written and still work — use those to print a token. |
| `pro static-computer-groups` | Use `pro computer-groups-static-groups` |
| `pro classic-computer-configs` | Dead resource; the instance 404s it too |
| `pro classic-patch-titles` (5), `pro classic-patch-reports`, `pro classic-patch-policies list` | Withdrawn from the gateway's Classic API; `classic-patch-policies get` still works |
| `pro policy-properties` | The `GET` still answers on the wire, but the gateway spec withdrew it |
| `pro systems initialize` / `platform-initialize` | Bootstraps an on-prem Jamf Pro from an activation code; not applicable to a cloud tenant |
| `pro environment-type get`, `pro database-connections initialize-database-connection`, `pro mac-os-managed-software-updates list` | |

**The remedy is a second profile.** Keep the gateway profile for Platform API work and add an `oauth2` profile pointed at the Jamf Pro instance for the refused commands:

```bash
jamf-cli -p my-instance pro computers lock --serial C02X1234 --yes --confirm-destructive
```

`JAMF_CLI_ALLOW_UNPUBLISHED=1` downgrades an *unpublished* refusal to a stderr warning and sends the request anyway. It is a stopgap for one job, not a mode to settle into — the warning it substitutes cannot be silenced by `--quiet` or `--no-hints`, and the route it depends on is going away. It has no effect on a refusal whose basis is `probe`, because there is no route to reach.

The reverse direction is refused the same way: a Platform-only command on an instance profile exits **8**, naming the profile, its resolved auth method and `platform setup`.

Full detail, including the base URL change and the three scope levels, is in [[Platform API GA Migration]].

### What a 403 tells you

A `403` now names the permission it wanted **in the vocabulary of the API that answered**:

- **An instance request** (`oauth2` / `token` profile) names Jamf Pro API-role privileges, as Jamf Pro's own picker spells them — `Read Categories`.
- **A gateway request** names Jamf Account capability permissions, plus the section and permission name Jamf Account's Platform API integration picker shows — `categories:read` renders as *Organizational context > Categories: Read*. That matters because an integration can only be created in Jamf Account, whose picker is searched by name and shows a slug nowhere.

The two are not interchangeable and neither is derivable from the other, so `commands -o json` carries both: `privileges` (Jamf Pro API-role names), `gatewayPrivileges` (capability slugs), `gatewayPermissions` (those rendered as the picker's words), and `api` naming the serving API.

```bash
# What does this command need, and from which API?
jamf-cli commands -o json \
  | jq '.[] | select(.command=="pro categories list")
        | {api, privileges, gatewayPrivileges, gatewayPermissions}'
```

## Diagnostic Command

`doctor` diagnoses local config, credentials, and server reachability without requiring auth — which makes it most useful when auth is broken.

```bash
# Diagnose the active profile
jamf-cli doctor

# Diagnose a specific profile by name
jamf-cli doctor my-profile

# Machine-readable output
jamf-cli doctor -o json
```

Output sections:
- **CONFIG** — path to the config file and whether it exists
- **ACTIVE PROFILE** — name, URL, auth method, and credential references (secrets shown as `abcd••••` fingerprints only). Flags any credential shadowed by an environment variable at runtime.
- **ENVIRONMENT** — all credential-related env vars and their state
- **CONNECTIVITY** — unauthenticated HEAD probe of the profile URL with HTTP status and latency

No auth is performed; the connectivity probe is a bare HEAD request to test DNS/TLS reachability.

## Utility Commands

```bash
jamf-cli config list --status              # List profiles with health check
jamf-cli config show                       # Show resolved configuration
jamf-cli pro setup                         # Bootstrap OAuth2 credentials
jamf-cli platform setup                    # Configure platform gateway profile
jamf-cli completion install                # Install shell completions
jamf-cli version                           # Print version info
jamf-cli version -v                        # Include spec provenance (file + SHA256 for each generated command source)
jamf-cli version -o json                   # Structured version report
```

`version` reports the CLI version, build commit/date, and (v1.18.0+) the **Jamf Pro spec version** the commands were generated against (`specProVersion`, e.g. `11.28.0`). With `-v` it also prints spec provenance — the source file and SHA256 hash for each generated command group (`pro`, `proClassic`, `platform`) — useful for diagnosing why a command 404s against an older instance. Pass `-o json` or `-o yaml` for a structured, machine-readable report.

### Tenant version compatibility check (v1.18.0+)

On the first authenticated command against a profile, the CLI probes the tenant's Jamf Pro version endpoint (`/api/v1/jamf-pro-version`) and compares it against the spec version the binary was built from. If the tenant is running an **older** Jamf Pro than the spec version, it prints a one-line warning to **stderr**:

```
warning: tenant is on Jamf Pro 11.20.0; this CLI was built against 11.28.0 — some commands may not be available
```

The result is cached for 24 hours per profile (`~/.config/jamf-cli/.version-cache.json`), so the probe costs at most one extra request per profile per day. The check is a non-blocking warning — commands still run — and it never affects stdout. Skip it entirely with `--no-version-check` or `JAMF_NO_VERSION_CHECK=1` (useful in CI/CD or against tenants that don't expose the version endpoint).

> **The mirror case (v1.26.0+):** this warns when the *tenant* is behind the CLI. For the opposite — the CLI itself being behind its latest release — see [[Configuration & Profiles#Release Update Notice (v1.26.0+)]], which follows the same conventions (stderr only, 24-hour cache, three opt-outs, never in CI).
