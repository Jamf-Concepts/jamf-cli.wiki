# CLI Patterns

Patterns shared by Jamf Pro, Jamf Protect and the Platform API. Product pages link here for the detail.

## Command Structure

```
jamf-cli <product> <resource> <action> [flags]
```

Products: `pro` (Jamf Pro + Platform API), `protect` (Jamf Protect), `school` (Jamf School).

Most resources take `list`, `get`, `create`, `update`, `delete` and `apply` (name-based upsert), plus resource-specific actions.

**Singleton resources** (settings-style objects with one instance and no `{id}` in the API path) expose `get` and `update` only. Examples: `cache-settings`, `client-check-in`, `re-enrollment`, and the nested `self-service settings`. They carry no `list`, no `apply` and no `--name` lookup.

**A sub-path with its own write methods is a command of its own**, so a `pro` command can run three tokens deep: `pro sso-settings cert get`, `pro csa token get`, `pro local-admin-password settings update`. Nine qualify, each one carrying its own `PUT`, `PATCH` or `DELETE` in the spec. A nested command keeps the flags, scaffold, confirmation and gateway annotation its flat form had. `pro sso-settings delete` no longer exists: to delete the SSO certificate, run `pro sso-settings cert delete`.

> **Since v1.29.0:** `pro` resource names come from the Jamf Pro API's own tags and URL paths. 163 resources became 135 (38 renamed, 24 merged, 13 split). 100 former names still resolve, each printing a warning that names its replacement, until 2027-03-09; three refuse. [[Pro Command Renames]] has the old→new table and the four refusal classes.

## A command's positional-argument contract

A command's `Use` string is enforced. A leaf that documents a placeholder takes it; a leaf that documents none refuses one, with exit 2:

```bash
$ jamf-cli pro categories list junkarg
"jamf-cli pro categories list" takes no positional arguments, but got "junkarg"
hint: run jamf-cli pro categories list --help for the flags it accepts
```

Move the value onto the flag that takes it: `pro backup /tmp/out` is refused, and the directory belongs on `--output`. A wrapper passing a stray token fails here.

The declared ceiling holds under `--scaffold` too, so `<resource> update <id> extra --scaffold` is refused. `multi` forwards every positional to the inner command it runs.

Read the `Usage:` line in `--help` for the contract; `Example` lines illustrate it.

## Command Discovery

The `commands` subcommand outputs the full command catalog in any format. No auth required.

```bash
# Machine-readable catalog for scripts and AI agents
jamf-cli commands -o json

# Human-readable table
jamf-cli commands -o table

# Include aliases and flags columns
jamf-cli commands -o table --wide

# v1.32.0+: one command path, one level, or a word search
jamf-cli commands --prefix "pro computers"
jamf-cli commands --children
jamf-cli commands --prefix pro --children
jamf-cli commands --search "delete policy"
```

`--prefix` accepts aliases. With `--children`, a row that has commands under it carries `"subcommands": N`. `--search` keeps the commands whose path, description or aliases contain every word, matching the start of a word, singular or plural. With no flags the command prints the whole catalog, as before.

One row of the JSON output:
```json
{
  "aliases": "computer-smart-groups, computers-inventory, erase-device-computers, remove-computer-mdm-profiles, computers, comp",
  "api": "pro",
  "command": "pro computer-inventory list",
  "description": "Return paginated Computer Inventory records",
  "destructive": false,
  "flags": "--all, --filter, --limit, --page, --page-size, --section, --sort",
  "gatewayPermissions": ["Inventory > Devices: Read (devices:read)"],
  "gatewayPrivileges": ["devices:read"],
  "group": "Computer Management",
  "privileges": ["Read Computers"],
  "product": "pro"
}
```

`command` carries the product token, and `flags` lists the command's **own** flags only; the global ones from the root are not repeated per row.

For detailed usage of any command, append `--help`:

```bash
jamf-cli pro computers --help           # See all computer actions
jamf-cli pro computers list --help      # See flags for computer list
jamf-cli protect plans --help           # See all plan actions
```

### Required privileges and destructive markers (v1.22.0+)

Generated Pro and Platform commands carry two extra catalog fields, sourced from the OpenAPI spec:

- `"destructive": true`: the command mutates or erases state and requires `--yes`.
- `"privileges": [...]`: the Jamf API privileges the account needs (from the spec's `x-required-privileges`). Omitted when the operation declares none. Classic, Protect and School commands carry no privilege data.

```json
{
  "command": "user-accounts delete",
  "destructive": true,
  "privileges": ["Delete Accounts"]
}
```

On an HTTP 403, the CLI appends the same privilege names to the error hint, e.g. `the authenticated account lacks the required API privileges; check its API role. Required privilege(s): Delete Accounts`. See [[Error Handling & Exit Codes]].

Six more fields describe how a command is served, and whether it can be:

| Field | Contents |
|---|---|
| `api` | Which API serves it: `pro`, `pro-classic`, `platform-gateway`, or `radar` (Jamf Security Cloud's Radar API). Under `security` the last two sit side by side and take **different credentials** |
| `scopes` | The Jamf Platform API scope levels a credential must be created at to reach it: `organization`, `environment`, `tenant`. A 403 names a capability permission and says nothing about the level, so read it here |
| `gateway` | `unserved` when the Jamf Platform gateway's published API does not carry this Pro or Classic endpoint; a gateway profile refuses it before sending. Accompanied by `gatewayBasis` (`unpublished` / `probe`), `gatewayDetail`, and `gatewaySuccessor` where a replacement ships |
| `gatewayPrivileges` | The Jamf Account capability permissions the gateway requires for a Pro or Classic endpoint. A separate vocabulary from `privileges` |
| `gatewayPermissions` | The same requirement in the words Jamf Account's picker prints, e.g. `Inventory > Device groups: Read (device-groups:read)` |
| `product` | `pro`, `protect`, `school`, `security`, `platform`, or empty for a root command |
| `preview` | `true` when the spec marks the operation Preview (`x-preview`): the endpoint may change or be withdrawn without a deprecation window. 13 commands carry it in v1.30.0: `platform ai-policies` (all ten verbs, the synthesized `apply` included) and `platform ai-tools get` / `list` / `schema` |

The fields are positive-only: an absent field records nothing and makes no claim either way, so an absent `gateway` is no promise that the endpoint is served. An absent `scopes` means the spec says nothing about the level, which is the case for the three organization-scoped Jamf Account APIs. `preview` is positive-only for the same reason: most specs declare nothing, so a `false` on every other row would read as "this one is GA" rather than "nothing was declared".

```bash
# Which Platform commands need an environment-scoped credential?
jamf-cli commands -o json | jq -r '.[] | select(.scopes == ["environment"]) | .command'
```

```bash
# Which commands will a gateway profile refuse?
jamf-cli commands -o json | jq -r '.[] | select(.gateway=="unserved") | .command'

# Which Security Cloud commands does the Radar API serve?
jamf-cli commands -o json | jq -r '.[] | select(.api=="radar") | .command'

# Which commands are Preview?
jamf-cli commands -o json | jq -r '.[] | select(.preview) | .command'
```

Key a consumer on `preview`, not on the `Preview - ` prefix that the upstream summary carries into `description`: that prefix is prose nobody in this repo controls.

### Agent operating guide (v1.22.0+)

`jamf-cli agent-context` prints a static markdown operating guide for AI agents driving the CLI: auth, global output/agent flags, exit codes, the destructive-command gate, and the `mcp serve` tools. It takes no flags, needs no profile or auth, and prints markdown whatever `-o` says.

```bash
jamf-cli agent-context
```

## Pagination

List commands that return paginated results support these flags:

| Flag | Description |
|------|-------------|
| `--all` | Fetch every page. On by default; pass `--all=false` for a single page |
| `--limit` | Maximum total results to return (`0` means unlimited) |
| `--page` | Page to return, zero-based. Setting it returns that page alone |
| `--page-size` | Results per page. The CLI clamps it to the endpoint's maximum, under `--all` too |
| `--sort` | Sort field and direction (e.g., `name:asc`) |

### Auto-pagination

With `--all` set and `--page` unset, the CLI fetches the pages in sequence and merges the results into a single output. It asks for the largest page the endpoint honours, **2000 rows on most Jamf Pro lists**.

```bash
# Get ALL computers (auto-paginates through every page)
jamf-cli pro computers list --all -o json

# Get the first 50 results
jamf-cli pro computers list --all=false --page-size 50

# Fetch everything in pages of 500 (v1.32.0+; v1.31.x ignored --page-size under --all)
jamf-cli pro computers list --all --page-size 500

# Get page 2 with 25 results per page
jamf-cli pro computers list --page 2 --page-size 25

# Get page 0 alone
jamf-cli pro computers list --page 0
```

The Jamf Pro API answers an oversized page size by clamping it, with no error, and the pagination loop would read that clamped page as the last one. So the CLI clamps a `--page-size` above the endpoint's maximum itself and says so on stderr. A smaller `--page-size` goes through as typed, `--all` included. v1.31.x ignored it under `--all`, which left no remedy for a page too large for the server to build in time. `--quiet` suppresses the notice; `--no-hints` does not:

```
--page-size 5000 exceeds this endpoint's maximum of 2000; requesting 2000.
```

**The CLI fetches a timed-out page again at half the size (v1.32.0+).** A 2000-row page of computer inventory can outlast the gateway edge's 90 seconds, so the `--all` walk on the Jamf Pro API, and every report and audit, halves the page and resumes after the rows it holds, down to 100 rows a page. Each halving prints a line naming the size to start at next time:

```
page of 2000 timed out; continuing at --page-size 1000. Pass --page-size 1000 to start there.
```

**Platform lists page and shrink the same way (v1.37.0+).** `pro platform-devices list`, `pro platform-device-groups list`, `platform ai-policies list` and the other generated Platform lists take `--all`, `--page`, `--page-size` and `--limit`, and halve a timed-out page down to 100 rows, printing each halving. Security Cloud lists do not shrink; their pages stop at 1000 rows or fewer.

The ceiling belongs to the endpoint: 2000 on most Jamf Pro lists, 1000 on `/v1/users`, Platform `devices/v1` and `ztna-apps`, 500 on AI Governance and `benchmark-reports rules`, 2000 on Platform `blueprints` and `device-groups`, and 100 on any service that declares no maximum. A smaller `--limit` lowers the page size with it, so `--limit 5` asks for 5 rows rather than 2000.

> **Since v1.19.0:** any paginated GET accepts `--all` / `--limit` and pages through every result instead of capping at the first 100. That covers the report and action endpoints returning the same `{totalCount, results}` collection: `patch-report`, patch-policy logs, site objects, VPP location content, and smart-group membership.

### Pagination progress (v1.22.0+)

`--all` reports progress on stderr while it pages, in place of a per-request spinner:

- **Interactive** (stderr is a TTY): an in-place counter, `Fetched 1200 / 4500` (or `Fetched 1200` when the API reports no total).
- **Non-interactive** (piped, redirected, or `--no-color`): one NDJSON line per page on stderr: `{"event":"page_fetch","fetched":1200,"total":4500}`.
- **`--quiet`**: suppressed.

Only stderr progress changes; stdout output is the same either way.

## Field Extraction

The `--field` global flag extracts a single named field from each object in the JSON response, printing one value per line. It replaces common `jq` one-liners for simple field access.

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

## Opening the web interface (v1.30.0)

One verb, in all four product namespaces:

```bash
jamf-cli pro open              # the Jamf Pro dashboard
jamf-cli protect open
jamf-cli school open
jamf-cli security open
```

**The URL is printed rather than launched** under any of `--print`, `--no-input`, `--dry-run`, `--out-file`, `--field`, `--select`, or a non-terminal stdout. A request for data is never answered with a side effect, so `| pbcopy` and a CI job both get the URL where an interactive terminal gets a browser. Consume it with `-o json` or `--field url`:

```bash
jamf-cli pro open computers --field url
# https://your-instance.jamfcloud.com/computers.html
```

In the launch case stdout stays empty and the note goes to stderr, so nothing downstream reads a launch as data. `$BROWSER` wins where it is set, ahead of the platform's own opener.

`pro open` differs twice over. It is the only one that takes a section positional (`pro open [<section>]`, plus `--list` to print every name), and the only one that can send a request: a platform gateway profile has no Jamf Pro host to use, so the URL is read from the Jamf Pro API. `protect open`, `school open` and `security open` send nothing and need no credentials. Per-product URL resolution, the section table and the scope a gateway profile needs are on [[Jamf Pro Commands]], [[Jamf Protect Commands]], [[Jamf School Commands]] and [[Jamf Security Cloud Commands]].

## Scaffold Templates

Commands that accept a request body (`create`, `update`, `apply`) support `--scaffold`, which prints a JSON template of the writable fields with type-appropriate defaults and example values where the spec supplies them.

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

The scaffold drops read-only fields (like `id`), nested ones as well as top-level, and keeps write-only ones, since a request body needs them. Fields with example values in the API spec use those examples; the rest use type-appropriate defaults (`""` for strings, `0` for numbers, `false` for booleans, `{}` for objects). An **array whose element is an object shows one specimen element**, so you see the shape in place of an uninformative `[]`; an array of plain scalars stays empty.

All four generators (modern Pro, Classic, Platform, Security Cloud) render scaffolds through one shared walker, so the rules hold everywhere.

### `--scaffold` on a command that takes positionals (v1.29.0)

A `patch` or an action under a path parameter with no name lookup accepts `--scaffold` with no positionals, across 26 leaves:

```bash
jamf-cli pro enrollment-customization ldap-update --scaffold
jamf-cli pro mdm-renewal-device-common-details patch --scaffold
```

Only the floor moves. The declared ceiling still applies, so `ldap-update 1 2 3 --scaffold` is refused. Classic `create` / `update` on an id-only resource take the same relaxation, and a Classic scaffold bypasses the output formatter, so the XML template prints at its own indentation.

### Classic API scaffolds

Classic `create`, `update` and `apply` also take `--scaffold`, printing an **XML** template. 114 of the 117 Classic write commands carry it. The shape comes from a committed schema artifact derived from the published Classic API documentation, which also supplies the required/optional and enum lists in `--help`.

```bash
jamf-cli pro classic-policies create --scaffold
jamf-cli pro classic-printers update --scaffold
```

The three without it are `classic-computer-configs` `create`, `update` and `apply`: the resource is dead, and the instance 404s it too.

### Scaffold values the server refuses

Most scaffolds need values filled in. A few render a specimen value the server rejects outright, and a Classic policy is the sharpest case:

- `general.category.id`'s spec example is `0`, which answers `409 No match found for category 0`.
- The `scope` and `account_maintenance` specimen references point at objects that do not exist on your instance, and answer `500`.

A scaffold shows one specimen per optional section, so delete the sections you do not need. The generated help says so.

### Enum values in `--help`

`--help` lists the fixed value set of a constrained request field under **"Allowed values:"**, one line per dot-path field:

```
Allowed values:
  ipsec.keyExchange: ikev1, ikev2
  selectedOsVersions[].osType: MAC_OS, IOS, VISION_OS
```

A `[]` suffix on the path means each array **element** carries the constraint. `--scaffold` renders an enum as `""`, so read both: the scaffold for the shape, the help for the legal values.

## Apply (Upsert)

Resources that support both `create` and `update` have an `apply` command that performs a name-based upsert. It reads input, extracts the name (or `displayName`), checks whether a matching resource exists, then creates or replaces it. Singleton resources have no `apply`: one instance exists, so upsert by name has nothing to match.

`apply` is also generated for resources exposing `create` + `patch` with no full `update` / PUT. The replace branch then issues `PATCH` with `application/merge-patch+json`, so an idempotent upsert still works and field omissions leave those fields unchanged. Added in v1.12.0 for `volume-purchasing-locations`, `computer-inventory`, `mobile-device-groups-static-groups` and `patch-software-title-configurations` (the first two were `vpp-locations` and `computers-inventory` before v1.29.0 renamed them).

> **Since v1.27.0:** `apply` and `--name` are generated only where the resource's **collection endpoint answers a GET**, since that lookup is how both find an existing record. Resources whose modern API is POST-collection + GET-`{id}` only have no `apply`: `adcs-settings`, `cloud-azure`, `cloud-ldap`, `digicert`, `dock-items`, `team-viewer-remote-administration`, `venafi`. Those plus `certificate-authority`, `classic-ldap`, `computer-groups`, `computer-inventory-collection-settings`, `conditional-access`, `icon`, `managed-software-updates`, `mdm-renewal` and `jamf-pro-user-account-settings` carry no `--name`. (Names as of v1.29.0; seven of those resources had different names when the change shipped, see [[Pro Command Renames]].) Target these by `<id>` and use `create` / `update` / `patch`.

Modern API `apply` (and `create`/`update`) commands accept both **JSON and YAML** input; the CLI tries JSON first, then falls back to YAML parsing.

```bash
# Create or update a building by name, from stdin (JSON or YAML)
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

### Generated Jamf Pro writes take `--from-file` (v1.33.0+)

Every generated Pro `create`, `update` and body-carrying action takes `--from-file`, as the Classic, Platform and Security Cloud writes do, and stdin still works. On `update`, `--from-file` and `--set` are mutually exclusive (`if any flags in the group [set from-file] are set none of the others can be`, exit 2). For example, `pro categories create --from-file body.json` previews `POST /v1/categories` with the file's body. Not changed: `patch` (its `--from-file` already was the body), the destructive commands whose `--from-file` is a list of IDs or names, and the multipart uploads (`--file`).

### Apply flags

| Flag | Description |
|------|-------------|
| `--from-file` | Path to input file (JSON/YAML for modern API, XML for classic API). Omit it and the body is read from stdin. Since v1.29.0 it is the one name across all four products; Platform and Security Cloud took `--file` before that, with no compatibility alias left behind. `--file` now names an *upload* payload on the commands that send one (`pro packages upload`, `protect analytics import`), which cannot be piped |
| `--scaffold` | Print a JSON template of the input format (no auth required, skips apply logic) |
| `--yes` | Skip replacement confirmation (still prompts for collision resolution) |
| `-n`, `--dry-run` | Resolve existence and preview, but don't create or replace |

### Collision detection

`apply` detects a name that several resources share:

- **Interactive mode**: prompts you to pick which resource (by ID) to replace
- **`--no-input` mode**: fails with an error listing all matching IDs

`--yes` skips the replacement confirmation and leaves collision resolution alone. A collision requires an explicit choice.

### `apply` on the six gateway resources merges

Six gateway resources gained `apply` in v1.29.0: `security dns-zones`, `security ztna-apps`, `security ztna-gateways`, `security ztna-grouped-gateways`, `security device-groups` and `platform ai-policies`.

These six update with `PATCH`, so **fields you omit from the body keep their current values**, where a Pro or Classic `apply` replaces the record. Each command's `--help` states which it sends:

```
The update is a PATCH: fields you omit keep their current values. To clear a
field, send it explicitly.
```

`platform ai-policies` is the exception within the exception, and its help says so: the server replaces `settings` wholesale despite the merge-patch content type, so send that field complete or lose the parts you left out. Its other top-level fields merge.

Three further properties to rely on:

- **The name comes from the body.** No `--name` flag sits beside it. A body with no `name`, or a non-string or empty one, is refused before the CLI sends a request.
- **Only a "not found" on the exists check takes the create branch.** An auth error or a 5xx during the lookup aborts the command instead of creating a duplicate.
- **The exists check and the create are separate requests**, so two runs racing on the same absent name (a CI retry, or concurrent jobs) can both create one. No spec here declares a name-uniqueness `409`, so serialise `apply` per resource where that matters.

**`platform ai-policies apply` writes a draft**, which the server enforces once you publish it, so follow a successful apply with `platform ai-policies publish <id>`. Publishing is not idempotent: with nothing pending it answers `409`.

The Jamf Security Cloud **Radar** commands carry no `apply`. That surface holds singletons whose `update` is already an idempotent create-or-replace (`stream`, `status`), actions (`risk override`, `verification trigger`, `device-lifecycle purge`) and read-only documents (`well-known`, `jwks`), so there is no named collection to match a name against.

### Round-trip: get → modify → apply

```bash
# Export, modify, and re-apply
jamf-cli pro buildings get --name "HQ" -o json | jq '.city = "Cupertino"' | jamf-cli pro buildings apply --yes

# Clone a resource with a new name
jamf-cli pro departments get --name "Engineering" -o json | jq '.name = "Engineering - EMEA"' | jamf-cli pro departments apply
```

### Export/apply round-trip (Protect and Platform)

Every resource that supports `export` produces output you can pipe back into `apply`. Exported files carry **names** for cross-resource references in place of IDs, which makes them portable across tenants.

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

> **The blueprint YAML round trip needs a v1.31.1 export.** Earlier releases wrote each component's `configuration` in a shape `apply` cannot read back. `apply` refuses such a file and tells you to re-export it. `-o json` was correct throughout, and this never touched the Protect or School exports.

## Name Lookup on get / update / delete

The `--name` flag sits on the `get`, `update` and `delete` commands themselves, for resources that support name-based lookup. There are no separate `get-by-name` or `delete-by-name` subcommands.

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

Collision detection works as it does for `apply`: a `--name`, `--serial` or `--udid` value matching more than one record prompts you to pick one. Under `--no-input` (or a non-terminal stdin) the lookup fails with a `usage` exit code (2) in place of resolving to an arbitrary match.

> **Since v1.23.0:** the CLI surfaces duplicate computer serial numbers (e.g. after a logic-board swap). On an ambiguous serial-based lookup, re-run against a specific `<id>`, or run `jamf-cli pro report duplicate-serials` to list the colliding records.

Classic API resources also support `--name`. `get --name` reads the name path (`/JSSResource/policies/name/<value>`). `update --name`, `delete --name`, `apply` and the `scope` commands list the collection, resolve the name to one ID and write by ID (`update --name` and `scope` since v1.32.0). The `/name/` endpoint answers with a record of its own choosing when two share a name, so a write through it could land on the wrong one. On a shared name, `update`, `delete` and `apply` ask you to pick on a terminal; under `--no-input` or a piped stdin they exit 2, name the IDs and write nothing. The `scope` commands refuse a shared name. A name that reads as a number or a boolean (`2024`, `true`) matches as text.

Protect and School commands take a positional `<name>` argument in place of `--name`:

```bash
jamf-cli protect plans get "Default Plan"
jamf-cli protect analytics delete "Old Rule" --yes
jamf-cli school devices get "MacBook-Pro"
jamf-cli school classes get "Math 101"
```

### Name lookup outcomes (v1.29.0)

`--name` and `apply` both list the collection and match. The **Platform API and gateway-served Jamf Security Cloud** commands share one resolver, which reports two outcomes of its own. The Jamf Pro lookup has equivalents (`multiple resources found matching "…" (IDs: …)`, and a matched record with no usable ID reported in place of being dropped from the candidate set).

**Matches accumulate across every page before the decision**, so the ambiguity error fires wherever the copies sit:

```
ambiguous match: 2 items named "EU Gateway"; identify it by ID instead
```

**A name matching an item the list returns no ID for gets its own error**, separate from "not found". Jamf Security Cloud's device groups are the live case: the implicit "Default Group" comes back with a name and no `id`:

```bash
$ echo '{"name":"Default Group"}' | jamf-cli security device-groups apply --yes
found 1 item(s) named "Default Group" in /securitycloud/v2/groups, but the list returns no ID for
them; identify the item by ID instead
```

Stored groups carry an `id` and resolve as normal.

> **Platform API commands take a third shape.** `blueprints`, `compliance-benchmarks`, `platform-device-groups`, and the `school blueprints` equivalents take a positional **`<id>`** plus a `--name` flag; the Protect shape does *not* carry over. A name in the positional slot is sent to the API as an ID and 404s, and passing both `<id>` and `--name` is rejected. Three shapes differ: `blueprints clone <source-name> <new-name>` and `compliance-benchmarks export <title>` / `clone <source-title> <new-title>` take names as positionals; `platform-devices get` accepts either a UUID or a serial number as its positional (auto-detected); `ddm-reports device` takes a device ID only, with no `--name` lookup.

## `--set` differs by command family

`--set key=value` exists across all four command families and does something different in each. Get this wrong and the request either fails or succeeds having thrown away what you did not name.

| Family | What `--set` does | Interaction with a file body |
|---|---|---|
| Modern Pro `update` | Fetches the record, merges your changes, drops read-only fields, writes the whole record back (fetch-merge-replace) | Mutually exclusive with `--from-file` (v1.33.0+); an alternative to piping a full body on stdin |
| Modern Pro `patch` | Builds a JSON Merge Patch body (RFC 7386); sends only what you name | Alternative to `--from-file` |
| Classic (`pro classic-*`) | **Builds the whole XML body from scratch** | **Mutually exclusive with `--from-file`** |
| Platform and Security Cloud | **Overlays onto the `--from-file` body** | Composes with `--from-file`; `--from-file` accepts JSON *or* YAML |

### Classic `--set` builds the body, and validates it

A Classic `PUT` is a **partial update**: a body of only `<name>` renames a network segment and leaves its address range, override flags and a group's whole `criteria` array intact. So `--set` alone is a valid update with no fetch-merge cycle to run first.

```bash
# Rename a network segment, leaving every other field alone
jamf-cli pro classic-network-segments update 4 --set name="Guest WiFi"

# Build a whole object from flags
jamf-cli pro classic-ibeacons create --set name="Room 123 Beacon" --set major=1 --set minor=2
```

Classic `--set` validates more than the others, and it refuses four things:

- an **unknown field**
- an **out-of-enum value**
- an **empty value for an enum field** (`--set general.frequency="$FREQ"` with `FREQ` unset)
- any **credential field**: a distribution point, SMTP server, LDAP server, directory binding, VPP account, JWT configuration or disk-encryption configuration password, token or key. Those belong in `--from-file`, which is why the two are mutually exclusive here. Credential fields are also kept out of shell completion.

### What the Classic API does with a bad body

For example:

| Body | Response | Stored |
|---|---|---|
| An unrecognised element | `201` | The server drops the element |
| An out-of-enum value | `201` | The default (`frequency: "Twice per fortnight"` reads back as `Once per computer`) |
| An empty enum element | `200` | The default |

A guess therefore yields a working object that does the wrong thing, with nothing in the response naming it. Read the enum list in `--help`.

A non-enum field still accepts `key=` and still renders an empty element, so clearing a field remains a valid edit.

### Platform and Security Cloud `--set` overlays

Here `--set` layers on top of a body, so the pattern is scaffold → edit → `--from-file`, with `--set` for the last-minute differences. Both accept **JSON or YAML** in `--from-file`.

```bash
jamf-cli security ztna-gateways create --from-file gateway.yaml --set datacenter=eu-west-1
jamf-cli security ztna-gateways patch <id> --set ipsec.esp.lifetimeInSec=14400
```

The body can also arrive on **stdin** with `--from-file` left off, which makes scaffold → edit → apply a pipeline:

```bash
jamf-cli security ztna-gateways apply --scaffold | vipe | jamf-cli security ztna-gateways apply --yes
```

An **empty pipe counts as no body**, since a CI runner hands every process a stdin that is not a terminal and carries nothing. A named `--from-file` that is empty *is* an error, because a file you named and a file you did not are different instructions.

`--set` builds an object, so a request body that is a **top-level array** (the two DNS whole-list replaces) needs `--from-file`.

### `--set` refuses a credential field (v1.32.0+)

A `--set` value lands in shell history, `ps` output and CI logs, so every family refuses a field that carries a secret: a password, client or shared secret, token, API or access key, private key, keystore, authorization header or device PIN, and any string the spec marks write-only. The refusal catches a JSON value carrying one (`--set deviceSyncAuth='{"clientSecret":"…"}'`) and a key spelled another way (`pass_word`). Classic `--set` refused these already; v1.32.0 extends it to Pro, Platform and Security Cloud.

```
$ jamf-cli pro computer-prestages update 80 --set recoveryLockPassword=hunter2
message: --set recoveryLockPassword: recoveryLockPassword is a credential and cannot be passed as a flag value, where it would land in shell history, ps output and CI logs; put it in a JSON body and pipe it on stdin, or pass the file with --from-file where the command takes one
```

Put the secret in the body. On Platform and Security Cloud, pass it with `--from-file` and keep using `--set` for the other fields. A modern Pro `update` takes `--from-file` or stdin, and `--from-file` cannot be combined with `--set` there, so put the whole record, secret included, in the file or the pipe. Pro `--help` and shell completion no longer list credential fields.

## Update with `--set` (fetch-merge-replace)

`update --set key=value` changes individual fields on resources whose API exposes a full-record PUT only (no PATCH). The CLI fetches the current record, merges your `--set` changes in, drops read-only fields, and writes the whole record back; omitted fields keep their current values. So single-field edits work even on resources without `patch`.

```bash
# Change one field on a PUT-only resource (fetch-merge-replace)
jamf-cli pro buildings update 1 --set name="HQ West"

# Multiple fields at once
jamf-cli pro buildings update --name "HQ" --set city="London" --set zipPostalCode="EC1A 1BB"

# Without --set, replace the whole record from a file (v1.33.0+) or stdin
jamf-cli pro buildings update 1 --from-file building.json
echo '{"name":"HQ West"}' | jamf-cli pro buildings update 1
```

Tab-completion for `--set` lists the mergeable field paths for each resource.

> **Since v1.23.0:** `update --set` performs the fetch-merge-put for PUT endpoints. For resources that expose a PATCH endpoint, prefer `patch` (below), which sends the changed fields alone.

### Typed `--set` values (v1.25.1+)

The CLI parses `--set` values against the field's declared type in the API schema. **Array and object fields take a JSON value**, and the CLI verifies the kind before sending:

```bash
# Array field: pass real JSON, quoted so the shell leaves it alone
jamf-cli pro api-roles update --name "Read Only" --set privileges='["Read Computers","Read Policies"]'
jamf-cli pro computer-prestages update 3 --set customPackageIds='["295","301"]'

# Object field
jamf-cli pro computer-prestages update 3 --set locationInformation='{"realname":"Lab","room":"2.04"}'

# Nested scalars still use dot-notation
jamf-cli pro computer-prestages update 3 --set accountSettings.adminUsername=labadmin
```

Per type:

- **array / object**: JSON-decoded and kind-checked; a mismatch is rejected with a hint before anything is sent
- **integer / number / boolean**: coerced, and non-parseable input is rejected
- **string**: kept as literal text, so numeric-looking string IDs (`enrollmentSiteId=-1`) go out as strings
- **`null`**: clears the field
- **dot-notation into an array or scalar parent**: rejected in place of building a bogus nested object

The `--help` for `update` and `patch` lists the settable fields with their types, and calls out the array/object ones under *"Array and object fields accept a JSON value"*. This applies to both `update --set` (fetch-merge-PUT) and `patch --set` (merge-patch).

### Write-only field warnings (v1.25.0+)

`update --set` is a fetch-merge-**replace**, and fields the server never returns from a GET (passwords and secrets) cannot be merged back in, so a plain `--set` on such a resource blanks them. The CLI warns for each write-only field on the endpoint, nested ones included. Since v1.32.0 `--set` cannot carry a credential, so the warning points at stdin:

```
warning: computer-prestage field "accountSettings.adminPassword" is write-only: the server never returns it, so this update will blank any existing value. It is a credential --set cannot carry; to keep it, pipe the whole record with the field included on stdin instead of using --set.
```

Coverage includes prestage `adminPassword` / `recoveryLockPassword`, distribution point passwords, and SMTP, GSX, SSO, LDAP and local user-account secrets. Prefer `patch` where the resource offers it: a merge-patch leaves fields you did not send alone.

## Patch (JSON Merge Patch)

Resources whose API exposes a PATCH endpoint get a `patch` subcommand with JSON Merge Patch semantics (RFC 7386). Resources with no PATCH endpoint (e.g. `buildings`, `scripts`) get no `patch`; use `update` or `apply` there.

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

# Per-resource lookup fields: computers and mobile devices also accept --serial and --udid
jamf-cli pro computers patch --serial C02X1234 --set general.managed=false
jamf-cli pro mobile-devices patch --serial F4K3SER1AL --set general.assetTag=ASSET-001
```

### Merge-patch rules

Name the fields you want to change and omit the rest: the API changes the keys you send and leaves the others alone. Send `null` for a key to clear that field.

```bash
# Changes the asset tag; all other fields remain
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

For resources that carry a file payload in a single body field (scripts, config profiles, VPP tokens, DEP tokens, AppConfig), the CLI exposes dedicated file flags on `create`, `update`, `apply` and the relevant upload operations. You supply the resource metadata (name, category, scope) in the JSON or XML body; the file flag populates one field, and the CLI handles encoding, companion fields and name fallback.

| Flag | Resources |
|------|-----------|
| `--script-file` | `scripts`, `computer-extension-attributes` (SCRIPT inputType) |
| `--token-file` | `volume-purchasing-locations`, `device-enrollments` |
| `--mobileconfig-file` | `classic-macos-config-profiles`, `classic-mobile-config-profiles` |
| `--appconfig-file` | `classic-mac-apps`, `classic-mobile-apps` |

```bash
# Metadata + payload together, both flag-driven
echo '{"name":"Deploy Agent","priority":"BEFORE"}' \
  | jamf-cli pro scripts apply --script-file /path/to/deploy.sh --yes

# AppConfig update leaves scope, category, and all other app fields untouched
jamf-cli pro classic-mac-apps apply \
  --name "Slack" \
  --appconfig-file /path/to/slack-appconfig.plist \
  --yes

# DEP token: apply handles both the initial upload and token rotation
jamf-cli pro device-enrollments apply \
  --name "ACME Production" \
  --token-file /path/to/server_token.p7m --yes
```

> **Changed in v1.12.0:** `device-enrollments` (`device-enrollment-instances` before v1.29.0) has the standard `apply` subcommand (plus `create` / `update`), which composes the token-upload endpoints for you. Use `apply` to create or rotate DEP tokens. The `upload-token` / `upload-token-by-id` subcommands and the `--rename` flag are gone.

See [[Jamf Pro Commands#File Uploads]] for the full reference, including the separate `upload` subcommands used by `packages`, `icons`, `inventory-preloads` and other resources with a dedicated upload endpoint.

## Dry-Run Mode

Use `--dry-run` / `-n` to preview what a mutating command would do. Read operations (`list`, `get`) pass through; the CLI intercepts writes (`create`, `update`, `delete`).

```bash
$ echo '{"name":"Test Category","priority":1}' | jamf-cli pro categories create --dry-run
[dry-run] POST /v1/categories
[dry-run] Request body:
{"name":"Test Category","priority":1}
{}
```

- `[dry-run]` lines go to stderr
- `{}` is the synthetic response on stdout (an empty JSON object)
- Use it to verify request payloads before executing

### A collection-level `--all` previews before it sends (v1.30.0 fix)

A destructive generated command declares its **own** `--dry-run` / `-n`, which shadows the root persistent flag, so `dryRunClient` never sees it and the template's own branch is the only thing honouring it. The `--all` block previews ahead of both the confirmation and the request, matching the Platform and Security Cloud templates.

Non-destructive bulk `--all` was never affected: `pro app-installers-deployments installation-retry --all -n` declares no local `--dry-run`, so `dryRunClient` already covered it.

### Platform and Security Cloud

Each generated Platform and Security Cloud write reports its own preview (method, resolved path and body, on **stderr**) and returns without sending anything:

```bash
$ jamf-cli -p my-platform pro blueprints delete <id> -n --yes
[dry-run] DELETE /blueprints/v1/blueprints/<id>
```

Name→ID resolution runs **ahead** of the preview, so `-n --name "macOS Standard"` reports the resolved path in place of the name you typed. A validation that would make the request unbuildable runs first too. The preview also prints ahead of any confirmation prompt, so `--no-input -n <destructive command>` previews the request without needing `--yes`.

### Protect and School under `-n` (v1.35.0)

Since v1.35.0, reads still go out under `-n`, so name lookups work. A write is reported on stderr and refused, and the command exits 1:

```
$ jamf-cli -p my-protect protect api-clients apply -n --from-file client.json
[dry-run] POST /app (mutation createApiClient)
CreateApiClient: graphql request returned 412: ... "code":"DRY_RUN","description":"refused POST /app (mutation createApiClient): --dry-run is set and this command has no preview mode. Re-run without -n to apply."
```

School classifies a request by its method. Protect sends every call as a GraphQL POST, so it classifies by whether the document holds a `mutation`, and treats anything it cannot read as a write. A delete, replace or device-action prompt keeps its own `[dry-run] Would …` preview and exits 0.

### Pro uploads under `-n` (v1.35.0)

`-n` on `packages upload` and every multipart upload (`icon upload`, `inventory-preload upload` and the rest) prints the upload on stderr, exits 0 and sends nothing. `inventory-preload csv-validate` stores nothing, so it is still sent. See [[Jamf Pro Commands#Upload subcommands (attachments and binary files)]].

### Hand-written Platform writes under `-n`

`blueprints apply` / `clone` / `deploy` and friends orchestrate several SDK calls and carry no per-command preview. Under `-n` the CLI **refuses** a mutating request from one of these: nothing is sent, the command exits 1, and the message names the blocked request. `blueprints import-profile` is the exception since v1.33.0: it previews under `-n` (`[dry-run] Would create blueprint "<name>" (takeover supported)`), and `--all -n` prints the outcome table without creating anything. The preview cannot say whether the API will accept a profile as installed.

```
[DRY_RUN] refused POST /blueprints/v1/blueprints: --dry-run is set and this command has no preview mode. Re-run without -n to apply.
```

The refusal arrives as a synthetic `412 Precondition Failed`. Authenticating is exempt, so the token exchange still runs.

## Destructive Operations

Commands that modify or remove resources require confirmation by default. The `--yes` flag skips the confirmation prompt.

| Flag | Description |
|------|-------------|
| `--yes` | Skip confirmation prompts for destructive operations |

Since v1.22.0, destructive commands are also marked `"destructive": true` in the `jamf-cli commands -o json` catalog and in the MCP `list_commands` tool (see [[MCP Server]]), so a client can tell in advance that `--yes` will be required.

### List input (`--list-file`, v1.38.0+)

**A list of records to act on is `--list-file`; `--from-file` is a request body and nothing else.** `--list-file` takes a file with one ID, serial number, UDID, management ID, name or URL per line (what a line may hold depends on the command; `--help` says), blank lines and `#` comments ignored. `--list-file -` reads the list from stdin. Stdin is read only for an explicit `-`, so a CI runner's empty stdin never turns a single-ID call into an empty list.

It is on bulk `delete`, the device actions (`pro computer-inventory lock`, `pro mobile-devices restart` and the rest), `classic-computer-groups` and `classic-mobile-device-groups` `add-members` / `remove-members`, `classic-policies enable` / `disable`, `pro bulk`, `multi` (a file of profile names or instance URLs) and `pro setup` (a file of Jamf Pro URLs). `pro setup --list-file -` is refused, since setup prompts for credentials on stdin. Over `mcp serve`, `--list-file -` is refused too.

`get` takes it as well, with the positional made optional:

```bash
# Every computer a file names, printed as one JSON array in file order
jamf-cli pro computer-inventory get --list-file desktops.txt -o json
```

A Classic `get --list-file` prints one XML document shaped like a Classic list by default, and an array of records with `-o json`. The Platform and gateway-served Security Cloud `get` and `delete` commands that have a `--name` lookup take `--list-file` too (the names resolve with one listing of the collection), and so do `pro platform-devices get`, `pro platform-device-groups get`, `protect computers get` and `school devices get`.

**A line that matches nothing, or more than one record, is reported on stderr and skipped.** The command acts on the rest and exits **7** (`--allow-partial-failure` makes that 0). A file in which no line resolves fails before any request. A Jamf Pro API resource resolves names with one filtered request per 100 names, and a Classic resource reads its collection once.

**`--from-file` still works on those commands until 2027-05.** It is hidden from `--help` and prints `Flag --from-file has been deprecated, use --list-file` on stderr. Passing both flags exits 2. Use `--list-file` in new scripts.

### Bulk delete (`--list-file` and `--group`)

All generated `delete` commands support bulk mode via two mutually exclusive flags:

| Flag | Description |
|------|-------------|
| `--list-file` | Path to a file listing IDs, names, or alternate identifiers to delete (one per line; blank lines and `#` comments ignored) |
| `--group` | Delete all members of a computer or mobile device group (available on `computer-inventory` and `mobile-devices`) |

**jamf-cli checks a list file before any request (v1.35.0).** `--list-file` on the bulk `delete` commands, `pro classic-policies enable` and `disable`, and the device commands refuses the whole file when a line holds a control character, is not valid UTF-8 or is longer than 255 characters, the longest name the Jamf Pro API declares. The error names the line number and not its content. A leading UTF-8 byte order mark is ignored, so a numeric first line in a file saved as "UTF-8 with BOM" reads as an ID.

Both flags take the standard lookup identifiers: numeric IDs, names, serial numbers, UDIDs and MAC addresses. The CLI resolves non-numeric entries through the resource's name-lookup path and reports the ones it cannot find as errors.

`--all` is a third, distinct shape: it is generated only where the API itself declares a collection-level `DELETE`, sends that one request in place of a loop, and refuses to be combined with a positional. `pro jamf-pro-notifications delete --all` is the case in v1.30.0.

`--dry-run` previews what would be deleted. In `--no-input` mode, `--yes` is required or the command fails.

```bash
# Delete computers from a file of serial numbers (one per line)
jamf-cli pro computer-inventory delete --list-file decommissioned.txt --yes

# Delete scripts by name from a file
jamf-cli pro scripts delete --list-file old-scripts.txt --yes

# Preview without deleting
jamf-cli pro buildings delete --list-file buildings.txt --dry-run

# Delete all members of a computer group (computer-inventory only)
jamf-cli pro computer-inventory delete --group "Decommissioned Macs" --yes

# Delete all members of a mobile device group
jamf-cli pro mobile-devices delete --group "Retired iPads" --yes
```

The file accepts IDs, names and alternate identifiers:

```text
# Computers to decommission
C02X1234
C02Y5678
42
Neil's MacBook
```

`--list-file` and `--group` are mutually exclusive, and both are mutually exclusive with `--name`, `--serial` and `--udid`.

### Destructive cooldown

The CLI enforces a configurable delay between consecutive destructive operations on the same profile, which gives you a window to interrupt a script deleting resources in a tight loop.

- **Default:** 10 seconds between destructive operations
- **Configurable:** Set `destructive-cooldown` per profile in config (see [[Configuration & Profiles#Destructive Cooldown]])
- **CI/CD safe:** Skipped when `--no-input` is set or when using environment variable auth

While the cooldown is active, the CLI prints: `Cooldown: waiting 3.456s before destructive operation...`

### Destructive actions

These actions count as destructive: `delete`, `delete-multiple`, `erase`, `lock`, `wipe`, `remove`, `restart`, `shutdown`.

### `--no-input` behavior

With `--no-input` set (e.g. in CI/CD), destructive operations **fail with an error** unless `--yes` is also passed, which guards against data loss in automated pipelines.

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

## Commands whose own `--output` removes `-o`

Cobra skips an inherited persistent flag whose name the command already declares, and the shorthand goes with it. So on a command with its own `--output`, the global `-o` / `--output` output-format flag is absent.

Two commands are affected, both taking `--output` as a **destination directory**:

```bash
jamf-cli pro backup --output ./backup
jamf-cli protect backup --output ./backup
```

On these, `-o json` fails with `unknown shorthand flag: 'o' in -o` and exits 2. That bites hardest in CI, because `JAMF_CLI_ARGS='-o json'` is a documented way to set a default and the CLI prepends it to *every* invocation (see [[CI/CD & Scripting#JAMF_CLI_ARGS]]). Use `--format` (these commands' own JSON/YAML switch for the files they write) and drop `-o` from `JAMF_CLI_ARGS` for those steps.

A global flag the command inherits is honoured, and for one honoured in part the command's `Long` says what it leaves out: `protect backup -n` still writes files (that is what `--output` asked for) and reports the stale documents it would have pruned as `[dry-run]`.

## Aliases

Each product has short aliases for its common commands. See the product-specific pages for the full alias tables:

- [[Jamf Pro Commands#Aliases]]
- [[Jamf Protect Commands#Aliases]]
- [[Platform API Commands#Aliases]]
- [[Jamf School Commands#Aliases]]
