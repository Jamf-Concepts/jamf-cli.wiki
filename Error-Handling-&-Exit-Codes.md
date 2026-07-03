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

## HTTP Status Mapping

The CLI maps HTTP error responses to specific exit codes:

| HTTP Status | Exit Code | Description |
|-------------|-----------|-------------|
| 401 Unauthorized | 3 (`authentication`) | Invalid or expired credentials |
| 403 Forbidden | 5 (`permission_denied`) | Account lacks required API privileges |
| 404 Not Found | 4 (`not_found`) | Requested resource does not exist |
| 429 Too Many Requests | 6 (`rate_limited`) | Server throttling requests |
| Other 4xx/5xx | 1 (`general`) | Generic server error |

> **Since v1.22.0:** for generated Pro commands whose spec declares `x-required-privileges`, a 403's hint is enriched with the specific privilege name(s) needed — e.g. `the authenticated account lacks the required API privileges; check its API role. Required privilege(s): Delete Accounts`. The same privileges are listed in the `jamf-cli commands -o json` catalog under a `privileges` field (see [[CLI Patterns#Required privileges and destructive markers (v1.22.0+)]]) so you can check requirements before running a command. This enrichment applies to Pro commands only — Classic, Protect, School, and Platform commands don't get the extra hint.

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
| `error` | yes | Exit-code name: `general`, `usage`, `authentication`, `not_found`, `permission_denied`, `rate_limited`, `partial_failure` |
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
  5) echo "Permission denied — check API role privileges" ;;
  6) echo "Rate limited — wait and retry" ;;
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
| `permission denied (HTTP 403)` | `The authenticated account lacks the required API privileges.` |
| `resource not found (HTTP 404)` | Shows the method and path that failed |
| `rate limited (HTTP 429)` | `Wait a moment and try again.` |
| `no token configured` | `Provide one via JAMF_TOKEN env var or a config profile` |
| `server URL is required` | `Use --url, JAMF_URL env var, or jamf-cli config add-profile` |
