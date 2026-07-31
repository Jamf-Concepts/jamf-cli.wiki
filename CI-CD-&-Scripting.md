# CI/CD & Scripting

Patterns for using jamf-cli in automated environments.

## Non-Interactive Mode

Always use `--no-input` in CI/CD to prevent the CLI from waiting for user input. Commands that require input will fail with an error instead of hanging.

```bash
jamf-cli pro computers list --no-input -o json
```

> **Important:** When `--no-input` is set, destructive operations (delete, erase, lock, wipe, etc.) will fail with an error unless `--yes` is also passed. This prevents accidental data loss in automated environments.

> **Since v1.26.0:** the daily "new jamf-cli release" advisory (see [[Configuration & Profiles#Release Update Notice (v1.26.0+)]]) never fires in a pipeline — it is vetoed by any of `CI`, `CONTINUOUS_INTEGRATION`, `BUILD_NUMBER`, `RUN_ID`, `GITHUB_ACTIONS`, `GITLAB_CI`, or `TF_BUILD`, and again by stdout or stderr not being a terminal. No flag is needed. If you run jamf-cli from an interactive shell inside a container that sets none of those markers and want it off anyway, pass `--no-update-check` or export `JAMF_CLI_NO_UPDATE_CHECK=1`.

### Destructive Operations in CI

Destructive commands — `delete`, `delete-multiple`, `erase`, `lock`, `wipe`, `remove`, `restart`, `shutdown` — require explicit confirmation. In CI/CD, pass both `--no-input` and `--yes` to run them unattended:

```bash
# Will fail: --no-input blocks the confirmation prompt
jamf-cli pro scripts delete 42 --no-input

# Correct: --yes skips the confirmation
jamf-cli pro scripts delete 42 --no-input --yes
```

## Authentication in CI

### Environment variables (Jamf Platform Gateway — recommended)

The platform gateway enables both Pro API and Platform API commands. Set `JAMF_TENANT_ID` to activate platform auth:

```bash
export JAMF_URL="https://us.apigw.jamf.com"
export JAMF_CLIENT_ID="your-client-id"
export JAMF_CLIENT_SECRET="your-client-secret"
export JAMF_TENANT_ID="your-tenant-id"

# Pro API commands work through the gateway
jamf-cli pro computers list --no-input -o json

# Platform API commands are also available
jamf-cli pro blueprints list --no-input -o json
jamf-cli pro ddm-reports device declarations <device-id> --filter 'active==true' --no-input -o json   # --filter is required
```

### Environment variables (Jamf Pro — direct instance)

For on-premises instances or when platform gateway credentials are not available:

```bash
export JAMF_URL="https://jamf.company.com"
export JAMF_CLIENT_ID="your-client-id"
export JAMF_CLIENT_SECRET="your-client-secret"

jamf-cli pro computers list --no-input -o json
```

### Environment variables (Jamf Protect)

```bash
export JAMFPROTECT_URL="https://tenant.protect.jamfcloud.com"
export JAMFPROTECT_CLIENT_ID="your-client-id"
export JAMFPROTECT_CLIENT_SECRET="your-client-secret"

jamf-cli protect plans list --no-input -o json
```

> **Note:** The generic `JAMF_URL`, `JAMF_CLIENT_ID`, and `JAMF_CLIENT_SECRET` variables are also checked as fallbacks for Protect commands.

### Environment variables (Jamf School)

```bash
export JAMFSCHOOL_URL="https://tenant.jamfschool.com"
export JAMFSCHOOL_NETWORK_ID="your-network-id"
export JAMFSCHOOL_API_KEY="your-api-key"

jamf-cli school devices list --no-input -o json
```

> **Note:** `JAMFSCHOOL_URL` falls back to `JAMF_URL` if not set. To also enable Platform API commands (blueprints, DDM reports), set `JAMFSCHOOL_PLATFORM_URL`, `JAMF_CLIENT_ID`, `JAMF_CLIENT_SECRET`, and `JAMF_TENANT_ID`.

### Token from file

Read a token from a mounted secret file:

```bash
jamf-cli pro computers list --token-file /run/secrets/jamf-token --no-input -o json
```

### Config file with env references

Create a config file that references CI environment variables:

```yaml
default-profile: ci
profiles:
  ci:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: env:JAMF_CLIENT_ID
    client-secret: env:JAMF_CLIENT_SECRET
```

## GitHub Actions

### Installation

**`setup-jamf-cli` action (recommended)** — one-line install, handles platform detection, checksum verification, and PATH setup automatically:

```yaml
- uses: Jamf-Concepts/setup-jamf-cli@v1
```

Available inputs:

| Input | Description | Default |
|-------|-------------|---------|
| `version` | Version to install (`1.5.0`, `v1.5.0`, or `latest`) | `latest` |
| `token` | GitHub token used to resolve the latest version | `${{ github.token }}` |
| `no-color` | Set `NO_COLOR=1` for all subsequent steps | `false` |
| `extra-args` | Default flags prepended via `JAMF_CLI_ARGS` (e.g. `--quiet --no-input`) | `''` |

Available outputs:

| Output | Description |
|--------|-------------|
| `version` | Installed version without `v` prefix |

Supports `ubuntu-latest` and `macos-latest`. Windows runners are not supported.

**From source** — requires Go, useful when you need a specific unreleased commit:

```yaml
      - uses: actions/setup-go@v5
        with:
          go-version: 'stable'

      - name: Install jamf-cli
        run: go install github.com/Jamf-Concepts/jamf-cli/cmd/jamf-cli@latest
```

### Basic example

```yaml
name: Fleet Report
on:
  schedule:
    - cron: '0 8 * * 1'  # Monday 8 AM

jobs:
  report:
    runs-on: ubuntu-latest
    steps:
      - uses: Jamf-Concepts/setup-jamf-cli@v1
        with:
          no-color: 'true'
          extra-args: '--quiet --no-input'

      - name: Export inventory
        env:
          JAMF_URL: ${{ secrets.JAMF_URL }}
          JAMF_CLIENT_ID: ${{ secrets.JAMF_CLIENT_ID }}
          JAMF_CLIENT_SECRET: ${{ secrets.JAMF_CLIENT_SECRET }}
        run: |
          jamf-cli pro computers list --all -o csv --out-file computers.csv
          jamf-cli pro mobile-devices list --all -o csv --out-file mobile-devices.csv

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: fleet-report
          path: |
            computers.csv
            mobile-devices.csv
```

> **Note:** When `extra-args: '--quiet --no-input'` is set, those flags are prepended to every `jamf-cli` call in subsequent steps via `JAMF_CLI_ARGS` — you don't need to repeat them on each command.

### Platform API example (blueprints + compliance)

```yaml
name: Platform Compliance Check
on:
  schedule:
    - cron: '0 9 * * 1'  # Monday 9 AM

jobs:
  compliance:
    runs-on: ubuntu-latest
    steps:
      - uses: Jamf-Concepts/setup-jamf-cli@v1
        with:
          no-color: 'true'
          extra-args: '--quiet --no-input'

      - name: Check compliance and blueprint status
        env:
          JAMF_URL: ${{ secrets.JAMF_GATEWAY_URL }}
          JAMF_CLIENT_ID: ${{ secrets.JAMF_CLIENT_ID }}
          JAMF_CLIENT_SECRET: ${{ secrets.JAMF_CLIENT_SECRET }}
          JAMF_TENANT_ID: ${{ secrets.JAMF_TENANT_ID }}
        run: |
          jamf-cli pro report blueprint-status -o json > blueprint-status.json
          jamf-cli pro report ddm-status -o json > ddm-status.json
          jamf-cli pro audit --checks platform -o json > audit.json

      - name: Upload reports
        uses: actions/upload-artifact@v4
        with:
          name: platform-reports
          path: |
            blueprint-status.json
            ddm-status.json
            audit.json
```

### Health check on deploy

```yaml
      - uses: Jamf-Concepts/setup-jamf-cli@v1

      - name: Verify Jamf Pro health
        env:
          JAMF_URL: ${{ secrets.JAMF_URL }}
          JAMF_CLIENT_ID: ${{ secrets.JAMF_CLIENT_ID }}
          JAMF_CLIENT_SECRET: ${{ secrets.JAMF_CLIENT_SECRET }}
        run: |
          jamf-cli pro computers list --no-input -o json > /dev/null
          echo "Jamf Pro connection verified"
```

### Jamf Pro config-as-code with apply

Sync Jamf Pro resources from a Git repository. The `apply` command is idempotent — it creates resources that don't exist and replaces ones that do, making it safe to run on every merge.

```yaml
name: Sync Jamf Pro Config
on:
  push:
    branches: [main]
    paths: ['jamf-pro/**']

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: Jamf-Concepts/setup-jamf-cli@v1
        with:
          no-color: 'true'
          extra-args: '--quiet --no-input'

      - name: Apply buildings
        env:
          JAMF_URL: ${{ secrets.JAMF_URL }}
          JAMF_CLIENT_ID: ${{ secrets.JAMF_CLIENT_ID }}
          JAMF_CLIENT_SECRET: ${{ secrets.JAMF_CLIENT_SECRET }}
        run: |
          for f in jamf-pro/buildings/*.json; do
            jamf-cli pro buildings apply --from-file "$f" --yes
          done

      - name: Apply categories
        env:
          JAMF_URL: ${{ secrets.JAMF_URL }}
          JAMF_CLIENT_ID: ${{ secrets.JAMF_CLIENT_ID }}
          JAMF_CLIENT_SECRET: ${{ secrets.JAMF_CLIENT_SECRET }}
        run: |
          for f in jamf-pro/categories/*.json; do
            jamf-cli pro categories apply --from-file "$f" --yes
          done
```

### Jamf Protect analytics sync

Sync community analytics from a Git repository into your Protect tenant on every merge to main:

```yaml
name: Sync Protect Analytics
on:
  push:
    branches: [main]
    paths: ['analytics/**']

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: Jamf-Concepts/setup-jamf-cli@v1
        with:
          no-color: 'true'

      - name: Import analytics
        env:
          JAMFPROTECT_URL: ${{ secrets.JAMFPROTECT_URL }}
          JAMFPROTECT_CLIENT_ID: ${{ secrets.JAMFPROTECT_CLIENT_ID }}
          JAMFPROTECT_CLIENT_SECRET: ${{ secrets.JAMFPROTECT_CLIENT_SECRET }}
        run: |
          jamf-cli protect analytics import --dir analytics/ --no-input
          echo "Analytics sync complete"
```

### Protect configuration backup

```yaml
name: Protect Config Backup
on:
  schedule:
    - cron: '0 2 * * *'  # Daily 2 AM

jobs:
  backup:
    runs-on: ubuntu-latest
    steps:
      - uses: Jamf-Concepts/setup-jamf-cli@v1
        with:
          no-color: 'true'
          extra-args: '--no-input'

      - name: Export Protect configuration
        env:
          JAMFPROTECT_URL: ${{ secrets.JAMFPROTECT_URL }}
          JAMFPROTECT_CLIENT_ID: ${{ secrets.JAMFPROTECT_CLIENT_ID }}
          JAMFPROTECT_CLIENT_SECRET: ${{ secrets.JAMFPROTECT_CLIENT_SECRET }}
        run: |
          mkdir -p backup
          jamf-cli protect plans list -o json > backup/plans.json
          jamf-cli protect analytics list -o json > backup/analytics.json
          jamf-cli protect analytic-sets list -o json > backup/analytic-sets.json
          jamf-cli protect exception-sets list -o json > backup/exception-sets.json
          jamf-cli protect removable-storage-control-sets list -o json > backup/usb-control-sets.json

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: protect-backup
          path: backup/
```

### Pin to a specific version

```yaml
      - uses: Jamf-Concepts/setup-jamf-cli@v1
        with:
          version: 'v1.5.0'
```

### Capture the installed version

```yaml
      - uses: Jamf-Concepts/setup-jamf-cli@v1
        id: setup

      - run: echo "Installed jamf-cli ${{ steps.setup.outputs.version }}"
```

## Docker

There is no published Docker image for jamf-cli. To use it in containers, download the binary in your Dockerfile.

### Dockerfile

```dockerfile
FROM alpine:3 AS base
RUN apk add --no-cache curl jq ca-certificates

# Download the latest release binary
RUN ASSET="jamf-cli_$(curl -sL https://api.github.com/repos/Jamf-Concepts/jamf-cli/releases/latest \
      | jq -r '.tag_name' | sed 's/^v//')_linux_amd64.tar.gz" \
    && curl -sL "https://github.com/Jamf-Concepts/jamf-cli/releases/latest/download/${ASSET}" | tar xz -C /usr/local/bin/ jamf-cli

# --- Minimal runtime image ---
FROM alpine:3
RUN apk add --no-cache ca-certificates
COPY --from=base /usr/local/bin/jamf-cli /usr/local/bin/jamf-cli
ENTRYPOINT ["jamf-cli"]
```

Build it:

```bash
docker build -t jamf-cli .
```

### Running with environment variables

```bash
# Jamf Pro
docker run --rm \
  -e JAMF_URL=https://jamf.company.com \
  -e JAMF_CLIENT_ID=abc123 \
  -e JAMF_CLIENT_SECRET=secret \
  jamf-cli pro computers list --no-input -o json

# Jamf Protect
docker run --rm \
  -e JAMFPROTECT_URL=https://tenant.protect.jamfcloud.com \
  -e JAMFPROTECT_CLIENT_ID=abc123 \
  -e JAMFPROTECT_CLIENT_SECRET=secret \
  jamf-cli protect plans list --no-input -o json
```

### Running with a config file and mounted secrets

For Kubernetes or Docker Swarm where secrets are mounted as files, use the `file:` prefix in your config:

```yaml
# config.yaml
default-profile: container
profiles:
  container:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: file:/run/secrets/jamf-client-id
    client-secret: file:/run/secrets/jamf-client-secret
```

```bash
docker run --rm \
  -v /path/to/config.yaml:/root/.config/jamf-cli/config.yaml:ro \
  -v /path/to/client-id:/run/secrets/jamf-client-id:ro \
  -v /path/to/client-secret:/run/secrets/jamf-client-secret:ro \
  jamf-cli pro computers list --no-input -o json
```

In Kubernetes, mount the config as a ConfigMap and the secrets as a Secret volume at `/run/secrets/`.

## JAMF_CLI_ARGS

Set `JAMF_CLI_ARGS` to prepend default flags to every invocation without modifying individual scripts:

```bash
# Always use quiet, non-interactive mode
export JAMF_CLI_ARGS='--quiet --no-input'

# Always use a specific profile
export JAMF_CLI_ARGS='--profile prod'

# Profile names with spaces work — shell quoting is supported
export JAMF_CLI_ARGS='--profile "My CI Profile"'

# Combine flags
export JAMF_CLI_ARGS='--no-input --no-color -o json'
```

`JAMF_CLI_ARGS` is parsed with full shell-quoting support, so values containing spaces are handled correctly. The flags are prepended before any command-line arguments, so per-invocation flags always take precedence.

## Reliable Machine Output

For parsing output programmatically, combine these flags:

```bash
jamf-cli pro computers list \
  --no-input \     # never prompt
  --no-color \     # no ANSI escape codes
  -o json          # structured output
```

- **JSON** (`-o json`): Most reliable for programmatic use. Errors are also JSON (see [[Error Handling & Exit Codes]]).
- **CSV** (`-o csv`): Good for spreadsheet imports and simple parsing.
- **Plain** (`-o plain`): Tab-separated, no headers. Good for `cut`, `awk`, `sort`.
- **`--field`**: Extract a single field without `jq`. Ideal for piping IDs into loops:

```bash
# Simpler than: jamf-cli pro scripts list -o json | jq -r '.[].id'
jamf-cli pro scripts list --field id --no-input
```

### Suppress progress output

```bash
# Quiet mode: suppress spinner and non-error messages
jamf-cli pro computers list -q -o json
```

### Handling partial batch failures (exit 7)

Since v1.19.0, batch commands (`pro bulk *`, `pro backup`, generated `bulk-delete`) return exit code **7** (`partial_failure`) when some items succeed and some fail, distinct from a total failure. In CI you can either treat 7 as a hard failure or tolerate it:

```bash
# Fail the job on any partial failure (default — exit 7 is non-zero)
jamf-cli pro bulk enable-policies --category "Onboarding" --yes -o json

# Best-effort: keep going and exit 0 even if a few items failed
jamf-cli pro bulk enable-policies --category "Onboarding" --yes \
  --allow-partial-failure -o json

# Or branch on the code explicitly
jamf-cli pro backup --output ./backup --no-input -o json
case $? in
  0) echo "All objects exported" ;;
  7) echo "Partial export — some objects failed (see warnings)"; exit 1 ;;
  *) echo "Backup failed entirely"; exit 1 ;;
esac
```

The JSON envelope on a partial failure carries `succeeded` / `failed` counts alongside the standard error fields — see [[Error Handling & Exit Codes]].

## Script Templates

### Jamf Pro script template

```bash
#!/bin/bash
set -euo pipefail

# Ensure required env vars
: "${JAMF_URL:?JAMF_URL must be set}"
: "${JAMF_CLIENT_ID:?JAMF_CLIENT_ID must be set}"
: "${JAMF_CLIENT_SECRET:?JAMF_CLIENT_SECRET must be set}"

# Fetch all computers
computers=$(jamf-cli pro computers list --all --no-input --no-color -o json)

# Process results
count=$(echo "$computers" | jq length)
echo "Found $count computers"

# Check for stale devices (no check-in for 30+ days)
stale=$(echo "$computers" | jq '[.[] | select(.lastContactDate < "2025-01-01")] | length')
echo "Stale devices: $stale"

# Exit based on threshold
if [ "$stale" -gt 100 ]; then
  echo "WARNING: Too many stale devices"
  exit 1
fi
```

### Jamf Protect script template

```bash
#!/bin/bash
set -euo pipefail

# Ensure required env vars
: "${JAMFPROTECT_URL:?JAMFPROTECT_URL must be set}"
: "${JAMFPROTECT_CLIENT_ID:?JAMFPROTECT_CLIENT_ID must be set}"
: "${JAMFPROTECT_CLIENT_SECRET:?JAMFPROTECT_CLIENT_SECRET must be set}"

CLI="jamf-cli protect --no-input --no-color"

# Fetch overview data
plans=$($CLI plans list -o json)
analytics=$($CLI analytics list -o json)
computers=$($CLI computers list -o json)

echo "Plans:     $(echo "$plans" | jq length)"
echo "Analytics: $(echo "$analytics" | jq length)"
echo "Computers: $(echo "$computers" | jq length)"

# Export all plans for backup
echo "$plans" | jq -r '.[].name' | while read name; do
  $CLI plans export "$name" > "backup/${name}.json"
  echo "Exported plan: $name"
done
```
