# CI/CD & Scripting

Patterns for using jamf-cli in automated environments.

## Non-Interactive Mode

Always use `--no-input` in CI/CD to prevent the CLI from waiting for user input. Commands that require input will fail with an error instead of hanging.

```bash
jamf-cli pro computers list --no-input -o json
```

> **Important:** When `--no-input` is set, destructive operations (delete, erase, lock, wipe, etc.) will fail with an error unless `--yes` is also passed. This prevents accidental data loss in automated environments.

> **Since v1.26.0:** the daily "new jamf-cli release" advisory (see [[Configuration & Profiles#Release Update Notice (v1.26.0+)]]) never fires in a pipeline: any of `CI`, `CONTINUOUS_INTEGRATION`, `BUILD_NUMBER`, `RUN_ID`, `GITHUB_ACTIONS`, `GITLAB_CI`, or `TF_BUILD` vetoes it, and so does stdout or stderr not being a terminal. No flag is needed. If you run jamf-cli from an interactive shell inside a container that sets none of those markers and want it off anyway, pass `--no-update-check` or export `JAMF_CLI_NO_UPDATE_CHECK=1`.

### Destructive Operations in CI

Destructive commands (`delete`, `delete-multiple`, `erase`, `lock`, `wipe`, `remove`, `restart`, `shutdown`) require explicit confirmation. In CI/CD, pass both `--no-input` and `--yes` to run them unattended:

```bash
# Will fail: --no-input blocks the confirmation prompt
jamf-cli pro scripts delete 42 --no-input

# Correct: --yes skips the confirmation
jamf-cli pro scripts delete 42 --no-input --yes
```

## Authentication in CI

### Environment variables (Jamf Platform Gateway, recommended)

The platform gateway enables both Pro API and Platform API commands. The base URL is `https://{region}.api.jamfcloud.com` with **no `/api` segment**, and a profile or `JAMF_URL` still naming the retired pre-GA host `{region}.apigw.jamf.com` is refused by name before any request is sent. See [[Platform API GA Migration]].

You create an API integration at **one** of three scope levels in Jamf Account, and its credential only works with that level, so pick the variable that matches the integration:

```bash
export JAMF_URL="https://eu.api.jamfcloud.com"
export JAMF_CLIENT_ID="your-client-id"
export JAMF_CLIENT_SECRET="your-client-secret"

# Platform environment scope — the level to prefer
export JAMF_ENVIRONMENT_ID="your-environment-id"

# ...or tenant scope (legacy)
# export JAMF_TENANT_ID="your-tenant-id"

# ...or organization scope: neither ID. The gateway host alone selects platform auth.

# Pro API commands work through the gateway
jamf-cli pro computers list --no-input -o json

# Platform API commands are also available
jamf-cli pro blueprints list --no-input -o json
jamf-cli pro ddm-reports device declarations <device-id> --filter 'active=in=(true,false)' --no-input -o json   # --filter is required
```

Setting `JAMF_ENVIRONMENT_ID` and `JAMF_TENANT_ID` together is **refused**: the levels are mutually exclusive on the wire, and precedence would only hide the mistake behind a 403 from whichever half the credential does not match. Either one supplied in the environment *replaces* a profile's scope rather than joining it, the same as every other `JAMF_*` override. The equivalent flags are `--environment-id` and `--tenant-id`.

> **Refusals key on the resolved auth method, not on a profile.** A CI job supplying `JAMF_URL` + `JAMF_CLIENT_ID` + `JAMF_CLIENT_SECRET` (plus a scope ID, or the gateway host alone) gets exactly the same pre-flight refusals a named profile would, in both directions, and *before* the token exchange, so on invalid credentials too. See [Refused commands on a gateway profile](#refused-commands-on-a-gateway-profile-exit-8) below.

### Environment variables (Jamf Pro, direct instance)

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

**`setup-jamf-cli` action (recommended)** installs in one line and handles platform detection, checksum verification, and PATH setup:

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

**From source** requires Go, and is useful when you need a specific unreleased commit:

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

> **Note:** When `extra-args: '--quiet --no-input'` is set, those flags are prepended to every `jamf-cli` call in subsequent steps via `JAMF_CLI_ARGS`, so you don't need to repeat them on each command.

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

Sync Jamf Pro resources from a Git repository. The `apply` command is idempotent: it creates resources that don't exist and replaces ones that do, so it is safe to run on every merge.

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
          # Whole-tenant capture, one portable document per object,
          # in the same form `protect restore` replays
          jamf-cli protect backup --output ./backup

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: protect-backup
          path: backup/
```

`protect backup` exits non-zero when any resource failed to export, so the job above fails on a partial capture; add `--allow-partial-failure` to tolerate one. It also **prunes** documents an earlier run left that no longer match the tenant (a backup directory is otherwise the union of every run that ever wrote to it, and `protect restore` applies whatever it finds). `--no-prune` keeps them. Both take `--resources` and `--exclude`.

### A backup tree can contain secrets

Two Protect resources capture third-party credentials verbatim: `action-configs` (an HTTP report client's request headers carry its bearer token or API key) and `data-forwarding` (its CloudFormation blob embeds a tenant-specific IAM ExternalId). Those documents are written `0600` rather than `0644`, and the command reports which ones they are so you know what is in the tree before committing it.

> **Git records no non-exec permissions.** A clone of a backup repository hands every file back `0644`, so the mode does not survive the round trip. If a pipeline commits a Protect backup to a repository, either exclude those two resources (`--exclude action-configs,data-forwarding`) or treat the repository itself as a secret store: private, with access controlled the way you would control the credentials it contains.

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

`JAMF_CLI_ARGS` is parsed with full shell-quoting support, so a value containing spaces works. The CLI prepends the flags before any command-line arguments, so per-invocation flags always take precedence.

> **`-o` in `JAMF_CLI_ARGS` breaks the two backup commands.** `pro backup` and `protect backup` take `--output` as a destination directory, which shadows the global output-format flag and takes the `-o` shorthand with it, so those invocations exit 2 with `unknown shorthand flag: 'o' in -o`. Because `JAMF_CLI_ARGS` is prepended to *every* call, one pipeline-wide `-o json` breaks the backup step of an otherwise working pipeline. Keep `-o` out of `JAMF_CLI_ARGS` where a job also runs a backup, and set it per-command; those commands write their files in the format `--format yaml|json` names. Details below: [The `-o` shorthand is gone on the backup commands](#the--o-shorthand-is-gone-on-the-backup-commands).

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

### Invocations that worked before v1.29.0 and now exit 2

Four changes move a previously-tolerated invocation onto exit `2`. All four are visible to a wrapper, and the first is the one to code against.

**A cobra usage error exits 2, not 1.** A missing required flag, a flag group with no member set, a flag group whose mutually exclusive members are set together, and the wrong number of positional arguments all used to exit `1` — the generic failure code, so a script could not tell a bad invocation from a failed request. 48 call sites declare a required flag, 118 declare a flag group and 671 validate an argument count, so **a wrapper that treats exit 1 as a bad invocation has to key on 2 instead.**

**A stray positional on a leaf that documents none is refused.** 736 leaves used to accept one and discard it in silence, so `pro categories list junkarg` ran the list and `pro backup /tmp/out` ran a whole backup while ignoring the directory `--output` takes. A job that passes an extra token now fails where it appeared to succeed.

**`--file` on a Platform or Security Cloud write is an unknown flag.** The request-body flag is `--from-file` in every product now, with no compatibility alias, so a script passing the old spelling fails at once rather than two spellings surviving in parallel. The error names the replacement, and under `-o json` it is in the envelope's `hint` field:

```bash
# Before
jamf-cli security ztna-gateways create --file gateway.yaml
# After
jamf-cli security ztna-gateways create --from-file gateway.yaml
```

`--file` is unchanged on the 11 commands where it names a multipart **upload** payload (`pro packages upload`, `protect analytics import`, and nine others). A `--from-file` body can always arrive on a pipe instead; an upload cannot, because the transport needs a filename and a length.

**A retired `pro` resource name warns, and four classes refuse.** `pro` resource names now come from the Jamf Pro API's own tags and paths rather than from upstream spec filenames. Every former name resolves until 2027-03-09 and prints a warning to **stderr** that neither `--quiet` nor `--no-hints` silences — deliberate, so the migration signal reaches a pipeline log every run:

```
warning: `computers-inventory` is a deprecated name for `computer-inventory` and stops working after
2027-03-09. Use `pro computer-inventory`.
```

Where an alias cannot cover the change the invocation is refused instead: a moved operation name, a former leaf that is now a command group and was asked for data, and a verb whose meaning moved all exit `2`; three withdrawn names exit `1`. [[Pro Command Renames]] has the old→new table; the refusal wording and exit codes are in [[Error Handling & Exit Codes#A retired pro command name]].

The group-parent case is the one a pipeline is most likely to hit, because the old failure was silent: `pro csas token` returned data, the path still resolves, and a bare invocation now prints help at exit **0**. An invocation carrying `-o`, `--field`, `--select` or `--out-file` is refused at exit 2 with the leaf named, rather than feeding `jq` a usage message.

### Refused commands on a gateway profile (exit 8)

On a platform gateway credential, a Jamf Pro or Classic command whose endpoint is outside the gateway's published API is **refused before the request is sent**, with exit code **8** (`unsupported`). The reverse is refused the same way: a Platform-only command on an instance profile.

Exit 8 exists so a pipeline can tell this apart from a bad invocation. Exit 2 already covers every flag error, unknown subcommand, missing URL, missing credential, the retired-host refusal and the scope conflict, so a wrapper had no way to distinguish "refused by policy on this credential" from "you typed it wrong":

```bash
jamf-cli pro mobile-devices lock --serial F4GH5678 --yes --no-input -o json
case $? in
  0) echo "sent" ;;
  8) echo "not served on this credential — falling back to the instance profile"
     jamf-cli -p jamf-instance pro mobile-devices lock --serial F4GH5678 --yes --no-input -o json ;;
  *) exit 1 ;;
esac
```

Audit the whole surface up front rather than discovering it a command at a time. `commands` needs no auth, so this runs in any job:

```bash
jamf-cli commands -o json | jq -r '.[] | select(.gateway=="unserved") | .command + "\t" + .gatewayBasis'
```

The refusals are not all obscure endpoints: `POST /v2/mdm/commands` is unpublished, so every MDM device action under `pro mobile-devices` (16) and `pro computer-inventory` (8) is refused on a gateway profile — 24 of the 59 refused entries in this binary. A job that issues device commands needs a second `oauth2` profile pointed at the instance.

`JAMF_CLI_ALLOW_UNPUBLISHED=1` downgrades an **unpublished** refusal to a stderr warning and sends the request anyway. Treat it as a stopgap for one job rather than a mode to settle into. It is value-parsed with Go's `strconv.ParseBool`, so a runner that exports it unconditionally can turn it off with `JAMF_CLI_ALLOW_UNPUBLISHED=0` rather than unsetting it. **Neither `--quiet` nor `--no-hints` silences the warning**, deliberately: a pipeline running against a transitional route should say so on every run. Full detail in [[Error Handling & Exit Codes#Refused by Policy (exit 8)]] and [[Platform API GA Migration]].

### The `-o` shorthand is gone on the backup commands

`pro backup` and `protect backup` take `--output` as a **destination directory**. Cobra drops an inherited persistent flag whose name is already taken locally, and the shorthand goes with it, so on those two commands `-o` does not exist:

```bash
$ jamf-cli pro backup -o json --output ./backup
unknown shorthand flag: 'o' in -o        # exit 2
```

This bites hardest through `JAMF_CLI_ARGS`, which is prepended to *every* invocation, so `export JAMF_CLI_ARGS='-o json'` breaks the backup step of an otherwise working pipeline. Use `--format yaml|json` (these commands' own switch for the files they write) and keep `-o` out of `JAMF_CLI_ARGS` for those steps, or set it per-command instead.

### Handling partial batch failures (exit 7)

Since v1.19.0, batch commands return exit code **7** (`partial_failure`) when some items succeed and some fail, distinct from a total failure: `pro bulk *`, generated `bulk-delete`, `pro backup`, `protect backup`, and `protect restore`.

The three backup/restore commands **exit non-zero by default, by design**: a backup that exits 0 with a resource missing is indistinguishable from a good one to the job that scheduled it. `--allow-partial-failure` (a global flag, not a per-command one) downgrades it to a warning and exit 0, so one job can observe both halves of a restore round trip identically. In CI you can either treat 7 as a hard failure or tolerate it:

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

The JSON envelope on a partial failure carries `succeeded` / `failed` counts alongside the standard error fields; see [[Error Handling & Exit Codes]].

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
