# Security Cloud Workflows

Copy-paste recipes for Jamf Security Cloud (Radar) administration. For command details, see [[Jamf Security Cloud Commands]]. For shared patterns (scaffold, `--set`, dry-run, destructive confirmation), see [[CLI Patterns]].

> **Requires v1.23.0+.** Each recipe needs the credentials for the API it uses (Risk, Device Lifecycle, or Shared Signals & Events) — configure them with `jamf-cli security setup`.

## First-Time Setup

```bash
# Interactive wizard — enter the application ID/secret for each API you have,
# leave an application ID blank to skip that API
jamf-cli security setup

# Non-interactive (CI): supply credentials via environment variables
export JAMFSECURITY_RISK_CLIENT_ID="..."
export JAMFSECURITY_RISK_CLIENT_SECRET="..."
export JAMFSECURITY_SSE_CLIENT_ID="..."
export JAMFSECURITY_SSE_CLIENT_SECRET="..."
jamf-cli security risk list
```

See [[Configuration & Profiles#Jamf Security Cloud]] for the full environment-variable list.

## Device Risk Reporting

```bash
# List device risk status (JSON by default)
jamf-cli security risk list

# Table view
jamf-cli security risk list -o table

# Export the full risk report to CSV
jamf-cli security risk list -o csv --out-file device-risk.csv

# Look up one device by guid
jamf-cli security risk list --guid <device-guid>

# Look up one device by externalId
jamf-cli security risk list --external-id <external-id>
```

## Overriding Device Risk

```bash
# 1. Generate the request-body template
jamf-cli security risk override --scaffold > override.json

# 2. Edit override.json — set deviceIds, risk, and source

# 3. Apply the override
jamf-cli security risk override --file override.json
```

## Purging Devices (Device Lifecycle)

Purge is **destructive** and requires `--yes` (or an interactive confirmation). Preview with `--dry-run` first.

```bash
# 1. Build the purge body from the scaffold
jamf-cli security device-lifecycle purge --scaffold > purge.json

# 2. Edit purge.json — fill externalIds and/or guids

# 3. Preview
jamf-cli security dl purge --file purge.json --dry-run

# 4. Execute
jamf-cli security dl purge --file purge.json --yes
```

## Configuring the SSE Stream

Wire up a Shared Signals & Events receiver, then verify and monitor it.

```bash
# 1. Inspect the current stream configuration
jamf-cli security stream get

# 2. Scaffold, edit (aud, delivery, events_requested, format...), and apply
jamf-cli security stream update --scaffold > stream.json
# ... edit stream.json ...
jamf-cli security stream update --file stream.json

# 3. Check the stream status
jamf-cli security status get

# 4. Trigger a verification event to confirm end-to-end delivery
jamf-cli security verification trigger

# 5. Inspect the transmitter's discovery document and signing keys
jamf-cli security well-known get
jamf-cli security jwks get
```

### Pausing / resuming the stream

```bash
# Update the stream status (status/reason values per the SSE framework)
jamf-cli security status update --set status=<status> --set reason="maintenance window"
```

### Tearing down the stream

```bash
# Delete the stream configuration (destructive)
jamf-cli security stream delete --yes
```

## Multi-Instance Operations

Security Cloud profiles work with the `multi` command for running the same read across several profiles.

```bash
# Risk report across all security profiles
jamf-cli multi --filter 'security-*' -- security risk list -o table
```

## Scripting Tips

- Output defaults to JSON — pipe to `jq` or use `--field`/`--select` to extract values. See [[Output Formats]].
- Destructive commands (`device-lifecycle purge`, `stream delete`) refuse to run under `--no-input` without `--yes`. See [[CLI Patterns#Destructive Operations]].
- Each API is independent: a recipe that only touches Risk works even if SSE credentials were never configured.
