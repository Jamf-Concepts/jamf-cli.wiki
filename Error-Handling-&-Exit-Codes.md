# Error Handling & Exit Codes

## Exit Codes

| Code | Name | Meaning |
|------|------|---------|
| 0 | `success` | Command completed successfully |
| 1 | `general` | General error (network failure, unexpected error) |
| 2 | `usage` | Invalid usage (bad flags, missing required args) |
| 3 | `authentication` | Authentication failed (invalid credentials, expired token) |
| 4 | `not_found` | Resource not found |
| 5 | `permission_denied` | Insufficient privileges |
| 6 | `rate_limited` | Rate limited by server |
| 7 | `partial_failure` | A batch operation partially succeeded — some items succeeded and some failed |
| 8 | `unsupported` | Refused by policy — the command is real and correctly invoked, but the resolved credentials cannot reach the API that serves it |

## Partial Failure (exit 7)

Since v1.19.0, batch operations that touch many objects distinguish a *partial* failure from a *total* one. When some items succeed and some fail, the command returns exit code **7** (`partial_failure`) and reports per-item counts, rather than collapsing to a generic error. A total failure still propagates the underlying error code (e.g. 3, 5).

Commands that emit exit 7:

- `pro bulk` operations (group membership, policy enable/disable, MDM send-command)
- `pro backup` (some objects export, some fail)
- generated `bulk-delete` (`--from-file` / `--group`) — now continues past per-item failures, tallies results, then returns 7

Pass `--allow-partial-failure` to downgrade a partial failure to a warning and exit `0` — useful in pipelines where best-effort completion is acceptable:

```bash
# Best-effort: don't fail the script if a few items error
jamf-cli pro backup --output ./backup --allow-partial-failure
```

## Refused by Policy (exit 8)

Exit code **8** (`unsupported`) means the command is real and correctly invoked, but the API that serves it is not reachable with the credentials that were resolved. It is deliberately *not* exit 2: exit 2 is also every cobra flag error, every unknown subcommand, a missing URL, missing credentials, a profile still naming the retired pre-GA gateway host, and the tenant/environment scope conflict — so before exit 8 existed a wrapper script could not tell "refused by policy on this credential" from "you invoked it wrong", which is exactly the distinction a pipeline needs in order to degrade instead of fail. It is not exit 4 either: a script iterating commands treats 4 as "no such object, carry on" and would swallow it.

Both directions are refused, and both are refused **before any request is sent** — including before the token exchange, so it fires on invalid credentials too:

- **A Jamf Pro or Classic command on a gateway profile**, when the endpoint is outside the Jamf Platform gateway's published API. The gateway's answer for a path it does not route is `403 BAD_PERMISSIONS`, byte-identical to a missing API-role privilege, so the operator would otherwise go hunting for a grant that cannot help.
- **A Platform-only command on an instance profile.** The message names the command, the resolved auth method, where the credentials came from, and `jamf-cli platform setup`.

Both checks key on the **resolved auth method**, not on a profile, so env-var credentials in CI behave identically to a named profile — see [[CI/CD & Scripting#Authentication in CI]].

The refusal is not confined to niche administrative endpoints. It reaches everyday device actions: `POST /v2/mdm/commands` is absent from the published surface, so all 16 MDM subcommands under `pro mobile-devices` (`lock`, `restart`, `shutdown`, `enable-lost-mode`, `clear-passcode`, …) and 8 under `pro computers-inventory` (`lock`, `restart`, `set-recovery-lock`, …) are refused on a gateway profile. The remedy for those is a second `oauth2` or `token` profile pointed straight at the Jamf Pro instance.

Where a replacement ships in the same binary, the refusal names it — currently only `pro static-computer-groups`, whose replacement is `pro computer-groups-static-groups` (the v3 endpoint the gateway publishes, where the refused command is the withdrawn v2). The same sentence appears in that command's `--help`.

### Listing what is refused

The command catalog carries the verdict, so you can check before running anything. No auth needed:

```bash
# Every refused command, with the evidence behind the verdict
jamf-cli commands -o json | jq -r '.[] | select(.gateway=="unserved") | .command + "\t" + .gatewayBasis'

# Just the count
jamf-cli commands -o json | jq '[.[] | select(.gateway=="unserved")] | length'
```

`gatewayBasis` is `unpublished` (absent from the gateway's published API — it may still answer today, transitionally) or `probe` (a recorded wire probe found no route at all). `gatewayDetail` spells out which published spec version declared what. See [[Platform API GA Migration]] for the full refused-command list.

### `JAMF_CLI_ALLOW_UNPUBLISHED`

Setting `JAMF_CLI_ALLOW_UNPUBLISHED` to a true value downgrades an **unpublished** refusal to a warning on stderr and sends the request anyway:

```bash
JAMF_CLI_ALLOW_UNPUBLISHED=1 jamf-cli pro policy-properties policy-properties -o json
```

- Value-parsed with Go's `strconv.ParseBool`, the same as `JAMF_CLI_NO_HINTS`, so `JAMF_CLI_ALLOW_UNPUBLISHED=0` leaves the refusal in place — a CI runner that exports the variable unconditionally can switch it off without unsetting it.
- Honoured for `unpublished` refusals only. A `probe`-basis endpoint has no route to reach, so allowing it buys a 403 and nothing else.
- **Neither `--quiet` nor `--no-hints` silences the warning.** That is deliberate: a workflow depending on a transitional route should say so on every invocation, because being told is the whole of what the escape hatch trades away.

Treat it as a stopgap for one job while you move the workflow onto an instance profile — not a mode to settle a profile into. The gateway routes some endpoints its published API omits, that is transitional, and when the route goes the failure arrives as a bare `403 BAD_PERMISSIONS` with nothing saying a withdrawal caused it.

## HTTP Status Mapping

The CLI maps HTTP error responses to specific exit codes:

| HTTP Status | Exit Code | Description |
|-------------|-----------|-------------|
| 401 Unauthorized | 3 (`authentication`) | Invalid or expired credentials |
| 403 Forbidden | 5 (`permission_denied`) | Account lacks required API privileges |
| 404 Not Found | 4 (`not_found`) | Requested resource does not exist |
| 429 Too Many Requests | 6 (`rate_limited`) | Server throttling requests |
| Other 4xx/5xx | 1 (`general`) | Generic server error |

A **Platform API command's 403 also maps to exit 5.** Platform commands go through the platform SDK rather than the CLI's own HTTP client, so they used to return the SDK's error untouched and exit 1 — the generic code — on the one failure that has a specific remedy. Only 403 is remapped; the SDK's other errors are left as they are.

## What a 403 Tells You

A 403's hint names the permission the request wanted, **in the vocabulary of the API that answered**. There are two, they are independent sets, and neither converts to the other:

| Served by | Vocabulary | Granted in |
|---|---|---|
| A Jamf Pro instance (`oauth2` / `token` profile) | API-role privileges spelled as prose — `Read Categories`, `Delete Accounts` | Jamf Pro, on the API role |
| The Jamf Platform gateway (`platform` profile) | Capability permissions — `categories:read`, `device-groups:delete` | Jamf Account, when the API integration is created |

The GA consolidation folded several Jamf Pro privileges into one capability, and Jamf Account no longer offers the old names at all — so printing the wrong vocabulary sends an operator to a console where the grant it names does not exist. The choice follows the **request** rather than the command, because a hand-written command that fans out over dozens of endpoints carries one annotation for the whole batch while only the request knows which endpoint was refused.

For a gateway 403 the CLI renders the capability as the **section and permission name Jamf Account's picker actually prints**, with the slug in parentheses:

```
device-groups:read  →  Inventory > Device groups: Read (device-groups:read)
```

That matters because the picker is a searchable list of named permissions with a checkbox per action and shows the slug nowhere, and the names differ enough from the slugs that guessing fails (`computer-inventory-collection-settings` is *"Device inventory collection settings"*).

Both forms are also in the command catalog, so an integration can be sized before provoking a single 403:

| Catalog field | Contents |
|---|---|
| `privileges` | Jamf Pro API-role names for a Pro command; the capability slugs for a Platform command (its own vocabulary is already capabilities) |
| `gatewayPrivileges` | The capability slugs the gateway requires for a Pro or Classic endpoint |
| `gatewayPermissions` | The same requirement in Jamf Account's own words, slug included |

```bash
jamf-cli commands -o json | jq '.[] | select(.command=="pro categories delete")
  | {privileges, gatewayPrivileges, gatewayPermissions}'
```

Absent fields mean "no requirement recorded", not "needs none": Classic commands carry no Jamf Pro privilege data, hand-written commands send no single endpoint, 44 Jamf Pro endpoints are unauthenticated and declare nothing, and a refused endpoint declares no gateway scope (the published spec declares no scope for what it does not publish). A `--name`, `--serial` or `--udid` lookup also resolves the identifier through the resource's collection, so those invocations additionally need its read permission. See [[CLI Patterns#Required privileges and destructive markers (v1.22.0+)]].

### A platform 403 splits two ways

A 403 from the gateway carrying the structured code `OWNERSHIP_FORBIDDEN` is **not** a permissions problem: it means the scope header does not match the level the credential was minted at — an environment ID sent for a tenant-scoped integration, or the reverse. The grants are already correct and the fix is one line of the profile, so the CLI says that instead of rendering the permissions hint, and points at `jamf-cli config list` (which shows the scope) and `jamf-cli config path`.

It deliberately does **not** name a *correct* level. A gateway token is opaque and carries an empty scope, so nothing client-side can read which level a credential belongs to — the header is the only signal, and a mismatch is only discoverable by sending it. See [[Platform API GA Migration]] for the three scope levels.

### A CDN/WAF refusal is reported as one

The GA gateway sits behind CloudFront, and its WAF refuses some requests before Jamf ever sees them. That used to surface as `permission denied (HTTP 403)` with a full HTML error page dumped into the message and a hint about API roles — wrong twice over, since the credential is fine and no role change helps. It is now recognised and reported as an edge block:

```
request blocked at the Jamf gateway edge (HTTP 403), before it reached Jamf
hint: This is the gateway's CDN/WAF, not Jamf and not your API privileges, so no role change will help. …
```

Known triggers: the string `file://` anywhere in a request body (a legitimate value in some Classic payloads — a dock item's path is exactly where it belongs), `.pkg` upload content, and a burst of writes. The response cannot say which rule fired, so the hint names all of them. There is no client-side workaround; retry a single request cold and report it to Jamf. In particular, **a `.pkg` upload through a gateway profile is currently refused — upload through an instance profile instead.**

### The gateway response-side note

When a Pro or Classic request through a gateway profile comes back 403 with `BAD_PERMISSIONS` in the body, or with Tyk's bare `404 page not found`, a note is **appended** to the hint explaining that the endpoint may not be served through the gateway and that the remedy is an instance profile.

It is appended and never substituted, deliberately: both statuses can legitimately mean what they normally mean — a 404 for an ID that really is gone, a 403 for a role that really is short a privilege — so a false positive costs one extra sentence rather than a confidently wrong exclusive answer. Most such requests never reach the wire at all, because the pre-flight refusal above catches them first; this half exists for the fan-out commands (`pro overview` makes ~41 calls, `pro backup` and `pro diff` more) that carry one annotation for a whole batch.

## Structured JSON Errors

When `-o json` is active, errors are emitted as JSON **on stdout** instead of plain text on stderr. This keeps `jq` pipelines and AI agent integrations working even on failure.

```json
{
  "error": "authentication",
  "message": "authentication failed (HTTP 401)",
  "exitCode": 3,
  "exitCodeName": "authentication",
  "hint": "Check your credentials with: jamf-cli config validate"
}
```

Fields:

| Field | Always present | Description |
|-------|----------------|-------------|
| `error` | yes | Exit-code name: `general`, `usage`, `authentication`, `not_found`, `permission_denied`, `rate_limited`, `partial_failure`, `unsupported` |
| `message` | yes | Human-readable error text |
| `exitCode` | yes | Numeric exit code (matches `$?`) |
| `exitCodeName` | yes | Same value as `error`, included for clarity |
| `hint` | when available | Actionable remediation suggestion (since v1.19.0) |
| *(structured details)* | when available | Extra keys flattened into the envelope — e.g. `succeeded` / `failed` counts on a `partial_failure` |

Non-JSON output formats retain the default behavior (plain text on stderr). For human output, the remediation hint is printed as a separate `hint:` line on stderr.

## Usage Errors and Suggestions

Since v1.19.0 the CLI classifies bad invocations as usage errors (exit `2`) and suggests the nearest valid token. An unknown flag adds a separate `hint:` line on stderr:

```
$ jamf-cli pro computers list --fld id
unknown flag: --fld
hint: did you mean --field?
```

An unknown command or subcommand surfaces cobra's suggestion inline:

```
$ jamf-cli pro buildings lst
unknown command "lst" for "jamf-cli pro buildings"

Did you mean this?
	list
```

This applies to unknown flags, unknown commands, and unknown subcommands on any command group (a bare group invocation still just prints help). All of these exit `2`, so the exit code and the JSON envelope agree — when `-o json` is active (including the auto-resolved default for piped output) the same failure is emitted as the structured envelope on stdout.

## HTTP Retry Logic

The CLI automatically retries failed requests with exponential backoff:

| Attempt | Delay |
|---------|-------|
| 1st retry | 1 second |
| 2nd retry | 2 seconds |
| 3rd retry | 4 seconds |

Retries occur for:
- **Network errors** — connection refused, timeout, DNS failure
- **429 Too Many Requests** — respects `Retry-After` header when present

After 3 retries:
- Network errors → exit code 1 (`general`)
- Rate limiting → exit code 6 (`rate_limited`)

Non-retryable errors (401, 403, 404, other 4xx) fail immediately without retrying.

## Using Exit Codes in Scripts

```bash
#!/bin/bash

# Check exit code directly
jamf-cli pro computers get 42 -o json --no-input > /tmp/computer.json 2>/dev/null
case $? in
  0) echo "Success" ;;
  3) echo "Auth failed — run: jamf-cli config validate" ;;
  4) echo "Computer 42 not found" ;;
  5) echo "Permission denied — the hint names the exact privilege or permission" ;;
  6) echo "Rate limited — wait and retry" ;;
  8) echo "Refused by policy — this credential cannot reach the API serving that command" ;;
  *) echo "Unexpected error" ;;
esac

# Guard clause pattern
jamf-cli pro computers get 42 -o json --no-input > /tmp/computer.json 2>/dev/null || {
  echo "Failed to fetch computer (exit code $?)"
  exit 1
}

# JSON error handling
result=$(jamf-cli pro computers get 42 -o json --no-input 2>/dev/null)
if [ $? -ne 0 ]; then
  echo "$result" | jq -r '.message'
  exit 1
fi
```

## Error Messages

Error messages include actionable suggestions where possible:

| Error | Suggestion |
|-------|-----------|
| `authentication failed (HTTP 401)` | `Check your credentials with: jamf-cli config validate` |
| `permission denied (HTTP 403)` | On an instance: the API-role privileges the request needed, by name. On a gateway profile: the Jamf Account permissions, in the picker's own words |
| `request blocked at the Jamf gateway edge (HTTP 403)` | Names the known CDN/WAF triggers and says no role change will help |
| `... is not part of the Jamf Platform gateway's published API` | Exit 8. Names the replacement command where one ships, otherwise an instance profile |
| `... is served by the Jamf Platform API, which the active credentials do not reach` | Exit 8. `Set one up with jamf-cli platform setup` |
| `resource not found (HTTP 404)` | Shows the method and path that failed |
| `rate limited (HTTP 429)` | `Wait a moment and try again.` |
| `no token configured` | `Provide one via JAMF_TOKEN env var or a config profile` |
| `server URL is required` | `Use --url, JAMF_URL env var, or jamf-cli config add-profile` |
