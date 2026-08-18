# CLI Patterns

Shared patterns that work across all products — Jamf Pro, Jamf Protect, and the Platform API. These concepts are explained once here; product-specific pages link back rather than re-explaining.

## Command Structure

```
jamf-cli <product> <resource> <action> [flags]
```

Products: `pro` (Jamf Pro + Platform API), `protect` (Jamf Protect), `school` (Jamf School).

Most resources support standard CRUD actions: `list`, `get`, `create`, `update`, `delete`, and `apply` (name-based upsert). Some have additional resource-specific actions.

**Singleton resources** (settings-style objects with a single instance — no `{id}` in the API path) only expose `get` and `update`. Examples: `cache`, `client-check-in`, `self-service-settings`, `reenrollment`. These resources do not have `list`, `apply`, or `--name` lookup.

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

- `"destructive": true` — the command mutates or erases state and requires `--yes`.
- `"privileges": [...]` — the Jamf API privileges the account needs (from the spec's `x-required-privileges`). Omitted when the operation declares none. Classic, Protect, and School commands don't carry privilege data.

```json
{
  "command": "user-accounts delete",
  "destructive": true,
  "privileges": ["Delete Accounts"]
}
```

On an HTTP 403, the error hint is enriched with the same privilege names, e.g. `the authenticated account lacks the required API privileges; check its API role. Required privilege(s): Delete Accounts`. See [[Error Handling & Exit Codes]].

### Agent operating guide (v1.22.0+)

`jamf-cli agent-context` prints a static markdown operating guide for AI agents driving the CLI — auth, global output/agent flags, exit codes, the destructive-command gate, and the `mcp serve` tools. It takes no flags, needs no profile or auth, and always prints markdown regardless of `-o`.

```bash
jamf-cli agent-context
```

## Pagination

List commands that return paginated results support these flags:

| Flag | Description |
|------|-------------|
| `--all` | Fetch all pages automatically |
| `--limit` | Maximum number of results to return |
| `--page` | Page number (0-indexed) |
| `--page-size` | Results per page |
| `--sort` | Sort field and direction (e.g., `name:asc`) |

### Auto-pagination

When `--all` is set and `--page` is not manually specified, the CLI fetches all pages sequentially (100 items per page) and merges the results into a single output.

```bash
# Get ALL computers (auto-paginates through every page)
jamf-cli pro computers list --all -o json

# Get first 50 results
jamf-cli pro computers list --page-size 50

# Get page 2 with 25 results per page
jamf-cli pro computers list --page 2 --page-size 25
```

> **Since v1.19.0:** auto-pagination is no longer limited to `list` commands. Any paginated GET — report and action endpoints that return the same `{totalCount, results}` collection, such as `patch-report`, patch-policy logs, site objects, VPP location content, and smart-group membership — accepts `--all` / `--limit` and pages through every result instead of capping at the first 100.

### Pagination progress (v1.22.0+)

`--all` reports progress on stderr while it pages, instead of a plain per-request spinner:

- **Interactive** (stderr is a TTY): an in-place counter — `Fetched 1200 / 4500` (or `Fetched 1200` if the API doesn't report a total).
- **Non-interactive** (piped, redirected, or `--no-color`): one NDJSON line per page on stderr — `{"event":"page_fetch","fetched":1200,"total":4500}`.
- **`--quiet`**: suppressed entirely.

This only affects stderr progress reporting — stdout output is unchanged either way.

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

Read-only fields (like `id`) are automatically excluded. Fields with example values in the API spec use those examples; others use type-appropriate defaults (`""` for strings, `0` for numbers, `false` for booleans, `[]` for arrays, `{}` for objects).

## Apply (Upsert)

Resources that support both `create` and `update` have an `apply` command that performs a name-based upsert. It reads input, extracts the name (or `displayName`), checks if a matching resource already exists, and creates or replaces accordingly. Singleton resources do not have `apply` — there is only ever one instance, so upsert by name makes no sense.

`apply` is also generated for resources that only expose `create` + `patch` (no full `update` / PUT). In that case the replace branch issues `PATCH` with `application/merge-patch+json` instead of `PUT`, so an idempotent upsert still works — field omissions just leave those fields unchanged instead of clearing them. Added in v1.12.0 for `vpp-locations`, `computers-inventory`, `mobile-device-groups-static-groups`, and `patch-software-title-configurations`.

> **Since v1.27.0:** `apply` and `--name` are only generated when the resource's **collection endpoint answers a GET** — that lookup is how both find an existing record. Resources whose modern API is POST-collection + GET-`{id}` only lost `apply`: `adcs-settings`, `cloud-azures`, `cloud-ldaps`, `digi-cert-settings`, `dock-items`, `team-viewer-remote-administrations`, `venafis`. Those plus `certificate-authorities`, `classic-ldaps`, `computer-groups`, `computer-inventory-collection-settings`, `device-compliance-informations`, `icons`, `managed-software-updates`, `mdm-renewals`, and `user-preferences` also lost `--name`. Nothing became less capable — those flags could never resolve and always failed. Target these by `<id>` and use `create` / `update` / `patch` directly.

Modern API `apply` (and `create`/`update`) commands accept both **JSON and YAML** input — the CLI tries JSON first, then falls back to YAML parsing.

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

Classic API resources accept XML input. The name is extracted from the XML body automatically — both top-level `<name>` and nested `<general><name>` structures are supported.

```bash
# Apply a policy from XML
cat policy.xml | jamf-cli pro classic-policies apply --yes

# Apply a printer from a file
jamf-cli pro classic-printers apply --from-file printer.xml
```

### Apply flags

| Flag | Description |
|------|-------------|
| `--from-file` | Path to input file (JSON/YAML for modern API, XML for classic API) |
| `--scaffold` | Print a JSON template of the input format (no auth required, skips apply logic) |
| `--yes` | Skip replacement confirmation (still prompts for collision resolution) |
| `-n`, `--dry-run` | Resolve existence and preview, but don't create or replace |

### Collision detection

When multiple resources share the same name, `apply` detects the collision:

- **Interactive mode** — prompts you to pick which resource (by ID) to replace
- **`--no-input` mode** — fails with an error listing all matching IDs

The `--yes` flag only skips the replacement confirmation, not collision resolution. Collisions always require explicit choice.

### Round-trip: get → modify → apply

```bash
# Export, modify, and re-apply
jamf-cli pro buildings get --name "HQ" -o json | jq '.city = "Cupertino"' | jamf-cli pro buildings apply --yes

# Clone a resource with a new name
jamf-cli pro departments get --name "Engineering" -o json | jq '.name = "Engineering - EMEA"' | jamf-cli pro departments apply
```

### Export/apply round-trip (Protect and Platform)

Every resource that supports `export` produces output that can be piped directly back into `apply`. Exported files use **names** for cross-resource references (not IDs), making them portable across tenants.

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

The `--name` flag is available directly on `get`, `update`, and `delete` commands for resources that support name-based lookup. There are no separate `get-by-name` or `delete-by-name` subcommands — name lookup is built into the parent commands.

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

Collision detection works the same as `apply` — if a `--name`, `--serial`, or `--udid` value matches more than one record, you're prompted to pick one interactively. Under `--no-input` (or a non-terminal stdin) the lookup fails fast with a `usage` exit code (2) rather than silently resolving to an arbitrary match.

> **Since v1.23.0:** duplicate computer serial numbers (e.g. after a logic-board swap) are surfaced instead of silently resolved. When a serial-based lookup is ambiguous, re-run against a specific `<id>`, or run `jamf-cli pro report duplicate-serials` to list the colliding records.

Classic API resources also support `--name` on `get` and `delete` — they resolve via URL-based name paths (e.g., `/JSSResource/policies/name/<value>`).

Protect and School commands use a positional `<name>` argument instead of `--name`:

```bash
jamf-cli protect plans get "Default Plan"
jamf-cli protect analytics delete "Old Rule" --yes
jamf-cli school devices get "MacBook-Pro"
jamf-cli school classes get "Math 101"
```

> **Platform API commands are the exception to the exception.** `blueprints`, `compliance-benchmarks`, `platform-device-groups`, and the `school blueprints` equivalents take a positional **`<id>`** plus a `--name` flag — the Protect shape does *not* carry over. A name passed positionally is sent to the API as an ID and 404s, and passing both `<id>` and `--name` is rejected. Three shapes differ: `blueprints clone <source-name> <new-name>` and `compliance-benchmarks export <title>` / `clone <source-title> <new-title>` take names positionally; `platform-devices get` accepts either a UUID or a serial number positionally (auto-detected); `ddm-reports device` takes a device ID only, with no `--name` lookup.

## Update with `--set` (fetch-merge-replace)

`update --set key=value` lets you change individual fields on resources whose API only exposes a full-record PUT (no PATCH). The CLI fetches the current record, merges your `--set` changes in, drops read-only fields, and writes the whole record back — omitted fields keep their current values. This means you get targeted, single-field edits even on resources that don't support `patch`.

```bash
# Change one field on a PUT-only resource (fetch-merge-replace)
jamf-cli pro buildings update 1 --set name="HQ West"

# Multiple fields at once
jamf-cli pro buildings update --name "HQ" --set city="London" --set zipPostalCode="EC1A 1BB"

# Without --set, pipe a full JSON document to stdin to replace the record entirely
echo '{"name":"HQ West"}' | jamf-cli pro buildings update 1
```

Tab-completion for `--set` lists the mergeable field paths for each resource.

> **Since v1.23.0:** `update --set` performs the fetch-merge-put automatically for PUT endpoints. For resources that expose a PATCH endpoint, prefer `patch` (below) — it sends only the changed fields rather than the whole record.

### Typed `--set` values — v1.25.1+

`--set` values are parsed against the field's declared type in the API schema, not guessed from the text. **Array and object fields take a JSON value**, and the CLI verifies the kind before sending:

```bash
# Array field — pass real JSON, quoted so the shell leaves it alone
jamf-cli pro api-roles update --name "Read Only" --set privileges='["Read Computers","Read Policies"]'
jamf-cli pro computer-prestages update 3 --set customPackageIds='["295","301"]'

# Object field
jamf-cli pro computer-prestages update 3 --set locationInformation='{"realname":"Lab","room":"2.04"}'

# Nested scalars still use dot-notation
jamf-cli pro computer-prestages update 3 --set accountSettings.adminUsername=labadmin
```

Before v1.25.1, a non-scalar value was coerced to a string — `customPackageIds=["295"]` shipped the literal text `"[\"295\"]"` instead of an array, with no error. Now:

- **array / object** — JSON-decoded and kind-checked; a mismatch is rejected with a hint instead of being sent
- **integer / number / boolean** — coerced, and non-parseable input is rejected
- **string** — kept as literal text, so numeric-looking string IDs (`enrollmentSiteId=-1`) are no longer silently sent as numbers
- **`null`** — still clears the field
- **dot-notation into an array or scalar parent** — rejected rather than building a bogus nested object

The `--help` for `update` and `patch` lists the settable fields with their types, and calls out the array/object ones separately under *"Array and object fields accept a JSON value"*. This applies to both `update --set` (fetch-merge-PUT) and `patch --set` (merge-patch).

### Write-only field warnings — v1.25.0+

Because `update --set` is a fetch-merge-**replace**, fields the server never returns from a GET — passwords and secrets — cannot be merged back in, so a plain `--set` on such a resource blanks them. The CLI now warns for **every** write-only field on the endpoint, nested ones included, and tells you the exact incantation to preserve it:

```
warning: computer-prestage field "accountSettings.adminPassword" is write-only: the server never returns it,
so this update will blank any existing value. Pass --set accountSettings.adminPassword=<value> to preserve it.
```

Coverage includes prestage `adminPassword` / `recoveryLockPassword`, distribution point passwords, and SMTP, GSX, SSO, LDAP, and local user-account secrets. Earlier releases only warned when a field was both top-level *and* required, so nested credentials were blanked silently. Prefer `patch` where the resource offers it — a merge-patch never touches fields you didn't send.

## Patch (JSON Merge Patch)

Resources whose API exposes a PATCH endpoint get a `patch` subcommand that uses JSON Merge Patch semantics (RFC 7386): specify only the fields you want to change, omit everything else. To clear a field, set it to `null`. Resources without a PATCH endpoint (e.g. `buildings`, `scripts`) don't get `patch` — use `update` or `apply` instead.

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

Only the keys you send are touched. The API leaves all other fields unchanged. Sending `null` for a key clears that field.

```bash
# Only changes the asset tag — all other fields remain
echo '{"general":{"assetTag":"CORP-9"}}' | jamf-cli pro computers patch 101 --from-file /dev/stdin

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

Shell completion for `--set` is baked in — tab-complete to see the available dot-notation field paths for each resource.

## File-Based Fields (v1.11.0+)

For resources that carry a file payload in a single body field (scripts, config profiles, VPP tokens, DEP tokens, AppConfig), the CLI exposes dedicated file flags on `create`, `update`, `apply`, and the relevant upload operations. You always supply normal resource metadata (name, category, scope) in the JSON or XML body — the file flag just populates one specific field, with encoding, companion fields, and name fallback handled for you.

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

> **Changed in v1.12.0:** `device-enrollment-instances` now has the standard `apply` subcommand (plus `create` / `update`) that composes the token-upload endpoints internally — use `apply` to create or rotate DEP tokens. The old `upload-token` / `upload-token-by-id` subcommands and the `--rename` flag are gone.
>
> **Fixed in v1.11.1:** `patch` now honours file-field flags (`--token-file`, `--script-file`, etc.). Previously the flags were registered but the payload was silently dropped, so the gateway rejected the request with `415 Unsupported Media Type`. In practice only `vpp-locations patch` was affected, but the fix covers any future resource combining `FileFields` with a PATCH endpoint.

See [[Jamf Pro Commands#File Uploads]] for the full reference, including the separate `upload` subcommands used by `packages`, `icons`, `inventory-preloads`, and other resources that have a dedicated upload endpoint.

## Dry-Run Mode

Use `--dry-run` / `-n` to preview what a mutating command would do without executing it. Read operations (`list`, `get`) pass through normally; write operations (`create`, `update`, `delete`) are intercepted.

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

## Destructive Operations

Commands that modify or remove resources require confirmation by default. The `--yes` flag skips the confirmation prompt.

| Flag | Description |
|------|-------------|
| `--yes` | Skip confirmation prompts for destructive operations |

Since v1.22.0, destructive commands are also marked `"destructive": true` in the `jamf-cli commands -o json` catalog and in the MCP `list_commands` tool (see [[MCP Server]]) — a client can tell in advance that `--yes` will be required, instead of discovering it via a runtime prompt/failure.

### Bulk delete (`--from-file` and `--group`)

All generated `delete` commands support bulk mode via two mutually exclusive flags:

| Flag | Description |
|------|-------------|
| `--from-file` | Path to a file listing IDs, names, or alternate identifiers to delete (one per line; blank lines and `#` comments ignored) |
| `--group` | Delete all members of a computer or mobile device group (available on `computers-inventory` and `mobile-devices`) |

Both flags support all standard lookup identifiers — numeric IDs, names, serial numbers, UDIDs, and MAC addresses. Non-numeric entries are resolved via the resource's normal name-lookup path; entries not found are reported as errors.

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

File format — IDs, names, and alternate identifiers are all accepted:

```text
# Computers to decommission
C02X1234
C02Y5678
42
Neil's MacBook
```

`--from-file` and `--group` are mutually exclusive, and both are mutually exclusive with `--name`, `--serial`, and `--udid`.

### Destructive cooldown

A configurable delay is enforced between consecutive destructive operations on the same profile. This protects against runaway loops — if a script accidentally deletes resources in a tight loop, the cooldown provides a window to interrupt.

- **Default:** 10 seconds between destructive operations
- **Configurable:** Set `destructive-cooldown` per profile in config (see [[Configuration & Profiles#Destructive Cooldown]])
- **CI/CD safe:** Automatically skipped when `--no-input` is set or when using environment variable auth

When the cooldown is active, you'll see: `Cooldown: waiting 3.456s before destructive operation...`

### Destructive actions

The following actions are considered destructive: `delete`, `delete-multiple`, `erase`, `lock`, `wipe`, `remove`, `restart`, `shutdown`.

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

## Aliases

Each product has short aliases for commonly used commands. See the product-specific pages for the full alias tables:

- [[Jamf Pro Commands#Aliases]]
- [[Jamf Protect Commands#Aliases]]
- [[Platform API Commands#Aliases]]
- [[Jamf School Commands#Aliases]]
