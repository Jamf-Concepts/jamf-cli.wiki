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
| 7 | `partial_failure` | A batch operation partially succeeded: some items succeeded and some failed |
| 8 | `unsupported` | Refused by policy: the command is real and correctly invoked, but the resolved credentials cannot reach the API that serves it |

## Partial Failure (exit 7)

Since v1.19.0, a batch operation where some items succeed and some fail returns exit **7** (`partial_failure`) and reports per-item counts. A batch that fails outright propagates the underlying code (e.g. 3, 5).

Commands that emit exit 7:

- `pro classic-computer-groups` / `classic-mobile-device-groups` `add-members` and `remove-members`, `pro classic-policies enable` and `disable`, and the deprecated `pro bulk` operations they replace
- the `pro computer-inventory` and `pro mobile-devices` device actions (v1.33.0+), when some devices succeed and some fail or some `--list-file` lines do not resolve; they exited 1 before
- `pro backup` (some objects export, some fail)
- generated `bulk-delete` (`--list-file` / `--group`), which continues past per-item failures, tallies results, then returns 7
- `dashboard` (v1.31.0+), where some report sections collected and some failed. The report is still written, and carries an in-HTML banner naming what is missing. A product the credential cannot reach at all is omitted rather than failed, and exits 0. See [[Fleet Dashboard]]

Pass `--allow-partial-failure` to downgrade a partial failure to a warning and exit `0`, for pipelines where best-effort completion is acceptable:

```bash
# Best-effort: don't fail the script if a few items error
jamf-cli pro backup --output ./backup --allow-partial-failure
```

## Refused by Policy (exit 8)

Exit **8** (`unsupported`) means the command exists, your invocation is valid, and the API that serves it is out of reach of the credentials that were resolved.

Exit 8 has its own code so a wrapper can tell a policy refusal from the two neighbouring answers. Exit 2 covers every cobra flag error, every unknown subcommand, a missing URL, missing credentials, a profile still naming the retired pre-GA gateway host, and the tenant/environment scope conflict. Exit 4 is what a script iterating commands reads as "no such object, carry on". Key a pipeline on 8 to degrade on a refusal while it still treats 2 as a bad invocation and 4 as a missing object.

The CLI refuses both directions **before sending a request**, including before the token exchange, so the refusal fires on invalid credentials too:

- **A Jamf Pro or Classic command on a gateway profile**, when the endpoint sits outside the Jamf Platform gateway's published API. The gateway answers an unrouted path with `403 BAD_PERMISSIONS`, byte-identical to a missing API-role privilege, which sends an operator hunting for a grant that cannot help.
- **A Platform-only command on an instance profile.** The message names the command, the resolved auth method, where the credentials came from, and `jamf-cli platform setup`.

Both checks key on the **resolved auth method**, so env-var credentials in CI behave as a named profile does. See [[CI/CD & Scripting#Authentication in CI]].

In v1.33.0 the refusal reached everyday device actions, because `POST /v2/mdm/commands` was absent from the published surface: 18 MDM subcommands under `pro mobile-devices` and `pro computer-inventory`, of 53 refused entries. **v1.34.0 serves them all**, since the gateway now publishes that path, and refuses 36 entries. Against a gateway credential the device actions need `destructive-device-actions:execute`, `device-actions:execute`, `local-admin-passwords:execute` and `recovery-lock:execute`, and answer 403 `BAD_PERMISSIONS` without them. What is still refused is mostly the API-role, API-integration and authentication endpoints, for which you keep a second `oauth2` or `token` profile pointed at the Jamf Pro instance. See [[Platform API GA Migration]].

A refusal names its replacement where one ships in the same binary: in the runtime message, in that command's `--help`, and as `gatewaySuccessor` in the catalog. No refused command names a successor today, so each refusal points at an instance profile.

### Listing what is refused

The command catalog carries the verdict, so you can check before running anything. No auth needed:

```bash
# Every refused command, with the evidence behind the verdict
jamf-cli commands -o json | jq -r '.[] | select(.gateway=="unserved") | .command + "\t" + .gatewayBasis'

# Just the count
jamf-cli commands -o json | jq '[.[] | select(.gateway=="unserved")] | length'
```

`gatewayBasis` is `unpublished` (absent from the gateway's published API, though it may still answer today, in transition) or `probe` (a recorded wire probe found no route at all). `gatewayDetail` spells out which published spec version declared what, and is derived from the two recorded versions rather than written by hand: in this build the gateway publishes **Jamf Pro API 11.33.0 and Classic API 11.32.0**, so a Classic refusal carries the "which trails the Pro API's version" caveat again, as in `Not declared by the gateway's Jamf Pro Classic 11.32.0, which trails the Pro API's version.` The two matched in v1.33.0. See [[Platform API GA Migration]] for the full refused-command list.

### `JAMF_CLI_ALLOW_UNPUBLISHED`

Setting `JAMF_CLI_ALLOW_UNPUBLISHED` to a true value downgrades an **unpublished** refusal to a warning on stderr and sends the request:

```bash
JAMF_CLI_ALLOW_UNPUBLISHED=1 jamf-cli pro api-roles list -o json
```

The warning names the endpoint, the published version that omits it, and what happens next:

```
warning: jamf-cli pro api-roles list is not part of the Jamf Platform gateway's published API, and
JAMF_CLI_ALLOW_UNPUBLISHED is set — sending it anyway.
Not declared by the gateway's Jamf Pro 11.33.0.
The gateway routes it today; that is transitional and it will stop answering without notice, at which
point the failure arrives as a bare 403 BAD_PERMISSIONS. This is a stopgap, not a supported mode —
move the workflow onto a Jamf Pro instance profile.
```

- Value-parsed with Go's `strconv.ParseBool`, as `JAMF_CLI_NO_HINTS` is, so `JAMF_CLI_ALLOW_UNPUBLISHED=0` leaves the refusal in place. A CI runner that exports the variable for every job can switch it off without unsetting it.
- Honoured for `unpublished` refusals. A `probe`-basis endpoint has no route to reach, so allowing it buys a 403.
- **Neither `--quiet` nor `--no-hints` silences the warning**, so a workflow depending on a transitional route says so on every invocation.

Treat it as a stopgap for one job while you move the workflow onto an instance profile. Once the route goes, the failure arrives as a bare `403 BAD_PERMISSIONS` with nothing saying a withdrawal caused it.

## HTTP Status Mapping

The CLI maps HTTP error responses to specific exit codes:

| HTTP Status | Exit Code | Description |
|-------------|-----------|-------------|
| 401 Unauthorized | 3 (`authentication`) | Invalid or expired credentials |
| 403 Forbidden | 5 (`permission_denied`) | Account lacks required API privileges |
| 404 Not Found | 4 (`not_found`) | Requested resource does not exist |
| 429 Too Many Requests | 6 (`rate_limited`) | Server throttling requests |
| Other 4xx/5xx | 1 (`general`) | Generic server error |

A **Platform API command's 403 also maps to exit 5**, though those commands travel through the platform SDK instead of the CLI's own HTTP client. The remap covers 403 alone; the SDK's other errors reach you as they are.

## Permissions named in a 403

A 403's hint names the permission the request wanted, **in the vocabulary of the API that answered**. There are two independent sets:

| Served by | Vocabulary | Granted in |
|---|---|---|
| A Jamf Pro instance (`oauth2` / `token` profile) | API-role privileges spelled as prose: `Read Categories`, `Delete Accounts` | Jamf Pro, on the API role |
| The Jamf Platform gateway (`platform` profile) | Capability permissions: `categories:read`, `device-groups:delete` | Jamf Account, when the API integration is created |

The hint follows the **request**, so a hand-written command that fans out over dozens of endpoints names the permission for the endpoint that was refused.

For a gateway 403 the CLI renders the capability as the **section and permission name Jamf Account's picker prints**, with the slug in parentheses:

```
device-groups:read  →  Inventory > Device groups: Read (device-groups:read)
```

Search the picker by that name: it lists named permissions with a checkbox per action and shows the slug nowhere, and the two wordings diverge (`computer-inventory-collection-settings` is *"Device inventory collection settings"*).

Both forms are in the command catalog, so you can size an integration before provoking a 403:

| Catalog field | Contents |
|---|---|
| `privileges` | Jamf Pro API-role names for a Pro command; the capability slugs for a Platform command (its own vocabulary is already capabilities) |
| `gatewayPrivileges` | The capability slugs the gateway requires for a Pro or Classic endpoint |
| `gatewayPermissions` | The same requirement in Jamf Account's own words, slug included |

```bash
jamf-cli commands -o json | jq '.[] | select(.command=="pro categories delete")
  | {privileges, gatewayPrivileges, gatewayPermissions}'
```

An absent field means "no requirement recorded", and says nothing about whether one applies: Classic commands carry no Jamf Pro privilege data, hand-written commands send no single endpoint, 44 Jamf Pro endpoints are unauthenticated and declare nothing, and a refused endpoint declares no gateway scope. A `--name`, `--serial` or `--udid` lookup also resolves the identifier through the resource's collection, so those invocations need its read permission as well. See [[CLI Patterns#Required privileges and destructive markers (v1.22.0+)]].

### A platform 403 splits two ways

A 403 from the gateway carrying the structured code `OWNERSHIP_FORBIDDEN` reports a scope mismatch: the scope header does not match the level the credential was minted at. You sent an environment ID for a tenant-scoped integration, or the reverse. The grants are already correct and the fix is one line of the profile, so the CLI says that in place of the permissions hint and points at `jamf-cli config list` (which shows the scope) and `jamf-cli config path`.

The message names no *correct* level. A gateway token is opaque and carries an empty scope, so the header is the only signal and a mismatch shows up on sending it. See [[Platform API GA Migration]] for the three scope levels.

### A CDN/WAF refusal is reported as one

The GA gateway sits behind CloudFront, and its WAF refuses some requests before the gateway sees them. The CLI recognises the block and reports it:

```
request blocked at the Jamf gateway edge (HTTP 403), before it reached Jamf
hint: This is the gateway's CDN/WAF, not Jamf and not your API privileges, so no role change will help. …
```

Known triggers: the string `file://` anywhere in a request body (a legitimate value in some Classic payloads, where a dock item's path belongs), `.pkg` upload content, and a burst of writes. The response cannot say which rule fired, so the hint names all three. There is no client-side workaround; retry a single request cold and report it to Jamf Support. In particular, **a `.pkg` upload through a gateway profile is refused today; upload through an instance profile instead.**

### The gateway response-side note

A Pro or Classic request through a gateway profile that comes back 403 with `BAD_PERMISSIONS` in the body, or with Tyk's bare `404 page not found`, picks up a note on the hint: the endpoint may not be served through the gateway, and the remedy is an instance profile.

The note is appended to the existing hint, because both statuses carry ordinary meanings too (a 404 for an ID that is gone, a 403 for a role short a privilege). Most such requests never reach the wire, since the pre-flight refusal above catches them; this half covers the fan-out commands (`pro overview` makes ~41 calls, `pro backup` and `pro diff` more) that carry one annotation for a whole batch.

## Structured JSON Errors

With `-o json` active, errors are emitted as JSON **on stdout** in place of plain text on stderr, which keeps `jq` pipelines and AI agent integrations working on failure.

```json
{
  "error": "authentication",
  "message": "authentication failed (HTTP 401)",
  "exitCode": 3,
  "exitCodeName": "authentication",
  "hint": "run 'jamf-cli config validate', or check JAMF_TOKEN / client credentials"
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
| *(structured details)* | when available | Extra keys flattened into the envelope, e.g. `succeeded` / `failed` counts on a `partial_failure` |

Other output formats keep the default behavior (plain text on stderr), with the remediation hint on its own `hint:` line.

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

This applies to unknown flags, unknown commands and unknown subcommands on any command group (a bare group invocation still prints help). All of these exit `2`, so the exit code and the JSON envelope agree. With `-o json` active (including the auto-resolved default for piped output), the same failure arrives as the structured envelope on stdout, and the `hint:` line becomes the envelope's `hint` field, which is where a CI job reads it.

### Cobra usage errors exit 2 (v1.29.0)

Four classes moved from exit `1` to exit `2`: a missing required flag, a flag group with no member set, a flag group whose mutually exclusive members are set together, and the wrong number of positional arguments. Unknown flags and unknown subcommands already exited `2`.

```
$ jamf-cli pro backup                       # exit 2 since v1.29.0, 1 before
required flag(s) "output" not set

$ jamf-cli pro categories get 1 2           # exit 2
accepts at most 1 arg(s), received 2
```

The scope is wide (48 call sites declare a required flag, 118 declare a flag group, 671 validate an argument count), so **a wrapper that treats exit 1 as a bad invocation has to key on 2 instead.**

### A stray positional is refused (exit 2)

A leaf that documents no positional argument refuses one, so `pro categories list junkarg` and `pro backup /tmp/out` both fail.

```
$ jamf-cli pro categories list junkarg
"jamf-cli pro categories list" takes no positional arguments, but got "junkarg"
hint: run jamf-cli pro categories list --help for the flags it accepts
```

A required flag that is also unset is named in the same message, so `pro diff staging production` still reports `--source` and `--target`. The CLI replaces the value with `<redacted>` when the command registers a credential flag, or when the positional is a `key=value` pair whose key names a credential (a dropped `--set account.password=…`, say), because this message reaches stdout as JSON on a piped run, and from there a CI log. See [[CLI Patterns#A command's positional-argument contract]].

### `pro open` refuses an argument it cannot resolve (exit 2)

`pro open` takes a section name, or an argument that looks like a page path (`policies.html`, `view/...`). Four shapes exit 2, each naming the argument and carrying a hint:

| Shape | Message |
|---|---|
| A name that is neither a section nor a path | `unknown section "ssso"` |
| `--list` passed together with a section | `--list lists every section name and takes no section: drop --list to open "computers"` |
| An argument carrying a URL scheme | `"https://example.com/x" is a URL, not a section: this command opens a page of this Jamf Pro instance` |
| A path holding a `..` segment, in either the literal or the `%2e%2e` spelling | `unknown section "../../etc/passwd"` (the traversal guard rejects it as a path, so it falls through to the name check) |

A near miss names the nearest sections, matched on substring before edit distance:

```
$ jamf-cli pro open api-roles
unknown section "api-roles"

Did you mean this?
	settings/api-roles-and-clients
hint: run "jamf-cli pro open --list" to see every section name, or pass a path such as "policies.html"
```

`--list` with a section is refused rather than silently discarding the argument, because the two ask for different things. See [[CLI Patterns#Opening the web interface (v1.30.0)]].

### A retired pro command name

`pro` resource names come from the Jamf Pro API's own tags and paths: 163 resources became 135, and 100 former names still resolve and print a warning naming the replacement until **2027-03-09**. Neither `--quiet` nor `--no-hints` silences the warning:

```
$ jamf-cli pro icons get 1
warning: `icons` is a deprecated name for `icon` and stops working after 2027-03-09. Use `pro icon`.
{
  "id": 1,
  "url": "https://euw2.ics.services.jamfcloud.com/icon/hash_ff1733d65bba..."
}
```

Four classes an alias cannot cover answer at runtime, in place of cobra's `unknown command`. [[Pro Command Renames]] has the full old→new table.

| Class | Exit | Example, and the hint it carries |
|---|---|---|
| The operation moved with a resource split (48 invocations, both spellings covered; endpoints unchanged) | 2 | `pro policy-properties policy-properties` → `hint: the endpoint is unchanged; run jamf-cli pro policy-properties get` |
| A former leaf that is now a command group, invoked with `-o`/`--output`, `--field`, `--select` or `--out-file` | 2 | `pro csa token -o json` → `hint: run jamf-cli pro csa token get` |
| A verb whose meaning moved under a retired spelling | 2 | `pro enrollment-customization-panels update 1 2` → `hint: run jamf-cli pro enrollment-customization ldap-update` |
| A withdrawn name, with no replacement to name | **1** | `pro servers` → `` `pro servers` no longer exists: `/settings/issueTomcatSslCertificate` was an unversioned legacy endpoint with no replacement in the versioned API `` |

The three former leaves are `pro csa token`, `pro local-admin-password settings` and `pro managed-software-updates-plans feature-toggle`; a bare invocation of one prints help and exits 0, as any group parent does, and a typo beneath one is unchanged.

The three withdrawn names are `pro servers`, `pro remote-administration-configurations` and `pro redeploy-jamf-management-frameworks`. Code against the exit codes in that column: 2 says there is an invocation to correct, and 1 says there is not. The last of the three names `pro computer-inventory redeploy-framework` in its message, as a different command with a different shape.

All four refusals retire with the aliases on 2027-03-09.

### `--file` is now `--from-file`

`--file` is gone on Platform and Security Cloud writes; the flag is `--from-file` across all four products. No compatibility alias exists, so the old spelling is an unknown flag, with the replacement named in the hint and in the envelope:

```bash
$ jamf-cli security ztna-gateways create --from-file gateway.yaml -o json
{
  "error": "usage",
  "exitCode": 2,
  "exitCodeName": "usage",
  "hint": "did you mean --from-file?",
  "message": "unknown flag: --file"
}
```

The hint is looked up per command, so it also runs the other way: `--from-file` typed at one of the 11 multipart uploads points back at `--file`.

## HTTP Retry Logic

The CLI retries failed requests with exponential backoff:

| Attempt | Delay |
|---------|-------|
| 1st retry | 1 second |
| 2nd retry | 2 seconds |
| 3rd retry | 4 seconds |

Since v1.32.0 the CLI retries a Jamf Pro request according to whether it reached the server:

| Failure | Retried |
|---|---|
| Never sent (connection refused, DNS, TLS, a dead pooled connection) | Yes, any method |
| Sent, then timed out | A read: up to `--timeout-retries` times (v1.40.0+). A write: never. See [Timeouts](#timeouts-v1400) |
| Sent, then failed otherwise (connection reset) | `GET`, `HEAD` and `OPTIONS` only |
| **429 Too Many Requests** | Yes; respects the `Retry-After` header when present. The gateway sends none, so on a gateway profile the client waits for `x-ratelimit-reset` and paces its own requests (v1.34.0) |

Protect and School follow the same rule since v1.35.0. Before, one 502 on a create could make four objects. A School `POST`, `PUT` or `DELETE` and a Protect GraphQL `mutation` are sent once: after a 5xx the server's status and body come back, and after a connection reset the error says the write may have been applied. Reads are still retried, a 429 is retried for any request, and these clients never retry a timeout. A `Retry-After` wait is capped at 60 seconds on these clients and on the Jamf Pro client, and a negative value on the Pro client falls back to the normal backoff.

A write that fails after it was sent carries the hint `the request reached the server and may have been applied — check the object's current state before retrying`. The CLI treats `PUT` as unsafe to re-send: a smart group `PUT` recalculates membership inside the request. A timeout and a gateway `504` count as the same error, and a paginated walk answers either by halving its page (see [[CLI Patterns#Pagination]]). A `504` on a Jamf Pro `GET`, `HEAD` or `OPTIONS` outside a paginated walk is retried with backoff. A write's `504` is never retried. A timeout or `504` on a read ends with a `hint` (v1.38.0+) that names only the narrowing flags the command declares: `--page-size`, `--section` or `--filter`. A command with none of them, such as a single-object `get`, says so and suggests no flag.

After 3 retries:
- Network errors → exit code 1 (`general`)
- Rate limiting → exit code 6 (`rate_limited`)

Non-retryable errors (401, 403, 404, other 4xx) fail without retrying.

### Timeouts (v1.40.0+)

The CLI bounds how long it waits for the server to start answering. A slow response body is not cut off.

| Setting | Flag / env | Default | Range |
|---|---|---|---|
| Read wait | `--timeout` / `JAMF_CLI_TIMEOUT` | 120s | 10s to 30m, as seconds or a duration (`300`, `5m`) |
| Write wait | follows `--timeout` when longer | 200s | never below 200s |
| Retries of a timed-out read | `--timeout-retries` / `JAMF_CLI_TIMEOUT_RETRIES` | 2 | 0 to 5 |

A `GET`, `HEAD` or `OPTIONS` that times out is sent again 5 seconds later, then 10 seconds after that, with a line on stderr that `--quiet` silences:

```
no answer to GET <url> after 2m0s; sending it again in 5s (retry 1 of 2)
```

At the defaults an unresponsive server takes about six minutes to produce the error. Set `--timeout-retries 0` to fail on the first timeout. A write is never sent again, and a page of an `--all` walk is halved (see [[CLI Patterns#Pagination]]). A value outside the range is a usage error (exit 2).

The flags apply to `pro` and `platform` commands and the gateway-served `security` ones. Protect, School and the Security Cloud Radar commands keep a 60 second limit and ignore them.

## Using Exit Codes in Scripts

```bash
#!/bin/bash

# Check the exit code
jamf-cli pro computers get 42 -o json --no-input > /tmp/computer.json 2>/dev/null
case $? in
  0) echo "Success" ;;
  3) echo "Auth failed: run jamf-cli config validate" ;;
  4) echo "Computer 42 not found" ;;
  5) echo "Permission denied: the hint names the privilege or permission" ;;
  6) echo "Rate limited: wait and retry" ;;
  8) echo "Refused by policy: this credential cannot reach the API serving that command" ;;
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
| `authentication failed (HTTP 401)` | `run 'jamf-cli config validate', or check JAMF_TOKEN / client credentials` |
| `the gateway refused this client ID and secret ...` | Exit 3, from `platform setup`, `config add-profile --auth-method platform` and `config validate --auth` (v1.34.0+). Names the usual causes: an environment or tenant ID entered as the client ID, a gateway URL in another region than the integration's, a revoked public-beta credential |
| `permission denied (HTTP 403)` | On an instance: the API-role privileges the request needed, by name. On a gateway profile: the Jamf Account permissions, in the picker's own words |
| `request blocked at the Jamf gateway edge (HTTP 403)` | Names the known CDN/WAF triggers and says no role change will help |
| `... is not part of the Jamf Platform gateway's published API` | Exit 8. Names the replacement command where one ships, otherwise an instance profile |
| `... is served by the Jamf Platform API, which the active credentials do not reach` | Exit 8. `Set one up with jamf-cli platform setup` |
| `resource not found (HTTP 404)` | `run the matching 'list' command to see valid IDs/names` |
| `rate limited (HTTP 429)` | `retry shortly, or lower batch concurrency` |
| `no token configured` | `Provide one via JAMF_TOKEN env var or a config profile` |
| `server URL is required` | `Use --url, JAMF_URL env var, or jamf-cli config add-profile` |
