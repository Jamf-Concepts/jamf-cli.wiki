# Jamf Security Cloud Commands

Jamf Security Cloud (Radar) commands live under the `security` namespace (alias `sec`). They cover three APIs — device **Risk**, device **Lifecycle**, and **Shared Signals & Events** (SSE) stream configuration. For shared CLI patterns (scaffold, `--set`, dry-run, destructive confirmation), see [[CLI Patterns]].

```
jamf-cli security <resource> <action> [flags]
```

> **Added in v1.23.0.**

## Authentication Model

Unlike Jamf Pro, Protect, and School, Jamf Security Cloud provisions a **separate application ID/secret pair per API**. Each of Risk, Device Lifecycle, and Shared Signals & Events is its own "Security Integration" under **Settings > Security Integrations** in the Radar portal, and the credential you receive is scoped to exactly one API.

`jamf-cli` tracks all three credential pairs independently. Configure whichever you have access to — commands for an unconfigured API fail with a "run `security setup`" hint rather than the whole namespace refusing to start. At least one pair is required.

There is **no per-tenant URL** to configure. All three APIs share Jamf's global production host, and tenancy is carried inside the credentials themselves. (Environment/profile overrides for the host exist in case Jamf ever stands up regional or sandbox hosts — see [[Configuration & Profiles#Jamf Security Cloud]].)

## Aliases

| Command | Alias |
|---------|-------|
| `security` | `sec` |
| `device-lifecycle` | `lifecycle`, `dl` |

## Setup

```bash
# Interactive wizard — prompts for each API's application ID/secret pair
jamf-cli security setup

# Save under a custom profile name (default: "security")
jamf-cli security setup --profile-name radar
```

The wizard prompts for the Risk, Device Lifecycle, and Shared Signals & Events application ID/secret pairs in turn. **Leave an application ID blank to skip that API.** Secrets are stored in the system keychain. See [[Setup Guide#Jamf Security Cloud Quick Start]] for the full walkthrough.

### Setup flags

| Flag | Description |
|------|-------------|
| `--profile-name` | Profile name (default: `security`) |

Credentials are always collected via interactive prompts with hidden input — `security setup` cannot be run with `--no-input`. For CI/CD, use environment variables (see [[Configuration & Profiles#Jamf Security Cloud]]).

## Device Risk (`risk`)

Read and override the calculated risk status of managed devices. Requires the **Risk** API credentials.

```bash
# List device risk status
jamf-cli security risk list

# Narrow to a single device by its guid
jamf-cli security risk list --guid <device-guid>

# Narrow to a single device by its externalId
jamf-cli security risk list --external-id <external-id>

# Override the calculated risk — scaffold, edit, then apply (deviceIds is a list)
jamf-cli security risk override --scaffold > override.json
# ... edit override.json ...
jamf-cli security risk override --file override.json

# Set the scalar fields inline (combine with a body file for deviceIds)
jamf-cli security risk override --set risk=<risk-level> --set source="manual review"
```

### `risk list` flags

| Flag | Description |
|------|-------------|
| `--guid` | Return a single device by its `guid` |
| `--external-id` | Return a single device by its `externalId` |

### `risk override` body

`override` takes a request body (via `--file`, `--set`, or piped stdin). The scaffold:

```json
{
  "deviceIds": [],
  "risk": "",
  "source": ""
}
```

## Device Lifecycle (`device-lifecycle`, `dl`)

Purge devices from Jamf Security Cloud. **Destructive** — requires `--yes` (or an interactive confirmation). Requires the **Device Lifecycle** API credentials.

```bash
# Scaffold, edit (fill externalIds and/or guids), then purge (destructive)
jamf-cli security device-lifecycle purge --scaffold > purge.json
# ... edit purge.json ...
jamf-cli security device-lifecycle purge --file purge.json --yes

# Preview without executing
jamf-cli security dl purge --file purge.json --dry-run
```

### `device-lifecycle purge` body

```json
{
  "externalIds": [],
  "guids": []
}
```

> **Note:** The customer ID is filled in automatically from the Device Lifecycle credentials at request time — it is never user-facing.

## Shared Signals & Events (SSE)

Configure and monitor the Jamf Security Cloud Shared Signals & Events transmitter — an OpenID Shared Signals Framework stream. Requires the **Shared Signals & Events** API credentials.

### Stream configuration (`stream`)

```bash
# Get the current event stream configuration
jamf-cli security stream get

# Create or replace the event stream configuration
jamf-cli security stream update --file stream.json

# Set individual scalar fields
jamf-cli security stream update --set format=<format> --set aud="https://receiver.example.com"

# Print the request-body scaffold
jamf-cli security stream update --scaffold

# Delete the event stream configuration (destructive)
jamf-cli security stream delete --yes
```

The `stream update` scaffold:

```json
{
  "aud": "",
  "delivery": null,
  "events_delivered": [],
  "events_requested": [],
  "events_supported": [],
  "format": "",
  "iss": "",
  "min_verification_interval": 0
}
```

### Stream status (`status`)

```bash
# Get the current stream status
jamf-cli security status get

# Update the stream status
jamf-cli security status update --set status=<status> --set reason="reactivating stream"

# Print the request-body scaffold
jamf-cli security status update --scaffold
```

The `status update` scaffold:

```json
{
  "reason": "",
  "status": ""
}
```

### Verification (`verification`)

```bash
# Trigger an SSE stream verification event
jamf-cli security verification trigger

# Include a state value echoed back in the verification event
jamf-cli security verification trigger --set state=<opaque-value>

# Print the request-body scaffold
jamf-cli security verification trigger --scaffold
```

### Discovery (`well-known`, `jwks`) — read-only

```bash
# Get the SSE transmitter discovery document (.well-known metadata)
jamf-cli security well-known get

# Get the SSE transmitter's JSON Web Key Set
jamf-cli security jwks get
```

## Command Summary

| Command | Action | API | Destructive |
|---------|--------|-----|-------------|
| `security setup` | Configure credentials | — | |
| `security risk list` | List device risk status | Risk | |
| `security risk override` | Override calculated device risk | Risk | |
| `security device-lifecycle purge` | Purge devices | Device Lifecycle | ✓ |
| `security stream get` | Get stream configuration | SSE | |
| `security stream update` | Create/replace stream configuration | SSE | |
| `security stream delete` | Delete stream configuration | SSE | ✓ |
| `security status get` | Get stream status | SSE | |
| `security status update` | Update stream status | SSE | |
| `security verification trigger` | Trigger stream verification | SSE | |
| `security well-known get` | Get transmitter discovery document | SSE | |
| `security jwks get` | Get transmitter JSON Web Key Set | SSE | |

## Notes

- **No name-to-ID resolution.** Every identifier (`guid`, `externalId`, `deviceIds`) is supplied directly — there are no `--name` lookups.
- **Body-based writes.** `risk override`, `device-lifecycle purge`, `stream update`, `status update`, and `verification trigger` accept a request body via `--file <path>`, piped stdin, or repeated `--set key=value` (with `--scaffold` to print the template). Note the flag is `--file` here (Platform commands use `--from-file` for the same purpose). See [[CLI Patterns]] for the shared scaffold/`--set` conventions.
- **Output defaults to JSON.** Add `-o table`/`-o yaml`/`-o csv` as needed. See [[Output Formats]].

For copy-paste recipes, see [[Security Cloud Workflows]].
