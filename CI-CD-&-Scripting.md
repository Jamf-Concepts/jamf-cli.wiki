# CI/CD & Scripting

Patterns for using jamfpro-cli in automated environments.

## Non-Interactive Mode

Always use `--no-input` in CI/CD to prevent the CLI from waiting for user input. Commands that require input will fail with an error instead of hanging.

```bash
jamfpro-cli comp list --no-input -o json
```

> **Important:** When `--no-input` is set, destructive operations (delete, erase, lock, wipe, etc.) will fail with an error unless `--yes` is also passed. This prevents accidental data loss in automated environments.

### Destructive Operations in CI

Destructive commands — `delete`, `delete-multiple`, `erase`, `lock`, `wipe`, `remove`, `restart`, `shutdown` — require explicit confirmation. In CI/CD, pass both `--no-input` and `--yes` to run them unattended:

```bash
# Will fail: --no-input blocks the confirmation prompt
jamfpro-cli scr delete 42 --no-input

# Correct: --yes skips the confirmation
jamfpro-cli scr delete 42 --no-input --yes
```

## Authentication in CI

### Environment variables

The simplest approach. Set these in your CI secrets:

```bash
export JAMF_URL="https://jamf.company.com"
export JAMF_CLIENT_ID="your-client-id"
export JAMF_CLIENT_SECRET="your-client-secret"

jamfpro-cli comp list --no-input -o json
```

### Token from stdin

Pipe a token from a secret manager:

```bash
vault read -field=token secret/jamf | jamfpro-cli comp list --token-stdin --no-input -o json
```

### Token from file

Read a token from a mounted secret file:

```bash
jamfpro-cli comp list --token-file /run/secrets/jamf-token --no-input -o json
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

**Binary download (recommended)** — no Go toolchain required, faster startup:

```yaml
      - name: Install jamfpro-cli
        run: |
          ASSET="jamfpro-cli_$(
            curl -sL https://api.github.com/repos/Jamf-Concepts/jamfpro-cli/releases/latest \
              | jq -r '.tag_name' | sed 's/^v//'
          )_linux_amd64.tar.gz"
          curl -sL "https://github.com/Jamf-Concepts/jamfpro-cli/releases/latest/download/${ASSET}" | tar xz
          sudo mv jamfpro-cli /usr/local/bin/
```

**From source** — requires Go, useful when you need a specific unreleased commit:

```yaml
      - uses: actions/setup-go@v5
        with:
          go-version: 'stable'

      - name: Install jamfpro-cli
        run: go install github.com/Jamf-Concepts/jamfpro-cli/cmd/jamfpro-cli@latest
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
      - name: Install jamfpro-cli
        run: |
          ASSET="jamfpro-cli_$(
            curl -sL https://api.github.com/repos/Jamf-Concepts/jamfpro-cli/releases/latest \
              | jq -r '.tag_name' | sed 's/^v//'
          )_linux_amd64.tar.gz"
          curl -sL "https://github.com/Jamf-Concepts/jamfpro-cli/releases/latest/download/${ASSET}" | tar xz
          sudo mv jamfpro-cli /usr/local/bin/

      - name: Export inventory
        env:
          JAMF_URL: ${{ secrets.JAMF_URL }}
          JAMF_CLIENT_ID: ${{ secrets.JAMF_CLIENT_ID }}
          JAMF_CLIENT_SECRET: ${{ secrets.JAMF_CLIENT_SECRET }}
        run: |
          jamfpro-cli comp list --all --no-input -o csv --out-file computers.csv
          jamfpro-cli md list --all --no-input -o csv --out-file mobile-devices.csv

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: fleet-report
          path: |
            computers.csv
            mobile-devices.csv
```

### Health check on deploy

```yaml
      - name: Verify Jamf Pro health
        env:
          JAMF_URL: ${{ secrets.JAMF_URL }}
          JAMF_CLIENT_ID: ${{ secrets.JAMF_CLIENT_ID }}
          JAMF_CLIENT_SECRET: ${{ secrets.JAMF_CLIENT_SECRET }}
        run: |
          jamfpro-cli comp list --no-input -o json > /dev/null
          echo "Jamf Pro connection verified"
```

## Docker

There is no published Docker image for jamfpro-cli. To use it in containers, download the binary in your Dockerfile.

### Dockerfile

```dockerfile
FROM alpine:3 AS base
RUN apk add --no-cache curl jq ca-certificates

# Download the latest release binary
RUN ASSET="jamfpro-cli_$(curl -sL https://api.github.com/repos/Jamf-Concepts/jamfpro-cli/releases/latest \
      | jq -r '.tag_name' | sed 's/^v//')_linux_amd64.tar.gz" \
    && curl -sL "https://github.com/Jamf-Concepts/jamfpro-cli/releases/latest/download/${ASSET}" | tar xz -C /usr/local/bin/ jamfpro-cli

# --- Minimal runtime image ---
FROM alpine:3
RUN apk add --no-cache ca-certificates
COPY --from=base /usr/local/bin/jamfpro-cli /usr/local/bin/jamfpro-cli
ENTRYPOINT ["jamfpro-cli"]
```

Build it:

```bash
docker build -t jamfpro-cli .
```

### Running with environment variables

```bash
docker run --rm \
  -e JAMF_URL=https://jamf.company.com \
  -e JAMF_CLIENT_ID=abc123 \
  -e JAMF_CLIENT_SECRET=secret \
  jamfpro-cli comp list --no-input -o json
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
  -v /path/to/config.yaml:/root/.config/jamfpro-cli/config.yaml:ro \
  -v /path/to/client-id:/run/secrets/jamf-client-id:ro \
  -v /path/to/client-secret:/run/secrets/jamf-client-secret:ro \
  jamfpro-cli comp list --no-input -o json
```

In Kubernetes, mount the config as a ConfigMap and the secrets as a Secret volume at `/run/secrets/`.

## Reliable Machine Output

For parsing output programmatically, combine these flags:

```bash
jamfpro-cli comp list \
  --no-input \     # never prompt
  --no-color \     # no ANSI escape codes
  -o json          # structured output
```

- **JSON** (`-o json`): Most reliable for programmatic use. Errors are also JSON (see [[Error Handling & Exit Codes]]).
- **CSV** (`-o csv`): Good for spreadsheet imports and simple parsing.
- **Plain** (`-o plain`): Tab-separated, no headers. Good for `cut`, `awk`, `sort`.
- **`--field`**: Extract a single field without `jq`. Ideal for piping IDs into loops:

```bash
# Simpler than: jamfpro-cli scr list -o json | jq -r '.[].id'
jamfpro-cli scr list --field id --no-input
```

### Suppress progress output

```bash
# Quiet mode: suppress spinner and non-error messages
jamfpro-cli comp list -q -o json
```

## Script Template

```bash
#!/bin/bash
set -euo pipefail

# Ensure required env vars
: "${JAMF_URL:?JAMF_URL must be set}"
: "${JAMF_CLIENT_ID:?JAMF_CLIENT_ID must be set}"
: "${JAMF_CLIENT_SECRET:?JAMF_CLIENT_SECRET must be set}"

# Fetch all computers
computers=$(jamfpro-cli comp list --all --no-input --no-color -o json)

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
