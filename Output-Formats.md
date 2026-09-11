# Output Formats

Set the output format with `--output` / `-o` or configure a default in the config file with `default-output`.

Available formats: `table`, `json`, `csv`, `yaml`, `plain`, `xml`, `raw`, `ndjson`.

## Default Format (TTY-aware)

Since v1.19.0 the default format is **auto-resolved** from where output is going, so interactive use is readable and piped use is machine-parseable without extra flags. Resolution order:

1. An explicit `--output` / `-o` flag always wins.
2. Otherwise a `default-output` value from the config file.
3. Otherwise **auto**: `table` when stdout is a terminal, `json` when stdout is piped or redirected.

```bash
jamf-cli pro computers list                 # terminal -> table
jamf-cli pro computers list | jq '.[].name' # piped     -> json
```

To force one format everywhere regardless of TTY, set `default-output` in your config (e.g. `default-output: table`) or pass `-o` explicitly. Classic API commands (`classic-*`) default to `xml` when no `-o` flag is set.

Color is also gated on the terminal: the CLI disables ANSI color whenever stdout is not a terminal, so it never leaks into a pipe or file.

## Every command prints through one formatter

The global output flags are applied to the single formatter the CLI builds before the command runs. Until v1.29.0, 27 call sites built one of their own instead, which receives none of them — so `--out-file`, `--select`, `--compact`, `--field`, `--quiet` and `--no-hints` were parsed and then discarded, with no symptom. `--out-file` exited **0 and left the file at 0 bytes** while the payload went to stdout: a scheduled job could not tell that from a tenant with no data.

Affected were the `pro report` family, `pro audit`, `pro overview`, `protect overview`, `school overview`, `pro group-tools`, `pro classic app-usage`, `multi` and `commands`. Two changes are visible to a script:

- A job that passes `--out-file` and reads stdout now reads **nothing**, because the payload goes to the file it asked for.
- A job that passes `--select` or `--compact` and parses whole rows now receives narrowed rows.

Two commands are deliberately exempt, and neither is an oversight: the `--yes` preview tables on `pro bulk` and on the bulk-targeting device actions stay a **table whatever `-o` says**, and do not follow `--out-file` into the data file. Their contract is a preview on stdout with the mutation log on stderr, so a format switch meant for the payload must not reshape the thing you are being asked to confirm.

Two commands do not render through the global `-o` and still honour the projection flags now. `pro group-tools export` renders through its own `--format` (`yaml` or `json`); a `multi` aggregation captures each profile's output and re-renders it one section per merged key. Both used to parse `--field`, list it under Global Flags and discard it — a `multi` aggregation applies it per section, the way a `pro report` section does.

## Table

Best for interactive use: curated column selection, status indicators, and relative timestamps.

```
$ jamf-cli pro computers list -o table
RESULTS (4 total)

 ID   NAME              ISMANAGED   SERIALNUMBER   LASTCONTACTDATE
──────────────────────────────────────────────────────────────────
 36   MacBook Pro 16    ● true      C02X1234       just now
 42   iMac Office       ● true      C02Y5678       5h ago
 71   MacBook Air       ○ false     C02Z9012       3d ago
 99   Mac mini Server   ● true      C02W3456       Sep 15, 2025 2:30 PM
```

Protect commands produce the same table format:

```
$ jamf-cli protect plans list -o table
RESULTS (3 total)

 NAME             LOGLEVEL   AUTOUPDATE   ACTIONCONFIG      TELEMETRY
───────────────────────────────────────────────────────────────────────
 Default Plan     warn       ● true       Standard Alerts   Standard
 Test Plan        info       ○ false      Verbose Alerts    Full
 Minimal Plan     error      ● true       Standard Alerts   Minimal
```

### Detail view for single objects

Since v1.19.0, a single-object response (e.g. a `get`) rendered in table mode is shown as a vertical `FIELD` / `VALUE` layout instead of an unreadable one-row table:

```
$ jamf-cli pro buildings get 12
FIELD          VALUE
─────────────────────────────
 id            12
 name          HQ — London
 streetAddress 1 Finsbury Avenue
 city          London
```

Arrays still render as tables even when they contain a single element. The detail view applies only to a single object response.

### Smart columns

By default, the table shows a curated set of columns: `id`, `name`, status fields (`isManaged`, `enrolled`, etc.), `serialNumber`, and date columns. Use `--wide` / `-w` to show all columns.

Column display priority:
1. `id`, `name` (always first)
2. Status-like columns (`isManaged`, `supervised`, `enrolled`, etc.)
3. Key identifiers (`serialNumber`, `osVersion`, `model`)
4. Date columns (`lastContactDate`, `lastReportDate`)

### Relative timestamps

Date columns within 30 days are shown as relative times:

| Age | Display |
|-----|---------|
| < 1 minute | `just now` |
| < 1 hour | `5m ago` |
| < 1 day | `3h ago` |
| < 1 week | `2d ago` |
| < 30 days | `1w ago` |
| ≥ 30 days | `Sep 15, 2025 2:30 PM` |

In `--wide` mode, all dates are shown as absolute timestamps.

### Status indicators

The table renders boolean and status-like fields with colored symbols:

| Symbol | Color | Meaning | Example values |
|--------|-------|---------|----------------|
| `●` | green | Active/positive | `true`, `managed`, `enrolled`, `active`, `enabled`, `healthy` |
| `○` | dim | Inactive/negative | `false`, `unmanaged`, `unenrolled`, `inactive`, `disabled` |
| `◐` | yellow | Pending/warning | `pending`, `unknown`, `warning` |
| `●` | red | Error/critical | `error`, `failed`, `critical`, `unhealthy` |

### Color control

Disable colors with `--no-color`, by setting the `NO_COLOR` environment variable (any value; see [no-color.org](https://no-color.org)), or by redirecting stdout (colors are auto-disabled for non-TTY output). The `--out-file` flag also disables colors.

## JSON

Pretty-printed with 2-space indentation, for scripting and piping to `jq`:

```bash
# Get all computer names
jamf-cli pro computers list -o json | jq '.[].name'

# Find computers with old OS versions
jamf-cli pro computers list -o json | jq '.[] | select(.operatingSystemVersion < "15")'

# Count managed devices
jamf-cli pro computers list -o json | jq '[.[] | select(.isManaged == true)] | length'
```

### An empty list prints `[]`, never `null`

A collection with nothing in it renders as an empty JSON array, so a `jq` pipeline behaves the same whether the tenant has objects or not:

```bash
$ jamf-cli security ztna-gateways list -o json
[]
```

This was not always true, and the failure was tenant-dependent. The Pro, Platform and Security Cloud generators all aggregate paginated results into a slice, and an uninitialised Go slice marshals to `null`, so `list --all` on Jamf Pro, every Platform list and every Security Cloud list answered `null` on an empty collection while the single-page path answered `[]` for the byte-identical wire response. Anything piping to `jq` then failed with *"Cannot iterate over null"* on the tenants where the collection was empty.

`-o ndjson` is different by design: an empty list prints nothing at all, not an empty array and not a `null` line.

### Table columns come from the first row

A table's (and CSV's, and plain's) column set is the keys of its **first row**. The formatter does not union keys across rows, so a field that only some rows carry is a column only when the first row carries it. `--wide` does not help, since it reads the first row too.

If you are parsing for a field that is optional on the resource, parse `-o json` rather than the table. A concrete instance: `jamf-cli config list` sorted alphabetically, so a single instance profile sorting first used to hide the scope of every platform profile below it. Its `table` / `csv` / `plain` forms now carry `environment-id` and `default` on every row, and, as the deliberate trade, **not** `tenant-id`: environment is the scope level to prefer and tenant the legacy one. `-o json` and `-o yaml` still carry `tenant-id`.

**With `--select` or `--compact` active, the column set is the union across rows instead.** Both flags leave rows heterogeneous — a row keeps a key only where it carried a match — so first-row-decides made a key the first row lacked a column for *no* row:

```bash
# Before v1.29.0 this wrote a `command`-only header, while -o json returned 1376 `api` values
$ jamf-cli commands -o csv --select command,api | head -1
api,command
```

Unioning unconditionally would change every table in the CLI, so it is scoped to the case that needs it. Without a projector the first row still decides, as before.

When `-o json` is active, errors are also emitted as JSON on stdout (see [[Error Handling & Exit Codes]]).

## CSV

Headers on the first row, spreadsheet-ready:

```bash
# Export to file
jamf-cli pro computers list -o csv --out-file fleet-report.csv

# Pipe to other tools
jamf-cli pro computers list -o csv | column -t -s,
```

## YAML

2-space indented YAML output:

```bash
jamf-cli pro computers list -o yaml
```

## Plain

Tab-separated values, no headers. Built for Unix pipelines:

```bash
# Get just the IDs
jamf-cli pro computers list -o plain | cut -f1

# Count managed devices
jamf-cli pro computers list -o plain | awk -F'\t' '$5=="true"' | wc -l

# Feed IDs into another command
jamf-cli pro computers list -o plain | cut -f1 | while read id; do
  jamf-cli pro computers get "$id" -o json
done
```

## NDJSON (v1.22.0+)

`-o ndjson` prints one compact, newline-terminated JSON object per line, with no enclosing `[]`. Unlike `-o json`, a list is never buffered into a single array, so a consumer can process records as they arrive:

```bash
# Stream computers one JSON object per line
jamf-cli pro computers list --all -o ndjson

# Pipe straight into jq without waiting for the whole array
jamf-cli pro computers list --all -o ndjson | jq -c 'select(.isManaged == true)'
```

A `get` (single object) prints exactly one line. An empty list prints nothing at all, not a `null` line. List commands unwrap the API's `{"results": [...]}` envelope, so `-o ndjson` always emits records, never the wrapper.

## Output to File

Use `--out-file` to write output directly to a file instead of stdout. The CLI disables colors.

```bash
jamf-cli pro computers list -o csv --out-file inventory.csv
```

> **`pro backup` and `protect backup` are the exceptions to every `-o` instruction on this page.** Both take `--output` as a destination **directory**, and cobra drops an inherited persistent flag whose name is already taken locally — the shorthand with it — so `-o` does not exist on those two commands at all:
>
> ```
> $ jamf-cli pro backup -o json --output ./backup
> unknown shorthand flag: 'o' in -o        # exit 2
> ```
>
> Use `--format yaml|json`, their own switch for the files they write. This bites hardest through `JAMF_CLI_ARGS`, which is prepended to *every* invocation, so `export JAMF_CLI_ARGS='-o json'` breaks the backup step of an otherwise working pipeline. See [[CI/CD & Scripting#JAMF_CLI_ARGS]].

## Field Extraction

Use `--field` to extract a single field from every object in the JSON response. Output is one value per line, for piping.

```bash
# Get just the IDs
jamf-cli pro buildings list --field id

# Get just the names
jamf-cli pro computers list --field name

# Pipe IDs into another command
jamf-cli pro scripts list --field id | while read id; do
  jamf-cli pro scripts get "$id" -o yaml
done

# Count buildings
jamf-cli pro buildings list --field id | wc -l
```

`--field` works with both array responses (`[{"id":1}, ...]`) and single objects (`{"id":1, "name":"HQ"}`). If the field doesn't exist on an object, that object is silently skipped. Non-JSON responses return an error.

## Field Projection

Two flags narrow output beyond `--field`, for AI agents, token-efficient pipelines, or extracting a few specific paths from a large response. Both are global flags available on all list and get commands.

### `--compact`

Keeps only **high-signal scalar fields** and drops rare noise. As of v1.19.0 it is *semantic* rather than a blunt "drop all nested" filter:

- In a list, it keeps an identity/allowlist of leaf fields (`id`, `name`, etc.) plus any scalar present in **≥ 80% of rows**; fields that appear on only a handful of objects are dropped as noise.
- For a single object, it keeps scalars except a verbose blocklist.

```bash
# High-signal scalars only — smaller payload for agents
jamf-cli pro computers list --all --compact -o json

# Single object, minus verbose fields
jamf-cli pro computers get --serial C02X1234 --compact -o json
```

To keep a rare field that `--compact` drops, name it with `--select`. `--compact` is ignored when `--field` is also set: `--field` already reduces to a single value per object.

### `--select`

Projects output to a specific set of dot-path fields. Multiple fields are comma-separated.

```bash
# ID and name only
jamf-cli pro computers list --all --select id,general.name -o json

# ID, serial, and OS version
jamf-cli pro computers list --all --select id,hardware.serialNumber,operatingSystemVersion -o json

# Works on any resource
jamf-cli pro scripts list --select id,name,categoryId -o json
```

Dot-path notation follows JSON key nesting (`general.name` → `{"general": {"name": "..."} }`). Fields not present on an object are silently skipped. `--select` is ignored when `--field` is also set. A blank or whitespace-only path is dropped, so `--select "$FIELDS"` with `FIELDS` unset leaves the output unprojected rather than rendering wider than `--wide`.

### Both flags narrow rows for every column format

`--select` and `--compact` keep the value's own structure under `json`, `yaml`, `ndjson`, `xml` and `raw`, and project it into columns for everything else. The polarity matters because the format string is never normalised: the CLI takes the `--output` value verbatim, so `-o Table` is not `table`. Anything the renderer does not recognise renders as a table, which is why the **column** shape is the default and the five structure-rendering formats are the ones named. A command matching `"table"` exactly therefore handed its wide shape to a table renderer — which is how `config list -o Table` came to drop a column that `config list -o table` shows.

### A projection that matches nothing says so

```bash
$ jamf-cli commands -o table --select nosuchfield
--select nosuchfield matched no field in 1757 row(s)

$ jamf-cli commands --field nosuchfield
--field nosuchfield matched no field in 1757 row(s)
```

Neither `--quiet` nor `--no-hints` silences those lines, because a miss produces no output at all under `table`, `csv`, `plain` and the single-object detail view, so nothing else distinguishes a wrong field name from an empty result. A projection that matches nothing in any row now renders nothing; it used to print a row count above a blank header.

The large-result hint is withheld while either flag is active — it recommended more of the flag that had just emptied the output. And `--select` bypasses the table's default-column heuristic, so a named field renders without `--wide`.

## XML

Classic API commands (`classic-*`) return pretty-printed XML by default, the native wire format for these endpoints. You can also request XML explicitly:

```bash
# Default for Classic API — pretty-printed XML
jamf-cli pro classic-policies get 100

# Equivalent explicit form
jamf-cli pro classic-policies get 100 -o xml

# Convert to JSON instead
jamf-cli pro classic-policies get 100 -o json

# Table view
jamf-cli pro classic-policies list -o table
```

> **Note:** XML output is only available on Classic API commands. Modern API commands (`computers`, `scripts`, `buildings`, etc.) always return JSON by default.

## Raw

`-o raw` outputs exact bytes from the API: no pretty-printing, no conversion. Useful when you need the wire response verbatim:

```bash
# Write exact API response to file
jamf-cli pro classic-policies get 100 -o raw > policy.xml

# Pipe to xmllint or another tool
jamf-cli pro classic-policies get 100 -o raw | xmllint --format -
```

Unlike `-o xml`, raw output is not reformatted: the indentation and line breaks are whatever the server returned.

## Spinner Animation

During API requests, the CLI displays a braille spinner animation (`⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏`) on stderr. The spinner:

- Only appears when stderr is a TTY
- Is suppressed by `--quiet` or `--verbose`
- Is suppressed by the `NO_COLOR` environment variable or `--no-color` flag
- Does not interfere with stdout output

## Advisory Hints (v1.18.0+)

When a list returns **50 or more** results, the CLI prints a one-line advisory hint to **stderr** suggesting how to narrow the output:

```
hint: 137 results returned. Narrow with --select=<fields>, --compact, or command-specific filter flags.
```

The hint is informational only: it goes to stderr and never touches stdout, so it's safe alongside machine-parseable output. It fires for `json`, `csv`, and `yaml` output, and is skipped for `table` (which already shows a row count) and below the 50-result threshold.

Suppress it with the `--no-hints` flag or the `JAMF_CLI_NO_HINTS` environment variable:

```bash
jamf-cli pro computers list --no-hints
export JAMF_CLI_NO_HINTS=1        # suppress for the whole session
```

`--no-hints` is narrower than `--quiet`: it silences only the advisory hint while keeping the spinner and progress output. `--quiet` suppresses the hint too (along with all other non-error output).

> **Since v1.26.0:** the once-a-day "new jamf-cli release" notice counts as an advisory hint, so `--no-hints`, `JAMF_CLI_NO_HINTS`, and `--quiet` all suppress it as well. It also never fires unless both stdout and stderr are terminals. See [[Configuration & Profiles#Release Update Notice (v1.26.0+)]] for its own opt-outs.

## Verbose Mode

Verbose is a **count flag**: repeat to add detail. Three levels (added in v1.14.0):

| Flag | Shows |
|------|-------|
| `-v` | Request/response lines (`-->` / `<--`) |
| `-vv` | `-v` + request and response headers |
| `-vvv` | `-vv` + request and response bodies |

```
--> GET https://jamf.company.com/api/preview/computers
<-- 200 200 OK
```

### Retries are labelled

A retried request carries the attempt number and how long the CLI waited, so a slow call is distinguishable from a retry sequence:

```
--> GET https://eu.api.jamfcloud.com/sso/v1/connections
<-- 502 502 Bad Gateway
--> GET https://eu.api.jamfcloud.com/sso/v1/connections (retry 1, waited 1.4s)
<-- 502 502 Bad Gateway
--> GET https://eu.api.jamfcloud.com/sso/v1/connections (retry 2, waited 2.5s)
```

Without the label, a bounded backoff ladder came out as N identical request/response pairs with no timing and read as the CLI hanging. A repeat is only labelled a retry when the *previous* attempt failed, so a command that re-issues one request (a poll, or a `--name` lookup followed by a list of the same collection) is not mislabelled. This applies to requests through the Platform gateway (Platform API commands and the gateway-served Jamf Security Cloud commands).

> **Note:** Verbose output goes to **stderr** so it does not interfere with machine-parseable stdout. Bodies at `-vvv` are **redacted for credentials**: a field whose name contains `password`, `passphrase`, `secret`, `client_secret`, `api-key`, `private-key`, `encryption-key`, `recovery-key`, `signing-key` or `service-token` has its value replaced with `[REDACTED]`, across all three encodings the CLI logs (JSON, form-encoded, and Classic XML), on requests and responses alike, so the OAuth token exchange and a Classic read of a distribution point or SMTP server are both safe to log. Redaction is field-name based, though, so still use `-vvv` sparingly: a body can carry sensitive data in fields that are not named like a credential.
