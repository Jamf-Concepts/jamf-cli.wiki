# CLI Patterns

Shared patterns that work across all products: Jamf Pro, Jamf Protect, and the Platform API. This page explains them once; product-specific pages link back rather than re-explaining.

## Command Structure

```
jamf-cli <product> <resource> <action> [flags]
```

Products: `pro` (Jamf Pro + Platform API), `protect` (Jamf Protect), `school` (Jamf School).

Most resources support standard CRUD actions: `list`, `get`, `create`, `update`, `delete`, and `apply` (name-based upsert). Some have additional resource-specific actions.

**Singleton resources** (settings-style objects with a single instance, no `{id}` in the API path) only expose `get` and `update`. Examples: `cache`, `client-check-in`, `self-service-settings`, `reenrollment`. These resources do not have `list`, `apply`, or `--name` lookup.

## Command Discovery

The `commands` subcommand outputs the full command catalog in any format. No auth required.

```bash
# Machine-readable catalog for scripts and AI agents
jamf-cli commands -o json

# Human-readable table
jamf-cli commands -o table

# Include aliases and flags columns
jamf-cli commands -o table --wide
```

Example JSON output:
```json
[
  {
    "aliases": "comp",
    "command": "computers list",
    "description": "Return a list of Computers",
    "flags": "--all, --limit, --page, --page-size, --sort"
  }
]
```

For detailed usage of any command, append `--help`:

```bash
jamf-cli pro computers --help           # See all computer actions
jamf-cli pro computers list --help      # See flags for computer list
jamf-cli protect plans --help           # See all plan actions
```

### Required privileges and destructive markers (v1.22.0+)

Generated Pro and Platform commands carry two extra catalog fields, sourced from the OpenAPI spec:

- `"destructive": true`: the command mutates or erases state and requires `--yes`.
- `"privileges": [...]`: the Jamf API privileges the account needs (from the spec's `x-required-privileges`). Omitted when the operation declares none. Classic, Protect, and School commands don't carry privilege data.

```json
{
  "command": "user-accounts delete",
  "destructive": true,
  "privileges": ["Delete Accounts"]
}
```

On an HTTP 403, the CLI appends the same privilege names to the error hint, e.g. `the authenticated account lacks the required API privileges; check its API role. Required privilege(s): Delete Accounts`. See [[Error Handling & Exit Codes]].

Four more fields describe how a command is served, and whether it can be:

| Field | Contents |
|---|---|
| `api` | Which API serves it: `pro`, `pro-classic`, `platform-gateway`, or `radar` (Jamf Security Cloud's Radar API). It matters most under `security`, where the last two sit side by side and take **different credentials** |
| `gateway` | `unserved` when the Jamf Platform gateway's published API does not carry this Pro or Classic endpoint; a gateway profile refuses it before sending. Accompanied by `gatewayBasis` (`unpublished` / `probe`) and `gatewayDetail` |
| `gatewayPrivileges` | The Jamf Account capability permissions the gateway requires for a Pro or Classic endpoint. This is a different vocabulary from `privileges`, not a translation of it |
| `gatewayPermissions` | The same requirement in the words Jamf Account's picker prints, e.g. `Inventory > Device groups: Read (device-groups:read)` |

All four fields are positive-only: an absent field means "nothing recorded", never "known not to apply". So an absent `gateway` is not a promise the endpoint is served, and an absent `gatewayPrivileges` is not a claim that no permission is needed.

```bash
# Which commands will a gateway profile refuse?
jamf-cli commands -o json | jq -r '.[] | select(.gateway=="unserved") | .command'

# Which Security Cloud commands need the Radar credentials rather than the gateway?
jamf-cli commands -o json | jq -r '.[] | select(.api=="radar") | .command'
```

### Agent operating guide (v1.22.0+)

`jamf-cli agent-context` prints a static markdown operating guide for AI agents driving the CLI: auth, global output/agent flags, exit codes, the destructive-command gate, and the `mcp serve` tools. It takes no flags, needs no profile or auth, and always prints markdown regardless of `-o`.

```bash
jamf-cli agent-context
```

## Pagination

List commands that return paginated results support these flags:

| Flag | Description |
|------|-------------|
| `--all` | Fetch all pages |
| `--limit` | Maximum number of results to return |
| `--page` | Page number (0-indexed) |
| `--page-size` | Results per page |
| `--sort` | Sort field and direction (e.g., `name:asc`) |

### Auto-pagination

When `--all` is set and `--page` is not, the CLI fetches all pages in sequence (100 items per page) and merges the results into a single output.

```bash
# Get ALL computers (auto-paginates through every page)
jamf-cli pro computers list --all -o json

# Get first 50 results
jamf-cli pro computers list --page-size 50

# Get page 2 with 25 results per page
jamf-cli pro computers list --page 2 --page-size 25
```

> **Since v1.19.0:** auto-pagination is no longer limited to `list` commands. Any paginated GET accepts `--all` / `--limit` and pages through every result instead of capping at the first 100. That covers the report and action endpoints returning the same `{totalCount, results}` collection: `patch-report`, patch-policy logs, site objects, VPP location content, and smart-group membership.

### Pagination progress (v1.22.0+)

`--all` reports progress on stderr while it pages, instead of a plain per-request spinner:

- **Interactive** (stderr is a TTY): an in-place counter, `Fetched 1200 / 4500` (or `Fetched 1200` if the API doesn't report a total).
- **Non-interactive** (piped, redirected, or `--no-color`): one NDJSON line per page on stderr: `{"event":"page_fetch","fetched":1200,"total":4500}`.
- **`--quiet`**: suppressed entirely.

This affects stderr progress reporting only; stdout output is unchanged either way.

## Field Extraction

The `--field` global flag extracts a single named field from each object in the JSON response, printing one value per line. This replaces common `jq` one-liners for simple field access.

```bash
# List all building names (one per line)
jamf-cli pro buildings list --field name

# Extract IDs for piping
jamf-cli pro categories list --field id | while read id; do
  jamf-cli pro categories get "$id" -o yaml
done

# Works with Classic API too
jamf-cli pro classic-policies list --field name
```

## Scaffold Templates

Commands that accept a request body (`create`, `update`, `apply`) support `--scaffold` to print a JSON template showing all writable fields with type-appropriate defaults and example values where available.

```bash
# Show the JSON template for creating a building
jamf-cli pro buildings create --scaffold

# apply also supports --scaffold
jamf-cli pro buildings apply --scaffold

# Pipe scaffold into an editor, fill in values, then create/apply
jamf-cli pro buildings create --scaffold > building.json
# ... edit building.json ...
cat building.json | jamf-cli pro buildings apply --yes

# Output the scaffold as YAML instead of JSON
jamf-cli pro buildings create --scaffold -o yaml

# Protect commands also support --scaffold
jamf-cli protect plans apply --scaffold
jamf-cli protect analytics apply --scaffold
```

The scaffold excludes read-only fields (like `id`), nested ones as well as top-level. Write-only fields are kept, since a request body needs them. Fields with example values in the API spec use those examples; others use type-appropriate defaults (`""` for strings, `0` for numbers, `false` for booleans, `{}` for objects). An **array whose element is an object shows one specimen element**, so you can see the shape instead of an uninformative `[]`; an array of plain scalars stays empty.

All four generators (modern Pro, Classic, Platform, Security Cloud) render scaffolds through one shared walker, so these rules are identical everywhere.

### Classic API scaffolds

Classic `create`, `update`, and `apply` also take `--scaffold`, printing an **XML** template. 111 of the 117 Classic write commands carry it. The shape comes from a committed schema artifact derived from the published Classic API documentation, which also supplies the required/optional and enum lists in `--help`.

```bash
jamf-cli pro classic-policies create --scaffold
jamf-cli pro classic-printers update --scaffold
```

The two unbound resources are `classic-computer-configs` (dead) and `classic-patch-titles` (its reads were withdrawn from the published Classic API).

### A scaffold is a template to edit, not a body to send

For most resources a scaffold needs values filled in. For some it cannot be sent unedited **at all**, because a rendered specimen value is guaranteed invalid rather than incomplete. A Classic policy is the sharpest case:

- `general.category.id`'s spec example is `0`, which answers `409 No match found for category 0`.
- The `scope` and `account_maintenance` specimen references point at objects that do not exist on your instance, and answer `500`.

Showing one specimen per optional section is the shared scaffold rule, so delete the sections you do not need. The generated help says so.

### Enum values in `--help`

Where the spec constrains a request field to a fixed set, `--help` lists it under **"Allowed values:"**, one line per dot-path field:

```
Allowed values:
  ipsec.keyExchange: ikev1, ikev2
  selectedOsVersions[].osType: MAC_OS, IOS, VISION_OS
```

A `[]` suffix on the path means the constraint is on each array **element**, not on the array. `--scaffold` cannot show this, since it renders an enum as `""`, so read both: the scaffold for the shape, the help for the legal values.

## Apply (Upsert)

Resources that support both `create` and `update` have an `apply` command that performs a name-based upsert. It reads input, extracts the name (or `displayName`), checks whether a matching resource already exists, then creates or replaces it. Singleton resources do not have `apply`: there is only ever one instance, so upsert by name makes no sense.

`apply` is also generated for resources that only expose `create` + `patch` (no full `update` / PUT). In that case the replace branch issues `PATCH` with `application/merge-patch+json` instead of `PUT`, so an idempotent upsert still works; field omissions leave those fields unchanged instead of clearing them. Added in v1.12.0 for `vpp-locations`, `computers-inventory`, `mobile-device-groups-static-groups`, and `patch-software-title-configurations`.

> **Since v1.27.0:** `apply` and `--name` are only generated when the resource's **collection endpoint answers a GET**, since that lookup is how both find an existing record. Resources whose modern API is POST-collection + GET-`{id}` only lost `apply`: `adcs-settings`, `cloud-azures`, `cloud-ldaps`, `digi-cert-settings`, `dock-items`, `team-viewer-remote-administrations`, `venafis`. Those plus `certificate-authorities`, `classic-ldaps`, `computer-groups`, `computer-inventory-collection-settings`, `device-compliance-informations`, `icons`, `managed-software-updates`, `mdm-renewals`, and `user-preferences` also lost `--name`. Nothing became less capable: those flags could never resolve and always failed. Target these by `<id>` and use `create` / `update` / `patch` directly.

Modern API `apply` (and `create`/`update`) commands accept both **JSON and YAML** input; the CLI tries JSON first, then falls back to YAML parsing.

```bash
# Create or update a building by name (from stdin — JSON or YAML)
echo '{"name":"HQ","streetAddress1":"1 Apple Park Way"}' | jamf-cli pro buildings apply
echo 'name: HQ\nstreetAddress1: "1 Apple Park Way"' | jamf-cli pro buildings apply

# From a file (JSON or YAML)
jamf-cli pro buildings apply --from-file building.json
jamf-cli pro buildings apply --from-file building.yaml

# Skip replacement confirmation
jamf-cli pro buildings apply --from-file building.json --yes

# Preview what would happen
jamf-cli pro buildings apply --from-file building.json --dry-run
# → [dry-run] Would create building "HQ"
# → [dry-run] Would replace building "HQ" (id: 42)

# Print a JSON scaffold template (also works on apply)
jamf-cli pro buildings apply --scaffold
```

### Classic API apply

Classic API resources accept XML input. The CLI extracts the name from the XML body, from either a top-level `<name>` or a nested `<general><name>`.

```bash
# Apply a policy from XML
cat policy.xml | jamf-cli pro classic-policies apply --yes

# Apply a printer from a file
jamf-cli pro classic-printers apply --from-file printer.xml
```

### Apply flags

| Flag | Description |
|------|-------------|
| `--from-file` | Path to input file (JSON/YAML for modern API, XML for classic API). Omit it and the body is read from stdin. The one flag name across every product — Platform and Security Cloud spelled it `--file` until this was unified, and that spelling is gone, not deprecated. `--file` still means an *upload* payload on the commands that send one (`pro packages upload`, `protect analytics import`), which is a different thing and cannot be piped. |
| `--scaffold` | Print a JSON template of the input format (no auth required, skips apply logic) |
| `--yes` | Skip replacement confirmation (still prompts for collision resolution) |
| `-n`, `--dry-run` | Resolve existence and preview, but don't create or replace |

### Collision detection

When multiple resources share the same name, `apply` detects the collision:

- **Interactive mode**: prompts you to pick which resource (by ID) to replace
- **`--no-input` mode**: fails with an error listing all matching IDs

The `--yes` flag skips the replacement confirmation and not collision resolution. A collision always requires an explicit choice.

### Round-trip: get → modify → apply

```bash
# Export, modify, and re-apply
jamf-cli pro buildings get --name "HQ" -o json | jq '.city = "Cupertino"' | jamf-cli pro buildings apply --yes

# Clone a resource with a new name
jamf-cli pro departments get --name "Engineering" -o json | jq '.name = "Engineering - EMEA"' | jamf-cli pro departments apply
```

### Export/apply round-trip (Protect and Platform)

Every resource that supports `export` produces output you can pipe back into `apply`. Exported files use **names** for cross-resource references rather than IDs, which makes them portable across tenants.

```bash
# Round-trip: export from one tenant, import to another
jamf-cli protect plans export "Default Plan" \
  | jamf-cli protect plans apply --yes -p protect-staging

# Export to YAML, edit, re-import
jamf-cli protect analytics export "Suspicious Login" > rule.yaml
# ... edit rule.yaml ...
jamf-cli protect analytics apply --from-file rule.yaml --yes

# Blueprint round-trip (Platform commands take a positional <id>, so look up by --name)
jamf-cli pro blueprints export --name "macOS Standard" -o yaml > bp.yaml
jamf-cli pro blueprints apply --from-file bp.yaml --yes -p staging-platform
```

## Name Lookup on get / update / delete

The `--name` flag sits on the `get`, `update`, and `delete` commands themselves, for resources that support name-based lookup. There are no separate `get-by-name` or `delete-by-name` subcommands; name lookup lives on the parent commands.

```bash
# Get by name
jamf-cli pro buildings get --name "HQ"
jamf-cli pro computers get --name "Neil's MacBook"

# Update by name (targeted field changes with --set)
jamf-cli pro buildings update --name "HQ" --set name="HQ West"
# For a full-body update from a file, use apply (upsert):
jamf-cli pro buildings apply --from-file building.json

# Delete by name
jamf-cli pro buildings delete --name "HQ" --yes
jamf-cli pro buildings delete --name "HQ" --dry-run
# → [dry-run] Would delete building "HQ" (id: 42)
```

Per-resource lookup fields are also available where they make sense:

| Flag | Resources |
|------|-----------|
| `--name` | Resources whose collection endpoint answers a GET (see the v1.27.0 note under [Apply](#apply-upsert)) |
| `--serial` | `computers`, `mobile-devices` (on `get` and `patch`) |
| `--udid` | `computers`, `mobile-devices` (on `get` and `patch`) |

`--serial`/`--udid` resolve a target on `get` and `patch` only; `delete` looks up by `--name` (or `--group`).

```bash
# Get a computer by serial number
jamf-cli pro computers get --serial C02X1234

# Get a mobile device by UDID
jamf-cli pro mobile-devices get --udid "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"

# Delete a mobile device by name
jamf-cli pro mobile-devices delete --name "Lab iPad 12" --yes
```

Collision detection works the same as `apply`: when a `--name`, `--serial`, or `--udid` value matches more than one record, the CLI prompts you to pick one. Under `--no-input` (or a non-terminal stdin) the lookup fails with a `usage` exit code (2) rather than resolving to an arbitrary match.

> **Since v1.23.0:** the CLI surfaces duplicate computer serial numbers (e.g. after a logic-board swap) instead of picking one for you. When a serial-based lookup is ambiguous, re-run against a specific `<id>`, or run `jamf-cli pro report duplicate-serials` to list the colliding records.

Classic API resources also support `--name` on `get` and `delete`, resolving via URL-based name paths (e.g., `/JSSResource/policies/name/<value>`).

Protect and School commands use a positional `<name>` argument instead of `--name`:

```bash
jamf-cli protect plans get "Default Plan"
jamf-cli protect analytics delete "Old Rule" --yes
jamf-cli school devices get "MacBook-Pro"
jamf-cli school classes get "Math 101"
```

> **Platform API commands take a third shape.** `blueprints`, `compliance-benchmarks`, `platform-device-groups`, and the `school blueprints` equivalents take a positional **`<id>`** plus a `--name` flag; the Protect shape does *not* carry over. A name passed positionally is sent to the API as an ID and 404s, and passing both `<id>` and `--name` is rejected. Three shapes differ: `blueprints clone <source-name> <new-name>` and `compliance-benchmarks export <title>` / `clone <source-title> <new-title>` take names positionally; `platform-devices get` accepts either a UUID or a serial number positionally (auto-detected); `ddm-reports device` takes a device ID only, with no `--name` lookup.

## `--set` differs by command family

`--set key=value` exists across all four command families and does something different in each. Get this wrong and the request either fails or succeeds having thrown away what you did not name.

| Family | What `--set` does | Interaction with a file body |
|---|---|---|
| Modern Pro `update` | Fetches the record, merges your changes, drops read-only fields, writes the whole record back (fetch-merge-replace) | Alternative to piping a full body on stdin |
| Modern Pro `patch` | Builds a JSON Merge Patch body (RFC 7386); sends only what you name | Alternative to `--from-file` |
| Classic (`pro classic-*`) | **Builds the whole XML body from scratch** | **Mutually exclusive with `--from-file`** |
| Platform and Security Cloud | **Overlays onto the `--from-file` body** | Composes with `--from-file`; `--from-file` accepts JSON *or* YAML |

### Classic `--set` builds the body, and validates it

A Classic `PUT` is a **partial update**: a body of only `<name>` renames a network segment and leaves its address range, override flags and a group's whole `criteria` array intact. So `--set` alone is a valid update with no fetch-merge cycle to run first. That is why it builds the body rather than overlaying onto one, and why it refuses to be combined with `--from-file`: overlaying would mean parsing, merging and re-marshalling your XML, and a config-profile body carries a mobileconfig inside CDATA that a round trip through a generic XML map is liable to mangle.

```bash
# Rename a network segment, leaving every other field alone
jamf-cli pro classic-network-segments update 4 --set name="Guest WiFi"

# Build a whole object from flags
jamf-cli pro classic-ibeacons create --set name="Room 123 Beacon" --set major=1 --set minor=2
```

Classic `--set` is also the **only** `--set` that validates, and it refuses four things:

- an **unknown field**
- an **out-of-enum value**
- an **empty value for an enum field** (`--set general.frequency="$FREQ"` with `FREQ` unset)
- any **credential field**: a distribution point, SMTP server, LDAP server, directory binding, VPP account, JWT configuration or disk-encryption configuration password, token or key. Those belong in `--from-file`, which is why the two are mutually exclusive here. Credential fields are also kept out of shell completion.

That validation exists because **the Classic API hides these mistakes rather than reporting them**. Wire-checked: an unrecognised element answers `201` and the server drops it; an out-of-enum value answers `201` and reads back as the default (`frequency: "Twice per fortnight"` becomes `Once per computer`); an empty enum element answers `200` and does the same. So a caller who guesses gets a working object that does the wrong thing, with nothing in the response revealing it. `--help` renders the enum list, which is the part the wire will not teach you.

A non-enum field still accepts `key=` and still renders an empty element, because clearing a field is a legitimate edit.

### Platform and Security Cloud `--set` overlays

Here `--set` layers on top of a body, so the usual pattern is scaffold → edit → `--from-file`, with `--set` for the last-minute differences. Both accept **JSON or YAML** in `--from-file`.

```bash
jamf-cli security ztna-gateways create --from-file gateway.yaml --set datacenter=eu-west-1
jamf-cli security ztna-gateways patch <id> --set ipsec.esp.lifetimeInSec=14400
```

The body can also arrive on **stdin**, with `--from-file` left off, which is what makes scaffold → edit → apply a pipeline rather than a detour through a temp file:

```bash
jamf-cli security ztna-gateways apply --scaffold | vipe | jamf-cli security ztna-gateways apply --yes
```

An **empty** pipe is not a body — a CI runner hands every process a stdin that is not a terminal and carries nothing, so that case is read as "no body given", exactly as if nothing were piped at all. A named `--from-file` that is empty *is* an error, because a file you named and a file you did not are different instructions.

Two limits. `--set` builds an object, so it cannot express a request body that is a **top-level array** (the two DNS whole-list replaces); use `--from-file` there. And it never puts a secret on a command line: `--set deviceSyncAuth.clientSecret=…` would land in shell history and `ps`, so pass credentials in `--from-file`.

## Update with `--set` (fetch-merge-replace)

`update --set key=value` lets you change individual fields on resources whose API only exposes a full-record PUT (no PATCH). The CLI fetches the current record, merges your `--set` changes in, drops read-only fields, and writes the whole record back; omitted fields keep their current values. So you get targeted, single-field edits even on resources that don't support `patch`.

```bash
# Change one field on a PUT-only resource (fetch-merge-replace)
jamf-cli pro buildings update 1 --set name="HQ West"

# Multiple fields at once
jamf-cli pro buildings update --name "HQ" --set city="London" --set zipPostalCode="EC1A 1BB"

# Without --set, pipe a full JSON document to stdin to replace the record entirely
echo '{"name":"HQ West"}' | jamf-cli pro buildings update 1
```

Tab-completion for `--set` lists the mergeable field paths for each resource.

> **Since v1.23.0:** `update --set` performs the fetch-merge-put for PUT endpoints. For resources that expose a PATCH endpoint, prefer `patch` (below), which sends only the changed fields rather than the whole record.

### Typed `--set` values (v1.25.1+)

The CLI parses `--set` values against the field's declared type in the API schema rather than guessing from the text. **Array and object fields take a JSON value**, and the CLI verifies the kind before sending:

```bash
# Array field — pass real JSON, quoted so the shell leaves it alone
jamf-cli pro api-roles update --name "Read Only" --set privileges='["Read Computers","Read Policies"]'
jamf-cli pro computer-prestages update 3 --set customPackageIds='["295","301"]'

# Object field
jamf-cli pro computer-prestages update 3 --set locationInformation='{"realname":"Lab","room":"2.04"}'

# Nested scalars still use dot-notation
jamf-cli pro computer-prestages update 3 --set accountSettings.adminUsername=labadmin
```

Before v1.25.1, the CLI coerced a non-scalar value to a string: `customPackageIds=["295"]` shipped the literal text `"[\"295\"]"` instead of an array, with no error. Now:

- **array / object**: JSON-decoded and kind-checked; a mismatch is rejected with a hint instead of being sent
- **integer / number / boolean**: coerced, and non-parseable input is rejected
- **string**: kept as literal text, so numeric-looking string IDs (`enrollmentSiteId=-1`) are no longer sent as numbers
- **`null`**: still clears the field
- **dot-notation into an array or scalar parent**: rejected rather than building a bogus nested object

The `--help` for `update` and `patch` lists the settable fields with their types, and calls out the array/object ones under *"Array and object fields accept a JSON value"*. This applies to both `update --set` (fetch-merge-PUT) and `patch --set` (merge-patch).

### Write-only field warnings (v1.25.0+)

Because `update --set` is a fetch-merge-**replace**, fields the server never returns from a GET (passwords and secrets) cannot be merged back in, so a plain `--set` on such a resource blanks them. The CLI warns for **every** write-only field on the endpoint, nested ones included, and gives you the incantation that preserves it:

```
warning: computer-prestage field "accountSettings.adminPassword" is write-only: the server never returns it,
so this update will blank any existing value. Pass --set accountSettings.adminPassword=<value> to preserve it.
```

Coverage includes prestage `adminPassword` / `recoveryLockPassword`, distribution point passwords, and SMTP, GSX, SSO, LDAP, and local user-account secrets. Earlier releases warned only when a field was both top-level *and* required, so nested credentials were blanked with no warning. Prefer `patch` where the resource offers it: a merge-patch never touches fields you didn't send.

## Patch (JSON Merge Patch)

Resources whose API exposes a PATCH endpoint get a `patch` subcommand that uses JSON Merge Patch semantics (RFC 7386): specify only the fields you want to change, omit everything else. To clear a field, set it to `null`. Resources without a PATCH endpoint (e.g. `buildings`, `scripts`) don't get `patch`; use `update` or `apply` instead.

```bash
# Update a single field by ID
jamf-cli pro computers patch 101 --set general.assetTag=CORP-101

# Update multiple fields at once
jamf-cli pro computers patch 101 --set general.managed=true --set general.assetTag=CORP-101

# Patch from a JSON file (pure merge-patch body)
jamf-cli pro computers patch 101 --from-file changes.json

# Preview patchable fields for a resource
jamf-cli pro computers patch --scaffold

# Look up by name instead of ID (no ID argument needed)
jamf-cli pro computers patch --name "Neil's MacBook" --set general.assetTag=CORP-101

# Per-resource lookup fields — computers and mobile devices also accept --serial and --udid
jamf-cli pro computers patch --serial C02X1234 --set general.managed=false
jamf-cli pro mobile-devices patch --serial F4K3SER1AL --set general.assetTag=ASSET-001
```

### How JSON Merge Patch works

The API changes only the keys you send and leaves every other field unchanged. Sending `null` for a key clears that field.

```bash
# Only changes the asset tag — all other fields remain
echo '{"general":{"assetTag":"CORP-9"}}' | jamf-cli pro computers patch 101

# Clear the asset tag field
jamf-cli pro computers patch 101 --set general.assetTag=null
```

### Patch flags

| Flag | Description |
|------|-------------|
| `--set key=value` | Set a field using dot-notation (repeatable). Scalars are coerced to the schema's type; array and object fields take a JSON value (v1.25.1+) |
| `--from-file` | Path to a JSON merge-patch file |
| `--scaffold` | Print a template showing all patchable fields |
| `--name` | Look up resource by name (instead of positional ID) |
| `--serial` | Look up by serial number (computers and mobile devices) |
| `--udid` | Look up by UDID (computers and mobile devices) |

Shell completion for `--set` is built in: tab-complete to see the available dot-notation field paths for each resource.

## File-Based Fields (v1.11.0+)

For resources that carry a file payload in a single body field (scripts, config profiles, VPP tokens, DEP tokens, AppConfig), the CLI exposes dedicated file flags on `create`, `update`, `apply`, and the relevant upload operations. You supply the resource metadata (name, category, scope) in the JSON or XML body; the file flag populates one field, and the CLI handles encoding, companion fields, and name fallback.

| Flag | Resources |
|------|-----------|
| `--script-file` | `scripts`, `computer-extension-attributes` (SCRIPT inputType) |
| `--token-file` | `vpp-locations`, `device-enrollment-instances` |
| `--mobileconfig-file` | `classic-macos-config-profiles`, `classic-mobile-config-profiles` |
| `--appconfig-file` | `classic-mac-apps`, `classic-mobile-apps` |

```bash
# Metadata + payload together — both flag-driven
echo '{"name":"Deploy Agent","priority":"BEFORE"}' \
  | jamf-cli pro scripts apply --script-file /path/to/deploy.sh --yes

# AppConfig update leaves scope, category, and all other app fields untouched
jamf-cli pro classic-mac-apps apply \
  --name "Slack" \
  --appconfig-file /path/to/slack-appconfig.plist \
  --yes

# DEP token: apply handles both the initial upload and token rotation
jamf-cli pro device-enrollment-instances apply \
  --name "ACME Production" \
  --token-file /path/to/server_token.p7m --yes
```

> **Changed in v1.12.0:** `device-enrollment-instances` now has the standard `apply` subcommand (plus `create` / `update`) that composes the token-upload endpoints internally. Use `apply` to create or rotate DEP tokens. The old `upload-token` / `upload-token-by-id` subcommands and the `--rename` flag are gone.
>
> **Fixed in v1.11.1:** `patch` now honours file-field flags (`--token-file`, `--script-file`, etc.). Earlier releases registered the flags and dropped the payload, so the gateway rejected the request with `415 Unsupported Media Type`. Only `vpp-locations patch` was affected, and the fix covers any future resource combining `FileFields` with a PATCH endpoint.

See [[Jamf Pro Commands#File Uploads]] for the full reference, including the separate `upload` subcommands used by `packages`, `icons`, `inventory-preloads`, and other resources that have a dedicated upload endpoint.

## Dry-Run Mode

Use `--dry-run` / `-n` to preview what a mutating command would do without executing it. Read operations (`list`, `get`) pass through; the CLI intercepts write operations (`create`, `update`, `delete`).

```bash
$ echo '{"name":"Test Category","priority":1}' | jamf-cli pro categories create --dry-run
[dry-run] POST /v1/categories
[dry-run] Request body:
{"name":"Test Category","priority":1}
{}
```

- `[dry-run]` lines go to stderr
- `{}` is the synthetic response on stdout (always empty JSON object)
- Useful for verifying request payloads before executing

### Platform and Security Cloud

`-n` is honoured per product rather than centrally, because the Platform SDK client and the Security Cloud client assert an exact success status per operation and a synthetic response invented in the HTTP layer would have to guess 200 vs 201 vs 204. So every generated Platform and Security Cloud write reports its own preview (method, resolved path and body, on **stderr**) and returns without sending anything:

```bash
$ jamf-cli -p my-platform pro blueprints delete <id> -n --yes
[dry-run] DELETE /blueprints/v1/blueprints/<id>
```

Name→ID resolution still runs **ahead** of the preview, so `-n --name "macOS Standard"` reports the resolved path rather than the name you typed. A validation that would make the request unbuildable also runs first, since there is nothing worth previewing about a request that cannot be built.

> **The preview comes before the confirmation prompt.** It used to be the other way round, which broke `-n` for the commands it matters most on: `--no-input -n <destructive command>` reported *"requires --yes when stdin is not a terminal"* and previewed nothing, so the working incantation became `-n --yes`. The day `-n` fell off that command line (or out of `JAMF_CLI_ARGS`), the delete executed with confirmation already suppressed. At a terminal the old order was worse still, prompting *"Continue? [y/N]"* and printing `[dry-run]` afterwards, which teaches an operator that confirming is harmless.

### Hand-written Platform commands are refused, not previewed

`blueprints apply` / `clone` / `deploy` / `import-profile` and friends orchestrate several SDK calls and have no per-command preview. Rather than write for real under a flag that promises otherwise, the CLI **refuses** a mutating request from one of these under `-n`: nothing is sent, the exit code is non-zero, and the message names the blocked request (`refused POST /blueprints/v1/… : --dry-run is set and this command has no preview mode. Re-run without -n to apply.`). Authenticating is exempt, since refusing the token exchange would make `-n` fail before it could report anything.

## Destructive Operations

Commands that modify or remove resources require confirmation by default. The `--yes` flag skips the confirmation prompt.

| Flag | Description |
|------|-------------|
| `--yes` | Skip confirmation prompts for destructive operations |

Since v1.22.0, destructive commands are also marked `"destructive": true` in the `jamf-cli commands -o json` catalog and in the MCP `list_commands` tool (see [[MCP Server]]), so a client can tell in advance that `--yes` will be required instead of discovering it through a runtime prompt or failure.

### Bulk delete (`--from-file` and `--group`)

All generated `delete` commands support bulk mode via two mutually exclusive flags:

| Flag | Description |
|------|-------------|
| `--from-file` | Path to a file listing IDs, names, or alternate identifiers to delete (one per line; blank lines and `#` comments ignored) |
| `--group` | Delete all members of a computer or mobile device group (available on `computers-inventory` and `mobile-devices`) |

Both flags support all standard lookup identifiers: numeric IDs, names, serial numbers, UDIDs, and MAC addresses. The CLI resolves non-numeric entries through the resource's name-lookup path and reports the ones it cannot find as errors.

`--dry-run` previews what would be deleted without executing. In `--no-input` mode, `--yes` is required or the command fails.

```bash
# Delete computers from a file of serial numbers (one per line)
jamf-cli pro computers-inventory delete --from-file decommissioned.txt --yes

# Delete scripts by name from a file
jamf-cli pro scripts delete --from-file old-scripts.txt --yes

# Preview without deleting
jamf-cli pro buildings delete --from-file buildings.txt --dry-run

# Delete all members of a computer group (computers-inventory only)
jamf-cli pro computers-inventory delete --group "Decommissioned Macs" --yes

# Delete all members of a mobile device group
jamf-cli pro mobile-devices delete --group "Retired iPads" --yes
```

The file accepts IDs, names, and alternate identifiers:

```text
# Computers to decommission
C02X1234
C02Y5678
42
Neil's MacBook
```

`--from-file` and `--group` are mutually exclusive, and both are mutually exclusive with `--name`, `--serial`, and `--udid`.

### Destructive cooldown

The CLI enforces a configurable delay between consecutive destructive operations on the same profile. When a script deletes resources in a tight loop, the cooldown gives you a window to interrupt it.

- **Default:** 10 seconds between destructive operations
- **Configurable:** Set `destructive-cooldown` per profile in config (see [[Configuration & Profiles#Destructive Cooldown]])
- **CI/CD safe:** Skipped when `--no-input` is set or when using environment variable auth

When the cooldown is active, you'll see: `Cooldown: waiting 3.456s before destructive operation...`

### Destructive actions

These actions count as destructive: `delete`, `delete-multiple`, `erase`, `lock`, `wipe`, `remove`, `restart`, `shutdown`.

### `--no-input` behavior

When `--no-input` is set (e.g., in CI/CD), destructive operations **fail with an error** unless `--yes` is also passed. This prevents accidental data loss in automated pipelines.

```bash
# Interactive: prompts for confirmation
jamf-cli pro scripts delete 42

# Non-interactive: skips confirmation
jamf-cli pro scripts delete 42 --yes

# CI/CD: --no-input without --yes = error
jamf-cli pro scripts delete 42 --no-input        # fails

# CI/CD: --no-input with --yes = runs
jamf-cli pro scripts delete 42 --no-input --yes   # works
```

## When a local flag shadows a global one

Cobra skips an inherited persistent flag whose name a command already uses locally, **and the shorthand goes with it**. So on a command with its own `--output`, the global `-o` / `--output` output-format flag is *absent* rather than overridden.

Two commands are affected, both taking `--output` as a **destination directory**:

```bash
jamf-cli pro backup --output ./backup
jamf-cli protect backup --output ./backup
```

On these, `-o json` fails with `unknown shorthand flag: 'o' in -o` and exits 2. That matters most in CI, because `JAMF_CLI_ARGS='-o json'` is a documented way to set a default and the CLI prepends it to *every* invocation (see [[CI/CD & Scripting#JAMF_CLI_ARGS]]). Use `--format` (these commands' own JSON/YAML switch for the files they write) and drop `-o` from `JAMF_CLI_ARGS` for those steps.

Global flags a command inherits cleanly are honoured. Where one is only partly honoured, the command's `Long` says what it does not cover: `protect backup -n`, for example, still writes files (that is what `--output` asked for) and reports the stale documents it would have pruned as `[dry-run]`.

## Aliases

Each product has short aliases for its common commands. See the product-specific pages for the full alias tables:

- [[Jamf Pro Commands#Aliases]]
- [[Jamf Protect Commands#Aliases]]
- [[Platform API Commands#Aliases]]
- [[Jamf School Commands#Aliases]]
