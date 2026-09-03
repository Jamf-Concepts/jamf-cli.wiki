# Jamf Protect Commands

Jamf Protect commands live under the `protect` namespace. All Protect resources are referenced **by name** (not by ID). Protect resources use `apply` as an idempotent upsert — it creates the resource if it does not exist or updates it if it does. The `export` action produces clean JSON or YAML output suitable for round-tripping back through `apply`.

For shared CLI patterns (apply, scaffold, pagination, dry-run), see [[CLI Patterns]].

```
jamf-cli protect <resource> <action> [flags]
```

## Aliases

| Command | Alias |
|---------|-------|
| `removable-storage-control-sets` | `rscs` |
| `unified-logging-filters` | `ulf` |
| `unified-logging-filter-sets` | `ulfs` |
| `exception-sets` | `es` |
| `analytic-sets` | `as` |
| `action-configs` | `ac` |
| `custom-prevent-lists` | `cpl` |
| `api-clients` | `apic` |
| `config-freeze` | `cf` |
| `computers` | `comp` |
| `data-forwarding` | `df` |
| `data-retention` | `dr` |
| `audit-logs` | `al` |
| `insights` | `ins` |

```bash
jamf-cli protect rscs list       # same as: jamf-cli protect removable-storage-control-sets list
jamf-cli protect ulf list         # same as: jamf-cli protect unified-logging-filters list
jamf-cli protect es list          # same as: jamf-cli protect exception-sets list
```

## Overview

The `overview` command fetches data from all Protect API endpoints in parallel and displays a consolidated summary of your Jamf Protect instance:

- **Endpoints** — Computer count
- **Security Configuration** — Plans, analytics, analytic sets, exception sets, action configs, telemetry configs, USB control sets, custom prevent lists, unified logging filters, unified logging filter sets
- **Alerts** — Alert counts by status (New, InProgress, Resolved, AutoResolved)
- **CIS Compliance** — Fleet CIS compliance score (today's score from Insights)
- **Organization** — Config freeze status, data forwarding destinations, identity connections
- **Access** — Roles

```bash
jamf-cli protect overview              # table format
jamf-cli protect overview -o json      # JSON for scripting
```

## Backup and Restore

`protect backup` captures a whole Jamf Protect tenant to a local directory; `protect restore` replays that directory into a tenant. Every object is written to its own file under a per-resource subdirectory, in the same portable form the matching `export` command produces — cross-resource references are **names**, not server IDs — so a backup taken from one tenant restores into another. Restore walks the directory in dependency order and resolves each reference by name against the target as it goes: filters and analytics before the sets that name them, every set before the plans that bind them, roles before groups before users.

```bash
# Capture the whole tenant (YAML, one file per object)
jamf-cli protect backup --output ./protect-backup

# Capture as JSON instead
jamf-cli protect backup --output ./protect-backup --format json

# Capture only some resources
jamf-cli protect backup --output ./protect-backup \
  --resources plans,analytic-sets,exception-sets

# Capture everything except users and API clients
jamf-cli protect backup --output ./protect-backup --exclude users,api-clients

# Replay a backup into a tenant
jamf-cli protect restore --input ./protect-backup -p protect-staging --yes

# Preview a restore — nothing is sent to the API
jamf-cli protect restore --input ./protect-backup -n

# Restore only plans, and include the objects every tenant ships with
jamf-cli protect restore --input ./protect-backup \
  --resources plans --include-defaults --yes
```

### backup flags

| Flag | Description |
|------|-------------|
| `--output` | Destination directory (required) |
| `--format` | File format: `yaml` or `json` (default `yaml`) |
| `--resources` | Comma-separated allowlist of resources to capture (default: all) |
| `--exclude` | Comma-separated resources to skip |
| `--no-prune` | Keep documents from earlier runs that no longer match the tenant |

### restore flags

| Flag | Description |
|------|-------------|
| `--input` | Backup directory to restore from (required) |
| `--resources` | Comma-separated allowlist of resources to apply (default: all) |
| `--exclude` | Comma-separated resources to skip |
| `--include-defaults` | Also apply objects every tenant is provisioned with (built-in roles, the Default group, the Default Analytic Set) |
| `--yes` | Skip the confirmation prompt |

`--resources` and `--exclude` compose (allowlist first, then denylist) and both shell-complete. Both commands render the accepted resource vocabulary into their own `--help`, marking which entries are a single document rather than a collection and which are captured but never replayed — read that rather than memorising a list, because it is generated from the same table the commands run from.

> **`--output` on `protect backup` is a destination directory, not an output format.** A local flag shadows the inherited one, so the global `-o` shorthand is unavailable on that command — `--format` picks the file encoding instead. A `JAMF_CLI_ARGS='-o json'` default (see [[CI/CD & Scripting]]) will exit 2 on `protect backup`; unset it for that step. `protect restore` takes `--input`, so it keeps `-o` as normal.

### Exit codes

Backup tolerates a partial failure: a resource that fails to export is recorded in `_failures.yaml` (`_failures.json` under `--format json`) and the run continues, so one broken resource cannot cost you the rest of the backup. The command still exits non-zero, so a scheduled job can tell an incomplete backup from a good one. A mixed restore result exits **7** (`PartialFailure`), not 1. The global `--allow-partial-failure` downgrades either to a warning and exit 0 — see [[Error Handling & Exit Codes]].

### Pruning

Backup removes documents an earlier run left that no longer match the tenant, and reports each removal. Without that a backup directory is the union of every run that ever wrote to it, and because restore applies whatever it finds, an object you deleted from the tenant would be silently recreated. `--no-prune` keeps them.

Only files this command could itself have written are ever candidates — inside a directory named after one of its own resources, or the single file a singleton owns, and only with an extension restore reads — and a resource whose export failed is never pruned.

Pruning is keyed on the object set of the tenant being backed up *right now*, so it is **refused** when the directory's `_meta` document records another tenant having written there: pointed at another tenant's backup it would delete their documents for every object this tenant does not have. Each run appends its own tenant URL to `_meta` and claims the directory before writing anything.

| State of `_meta` beside existing documents | What happens |
|---|---|
| Records another tenant | The prune is refused; `--no-prune` writes alongside them and records this tenant too |
| Present but unparseable | The whole run is refused, `--no-prune` included — rewriting a manifest it cannot read would drop the other tenant's claim |
| Absent, zero-length, or naming no tenant | Only the prune is refused; `--no-prune` is the way forward, and it records the tenant so the next run prunes normally |

The global `-n, --dry-run` covers the pruning and nothing else: documents are still written, because that is what `--output` asked for and it is how `pro backup` behaves under the same flag, but nothing is deleted and every removal the run would have made is reported `[dry-run]`.

> `pro backup` does **not** prune. The divergence is deliberate — Jamf Pro has no restore command, so a stale file there only misleads a diff, while here it resurrects a deleted object.

### Secrets on disk

Two resources can carry a third-party credential and are written **`0600`**, with the reason reported at the end of the run so you know what is in the tree before committing it:

| Resource | Why |
|---|---|
| `action-configs` | An HTTP report client's request headers are captured verbatim — a bearer token or API key among them. Redacting them would break restore. |
| `data-forwarding` | Its `cloudformation` blob embeds a tenant-specific IAM ExternalId. |

Git records no non-execute permissions, so a clone of a backup repository hands every file back `0644`. Treat a backup tree as a secret: keep those two paths out of version control, or encrypt the tree (see [[Secrets & Keychain]]).

### What restore does not replay

Restore **updates what exists and creates what does not — it never deletes.** An object present in the tenant but absent from the backup is left alone. Per-object granularity is the filesystem: delete files from the backup directory to skip them, which is how you restore synthetic users while holding real ones back.

**Jamf-managed content is not captured at all.** Those definitions are published centrally, are identical in every tenant, and the server refuses to write them. What a tenant changed *about* them is captured separately as the `analytic-overrides` resource — see [Analytic Overrides](#analytic-overrides) below.

Three more things are captured but deliberately not replayed, and each is reported when skipped:

- **Tenant defaults** — the built-in roles, the Default group and the Default Analytic Set every tenant is provisioned with. `--include-defaults` applies them anyway.
- **`api-clients`** — the server issues a new secret on create, so a replayed client is not the original.
- **`data-forwarding`** — its response is not its update shape, and the `cloudformation` blob is tenant-specific.

`insights` and `connections` are captured as state documents for reference rather than as objects: the insight catalogue is Jamf-published, so only the enabled/disabled split is a tenant's own data, and identity provider connections have no create API at all.

### Restore clears where `plans apply` does not

`plans apply` treats an omitted or empty reference list as "leave existing membership unchanged". `protect restore` is the exception, because its contract is that the target ends up matching the document — so an absent membership list is *sent* as an empty one. Without that, a binding added to a plan after the backup was taken would survive a rollback. The one binding restore cannot converge is `usbControlSet`: the API has no explicit-null mechanism for it, so a removable storage control set detached after the backup stays detached in the document and attached on the tenant.

A cross-tenant clone is verified end to end: 26 documents applied, 0 failed, and a re-run idempotent. Exactly two fields legitimately differ afterwards — a plan's `commsConfig.fqdn`, which is the region-assigned IoT endpoint the target keeps as its own, and an exception's rebound `analyticUuid`, where equality would mean the name rebinding had *failed*.

## Plans

Plans define the security configuration applied to groups of endpoints. Each plan ties together analytic sets, exception sets, action configs, telemetry settings, and USB control rules.

```bash
# List all plans
jamf-cli protect plans list

# Get a plan by name
jamf-cli protect plans get "Default Plan"

# Get full plan detail in JSON
jamf-cli protect plans get "Default Plan" -o json

# Export a plan (strips server-only fields, suitable for re-import)
jamf-cli protect plans export "Default Plan"

# Create or update a plan from a JSON file
jamf-cli protect plans apply --from-file plan.json

# Create or update from stdin (skip confirmation with --yes)
cat plan.json | jamf-cli protect plans apply --yes

# Delete a plan
jamf-cli protect plans delete "Test Plan" --yes

# Download the configuration profile (.mobileconfig) for a plan
jamf-cli protect plans config-profile "Default Plan"

# Download a signed profile, excluding the PPPC payload
jamf-cli protect plans config-profile "Default Plan" --sign --no-pppc

# Save the configuration profile to a specific path
jamf-cli protect plans config-profile "Default Plan" -O /tmp/protect.mobileconfig
```

> **Since v1.27.0:** the plan reference collections `exceptionSets`, `analyticSets`, and `unifiedLoggingFilterSets` are additive — an omitted or empty list leaves existing membership unchanged rather than clearing it. A set's own membership list is not: `ulfs apply` (`filters`) and `analytic-sets apply` (`analytics`) always send the field, so an omitted list clears it.

### config-profile flags

| Flag | Description |
|------|-------------|
| `-O`, `--output` | Output file path (default: `<plan-name>.mobileconfig`) |
| `--sign` | Cryptographically sign the profile |
| `--no-pppc` | Exclude Privacy Preferences (PPPC) payload |
| `--no-token` | Exclude bootstrap token payload |
| `--no-ca` | Exclude root CA certificate payload |
| `--no-csr` | Exclude CSR certificate payload |
| `--no-websocket` | Exclude websocket authorizer key payload |
| `--no-system-extension` | Exclude system extension payload |
| `--no-service-management` | Exclude service management (login items) payload |
| `--no-xpc` | Exclude XPC configuration from token |
| `--no-keychain-client-id` | Exclude keychain client ID from token |

## Computers (`comp`)

```bash
# List all computers enrolled in Jamf Protect
jamf-cli protect computers list

# List computers in table format
jamf-cli protect computers list -o table

# Get a computer by hostname or serial number
jamf-cli protect computers get "MacBook-Pro.local"
jamf-cli protect computers get "C02X1234ABCD"

# Get full computer detail in JSON
jamf-cli protect computers get "MacBook-Pro.local" -o json

# Delete a computer (removes enrollment record)
jamf-cli protect computers delete "MacBook-Pro.local" --yes

# Assign a plan to a computer
jamf-cli protect computers set-plan "MacBook-Pro.local" "Production Plan"

# Update a computer's label and/or tags
jamf-cli protect computers update "MacBook-Pro.local" --label "Finance Team"
jamf-cli protect computers update "MacBook-Pro.local" --tags "floor3,building-a"
```

## Analytics

Analytics are the detection rules that Jamf Protect evaluates on endpoints. The CLI supports full CRUD, plus YAML import/export for compatibility with the [jamf/jamfprotect](https://github.com/jamf/jamfprotect) community repository.

```bash
# List all analytics
jamf-cli protect analytics list

# Get an analytic by name
jamf-cli protect analytics get "Suspicious Login"

# Export an analytic to YAML (community schema)
jamf-cli protect analytics export "Suspicious Login"

# Export to YAML and save to a file
jamf-cli protect analytics export "Suspicious Login" > suspicious-login.yaml

# Create or update an analytic from JSON
jamf-cli protect analytics apply --from-file analytic.json

# Import a single YAML file
jamf-cli protect analytics import --file suspicious-login.yaml

# Import a directory of YAML files (creates new, updates existing)
jamf-cli protect analytics import --dir ./analytics/

# Delete an analytic
jamf-cli protect analytics delete "Old Rule" --yes
```

> **Note:** The `import` command uses the community YAML schema from the [jamf/jamfprotect](https://github.com/jamf/jamfprotect) repository. Existing analytics (matched by name) are updated; new analytics are created.

> **Note:** `apply`, `import` and `delete` only work on **custom** analytics. Jamf-managed analytics (`jamf: true`) cannot be edited, and `analytics export` drops the tenant customisations that *can* be changed. See [Analytic Overrides](#analytic-overrides).

## Analytic Overrides

Jamf publishes analytics centrally. A stock tenant's `analytics list` returns roughly 156 rows all flagged `jamf: true`, and the server refuses to write any of their definitions — `analytics apply` against one comes back with *"This mutation may only be used for custom analytics"*. What a tenant **can** change is an overlay on top of the published definition: the severity the analytic is reported at (`tenantSeverity`) and the actions it triggers (`tenantActions`). `protect analytics overrides` reads and writes that overlay.

Because the definition itself is identical in every tenant, the overlay is the only part of a Jamf-managed analytic worth capturing — which is why `protect backup` captures it as the `analytic-overrides` resource rather than trying to capture the analytics themselves.

```bash
# List analytics this tenant has overridden
jamf-cli protect analytics overrides list

# Include analytics with no override
jamf-cli protect analytics overrides list --all

# Show the overlay for one analytic
jamf-cli protect analytics overrides get BlazingKeylogger

# Downgrade an analytic's severity
jamf-cli protect analytics overrides set BlazingKeylogger --severity Low

# Override the actions (repeatable; a Name or Name=<json parameters>)
jamf-cli protect analytics overrides set BlazingKeylogger \
  --action Report \
  --action 'Alert={"notify":true}'

# Remove one half of the overlay
jamf-cli protect analytics overrides set BlazingKeylogger --clear-severity

# Remove both halves, restoring Jamf's baseline
jamf-cli protect analytics overrides clear BlazingKeylogger --yes

# Export every override as a portable, name-keyed document
jamf-cli protect analytics overrides export > overrides.json

# Replay it into another tenant
jamf-cli protect analytics overrides apply --from-file overrides.json --yes -p protect-prod

# Or pipe the two together
jamf-cli protect analytics overrides export \
  | jamf-cli protect analytics overrides apply --yes -p protect-prod

# Print an example document
jamf-cli protect analytics overrides apply --scaffold
```

| Command | Description |
|---------|-------------|
| `overrides list` | List analytics whose severity or actions this tenant has overridden (`--all` includes the rest) |
| `overrides get <name>` | Show the tenant override for one analytic |
| `overrides set <name>` | Set the severity or actions override |
| `overrides clear <name>` | Remove the override, restoring Jamf's baseline |
| `overrides export` | Export every tenant override as a portable, name-keyed document |
| `overrides apply` | Apply a document produced by `overrides export` |

### set flags

| Flag | Description |
|------|-------------|
| `--severity` | Tenant severity override (`High`, `Medium`, `Low`, `Informational`) |
| `--action` | Tenant action override as `Name` or `Name=<json>` — repeatable |
| `--clear-severity` | Remove the severity override, restoring Jamf's baseline |
| `--clear-actions` | Remove the actions override, restoring Jamf's baseline |

### set versus apply

The two write the same overlay and differ in what an omission means, which decides which one you want:

- **`set` is a partial edit.** Only the flags you pass are sent; an omitted flag leaves that half of the overlay untouched. Use `--clear-severity` / `--clear-actions` to remove one half explicitly.
- **`apply` is convergent.** An absent half in the document means "no override" and is *cleared*, which is what makes re-applying the same document idempotent and makes it a safe promotion step.

`overrides export` is keyed by analytic **name**, so a document carries between tenants. `apply` matches each entry by name and reports-then-skips an entry naming an analytic that is absent from the target, or one that is custom rather than Jamf-managed. An entry the server refuses is likewise reported and the run continues, so the summary always says how many landed and how many failed — the command then exits non-zero. Aborting at the first refusal would leave the earlier entries written and unreported and the rest never attempted, which is impossible to retry from. The `analytic-overrides` restore closure in `protect restore` behaves the same way.

The document shape (from `overrides apply --scaffold`):

```json
{
  "overrides": [
    {
      "analytic": "BlazingKeylogger",
      "severity": "Low",
      "actions": [
        {
          "name": "Report",
          "parameters": "{}"
        }
      ]
    }
  ]
}
```

### Two traps

> **`analytics list` reports Jamf's baseline severity, not the effective one.** An analytic you have overridden to `Low` still displays as `High` there, because the column is the published value. `overrides list` is the command that shows baseline, tenant and effective side by side — its table carries `baselineSeverity`, `tenantSeverity` and the resolved `severity` (and the same three for actions).

> **`analytics export` silently discards the overlay.** It emits only the community YAML definition, dropping `tenantSeverity` and `tenantActions` entirely — exactly the customisation a tenant made. Use `overrides export` for that half; the two are complementary, not alternatives.

`Analytic.hash` is a revision stamp, not a content hash: it changes across a mutate-and-revert cycle that leaves the content identical. Do not use it for change detection or as a cross-tenant identity key.

## Analytic Sets (`as`)

Analytic sets group analytics together for assignment to plans.

```bash
# List all analytic sets
jamf-cli protect analytic-sets list

# Get an analytic set by name
jamf-cli protect analytic-sets get "macOS Threat Detection"

# Export an analytic set
jamf-cli protect analytic-sets export "macOS Threat Detection"

# Create or update an analytic set
jamf-cli protect analytic-sets apply --from-file set.json --yes

# Add an analytic to a set
jamf-cli protect analytic-sets add-analytic "macOS Threat Detection" --analytic "Suspicious Login"

# Remove an analytic from a set
jamf-cli protect analytic-sets remove-analytic "macOS Threat Detection" --analytic "Old Rule"

# Delete an analytic set
jamf-cli protect analytic-sets delete "Test Set" --yes
```

## Exception Sets (`es`)

Exception sets define exclusions applied to analytics, reducing false positives.

```bash
# List all exception sets
jamf-cli protect exception-sets list

# Get an exception set by name
jamf-cli protect exception-sets get "Developer Tools"

# Export an exception set
jamf-cli protect exception-sets export "Developer Tools"

# Create or update an exception set
jamf-cli protect exception-sets apply --from-file exceptions.json --yes

# Add a path exception to a set
jamf-cli protect exception-sets add-exception "Developer Tools" \
  --type Path \
  --value "/usr/local/bin/my-tool" \
  --ignore-activity IGNORE_ACTIVITIES

# Remove an exception from a set
jamf-cli protect exception-sets remove-exception "Developer Tools" \
  --type Path \
  --value "/usr/local/bin/my-tool"

# Delete an exception set
jamf-cli protect exception-sets delete "Stale Exceptions" --yes
```

### add-exception flags

| Flag | Description |
|------|-------------|
| `--type` | Exception type (e.g., `Path`) (required) |
| `--value` | Exception value (e.g., `/usr/bin/foo`) (required) |
| `--ignore-activity` | Ignore activity setting (e.g., `IGNORE_ACTIVITIES`) |

## Removable Storage Control Sets (`rscs`)

USB/removable storage control sets define rules governing how external storage devices are mounted.

```bash
# List all removable storage control sets
jamf-cli protect removable-storage-control-sets list

# Get a set by name
jamf-cli protect removable-storage-control-sets get "Corporate USB Policy"

# Export a set
jamf-cli protect removable-storage-control-sets export "Corporate USB Policy"

# Create or update a set
jamf-cli protect removable-storage-control-sets apply --from-file usb-policy.json --yes

# Add a vendor rule to block all USB storage
jamf-cli protect removable-storage-control-sets add-rule "Corporate USB Policy" \
  --type vendor \
  --mount-action Prevented \
  --vendors "SanDisk,Kingston"

# Add an encryption rule to allow only encrypted volumes
jamf-cli protect removable-storage-control-sets add-rule "Corporate USB Policy" \
  --type encryption \
  --mount-action ReadWrite

# Remove a rule by type
jamf-cli protect removable-storage-control-sets remove-rule "Corporate USB Policy" --type vendor

# Delete a set
jamf-cli protect removable-storage-control-sets delete "Test Policy" --yes
```

### add-rule flags

| Flag | Description |
|------|-------------|
| `--type` | Rule type: `vendor`, `serial`, `product`, `encryption` (required) |
| `--mount-action` | Mount action: `ReadWrite`, `ReadOnly`, `Prevented` (required) |
| `--apply-to` | Apply to: `All`, `Encrypted`, `Unencrypted` (default: `All`) |
| `--vendors` | Comma-separated vendor identifiers (for vendor rules) |
| `--serials` | Comma-separated serial numbers (for serial rules) |
| `--yes` | Skip confirmation when replacing an existing rule of the same type |

## Action Configs (`ac`)

Action configurations define what happens when an analytic triggers a detection — e.g., alerts, notifications, or webhook integrations.

```bash
# List all action configurations
jamf-cli protect action-configs list

# Get an action configuration by name
jamf-cli protect action-configs get "Alert Config"

# Export an action configuration
jamf-cli protect action-configs export "Alert Config"

# Create or update an action configuration
jamf-cli protect action-configs apply --from-file action-config.json --yes

# Delete an action configuration
jamf-cli protect action-configs delete "Old Config" --yes
```

## Telemetry

Telemetry configurations control which endpoint telemetry data Jamf Protect collects — log files, performance metrics, file hashing, and Endpoint Security events.

```bash
# List all telemetry configurations
jamf-cli protect telemetry list

# Get a telemetry configuration by name
jamf-cli protect telemetry get "Standard Telemetry"

# Export a telemetry configuration
jamf-cli protect telemetry export "Standard Telemetry"

# Create or update a telemetry configuration
jamf-cli protect telemetry apply --from-file telemetry.json --yes

# Delete a telemetry configuration
jamf-cli protect telemetry delete "Test Config" --yes
```

## Custom Prevent Lists (`cpl`)

Custom prevent lists let you block specific hashes, paths, or other indicators.

```bash
# List all custom prevent lists
jamf-cli protect custom-prevent-lists list

# Get a prevent list by name
jamf-cli protect custom-prevent-lists get "Blocked Hashes"

# Export a prevent list
jamf-cli protect custom-prevent-lists export "Blocked Hashes"

# Create or update from a JSON file
jamf-cli protect custom-prevent-lists apply --from-file prevent-list.json --yes

# Create or update from inline flags
jamf-cli protect custom-prevent-lists apply \
  --name "Blocked Hashes" \
  --type HASH \
  --list "abc123,def456,789ghi"

# Delete a prevent list
jamf-cli protect custom-prevent-lists delete "Old List" --yes
```

## Unified Logging Filters (`ulf`)

Unified logging filters collect entries from the macOS Unified Logging system matching a predicate expression.

```bash
# List all unified logging filters
jamf-cli protect unified-logging-filters list

# Get a filter by name
jamf-cli protect unified-logging-filters get "Auth Events"

# Export a filter to YAML (community schema)
jamf-cli protect unified-logging-filters export "Auth Events"

# Create or update a filter from JSON
jamf-cli protect unified-logging-filters apply --from-file filter.json --yes

# Import a single YAML file
jamf-cli protect unified-logging-filters import --file auth-events.yaml

# Import a directory of YAML files (creates new, updates existing)
jamf-cli protect unified-logging-filters import --dir ./ulf-filters/

# Delete a filter
jamf-cli protect unified-logging-filters delete "Old Filter" --yes
```

> **Note:** Like analytics, the `import` command uses the community YAML schema. Existing filters (matched by name) are updated; new filters are created.

## Unified Logging Filter Sets (`ulfs`) — v1.27.0+

Filter sets group unified logging filters for assignment to plans — the ULF analogue of analytic sets. Attach them to a plan via the `unifiedLoggingFilterSets` field in `plans apply`.

```bash
# List all filter sets
jamf-cli protect unified-logging-filter-sets list

# Get a set by name
jamf-cli protect ulfs get "Auth Logging"

# Export a set (filters referenced by name — portable across tenants)
jamf-cli protect ulfs export "Auth Logging"

# Create or update a set
jamf-cli protect ulfs apply --from-file set.json --yes

# Build one incrementally
echo '{"name":"Auth Logging","description":"Authentication events","filters":[]}' \
  | jamf-cli protect ulfs apply
jamf-cli protect ulfs add-filter "Auth Logging" --filter "Auth Events"

# Remove a filter from a set
jamf-cli protect ulfs remove-filter "Auth Logging" --filter "Old Filter"

# Delete a set
jamf-cli protect ulfs delete "Stale Logging" --yes
```

`add-filter` / `remove-filter` are read-modify-write and idempotent — re-running either is a no-op.

> **Note:** The server refuses to delete a set that is still assigned to a plan; detach it from the plan first. Deleting a *filter* cascades it out of any sets. The read-only `plans` back-reference on a set is shown by `list`/`get` but excluded from `export`, which keeps exports portable.

## Alerts

View and manage Jamf Protect security alerts.

```bash
# List all alerts
jamf-cli protect alerts list

# Get an alert by UUID
jamf-cli protect alerts get "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

# Show alert counts by status
jamf-cli protect alerts status-counts

# Bulk-update alert status (New, InProgress, or Resolved)
jamf-cli protect alerts update-status \
  --uuid "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" \
  --uuid "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy" \
  --status Resolved
```

## Insights (`ins`)

CIS benchmark insights track per-control compliance across your fleet.

```bash
# List all CIS benchmark insights
jamf-cli protect insights list
jamf-cli protect insights list

# Enable or disable an insight by label
jamf-cli protect insights enable "CIS 1.1 Software Updates"
jamf-cli protect insights disable "CIS 5.2.3 Password Policy"

# List computers affected by a specific insight
jamf-cli protect insights computers "CIS 1.1 Software Updates"

# Get today's fleet CIS compliance score
jamf-cli protect insights compliance-score

# Get historical compliance score for a specific date
jamf-cli protect insights compliance-score --date 2026-03-12
```

## Audit Logs

View the Jamf Protect audit log — records of API operations, user actions, and configuration changes.

```bash
# List audit logs (defaults to last 7 days)
jamf-cli protect audit-logs list

# Filter by date range (RFC3339 format, max 7-day window)
jamf-cli protect audit-logs list \
  --start 2026-04-06T00:00:00Z \
  --end 2026-04-13T00:00:00Z

# Machine-readable output for log ingestion
jamf-cli protect audit-logs list -o json --no-input
```

## Permissions

Show the RBAC permissions granted to the current API client.

```bash
# List read and write permissions for the authenticated API client
jamf-cli protect permissions
jamf-cli protect permissions -o json
```

Useful for verifying that your API client has the correct privileges before running commands that require specific permissions.

## Roles

Roles define access permissions for users, groups, and API clients in Jamf Protect.

```bash
# List all roles
jamf-cli protect roles list

# Get a role by name
jamf-cli protect roles get "Analyst"

# Export a role
jamf-cli protect roles export "Analyst"

# Create or update a role
jamf-cli protect roles apply --from-file role.json --yes

# Delete a role
jamf-cli protect roles delete "Temp Role" --yes
```

## Users

```bash
# List all users
jamf-cli protect users list

# Get a user by email
jamf-cli protect users get admin@company.com

# Export a user
jamf-cli protect users export admin@company.com

# Create or update a user
jamf-cli protect users apply --from-file user.json --yes

# Delete a user
jamf-cli protect users delete admin@company.com --yes
```

## Groups

```bash
# List all groups
jamf-cli protect groups list

# Get a group by name
jamf-cli protect groups get "Security Analysts"

# Export a group
jamf-cli protect groups export "Security Analysts"

# Create or update a group
jamf-cli protect groups apply --from-file group.json --yes

# Delete a group
jamf-cli protect groups delete "Old Group" --yes
```

## API Clients (`apic`)

```bash
# List all API clients
jamf-cli protect api-clients list

# Get an API client by name
jamf-cli protect api-clients get "CI Pipeline"

# Export an API client
jamf-cli protect api-clients export "CI Pipeline"

# Create or update an API client
jamf-cli protect api-clients apply --from-file api-client.json --yes

# Delete an API client
jamf-cli protect api-clients delete "Unused Client" --yes
```

## Data Forwarding (`df`)

Data forwarding is a singleton configuration controlling where Protect sends event data (S3, Sentinel, etc.).

```bash
# Get current data forwarding settings
jamf-cli protect data-forwarding get

# Update data forwarding settings
jamf-cli protect data-forwarding update --from-file data-forwarding.json
cat data-forwarding.json | jamf-cli protect data-forwarding update
```

## Data Retention (`dr`)

Data retention is a singleton configuration controlling how long Protect stores event data.

```bash
# Get current data retention settings
jamf-cli protect data-retention get

# Update data retention settings
jamf-cli protect data-retention update --from-file data-retention.json
```

## Downloads

Download installer packages, configuration profiles, and certificates from your Protect tenant.

```bash
# Show download metadata (version, URLs, availability)
jamf-cli protect downloads summary

# Download the Jamf Protect installer package
jamf-cli protect downloads installer

# Download to a specific path
jamf-cli protect downloads installer -O /tmp/JamfProtect.pkg

# Download the uninstaller package
jamf-cli protect downloads uninstaller

# Download configuration profiles
jamf-cli protect downloads pppc-profile
jamf-cli protect downloads tamper-prevention-profile
jamf-cli protect downloads network-content-filter-profile   # v1.21.0+

# Download certificates
jamf-cli protect downloads root-ca
jamf-cli protect downloads csr
jamf-cli protect downloads websocket-auth
```

> **Since v1.21.0:** `pppc-profile`, `tamper-prevention-profile`, and `network-content-filter-profile` accept `--unsigned`, which strips the profile's signature envelope before writing it to disk:
>
> ```bash
> jamf-cli protect downloads network-content-filter-profile --unsigned -O ./NetworkContentFilter.mobileconfig
> ```
>
> Jamf Pro signs profiles itself on upload and rejects pre-signed input, so `--unsigned` is what you want before feeding the file into Jamf Pro (e.g. via `--mobileconfig-file` on `classic-macos-config-profiles apply` — see [[Jamf Pro Commands#Deploying from a .mobileconfig file]]). This is unrelated to `--sign` on `protect plans config-profile <name>`, which asks the Protect API to *add* a signature to an otherwise-unsigned profile — the opposite direction. `network-content-filter-profile` requires `jamfprotect-go-sdk` v0.7.0+ (bundled since v1.21.0) and errors if the tenant has no network content filter profile configured.

## Config Freeze (`cf`)

Config freeze prevents changes to the Protect configuration from the console.

```bash
# Get config freeze status
jamf-cli protect config-freeze get

# Enable config freeze
jamf-cli protect config-freeze enable

# Disable config freeze
jamf-cli protect config-freeze disable
```

## Connections

Identity provider connections are read-only.

```bash
# List all identity provider connections
jamf-cli protect connections list
```

## Auth Token

Print a valid Jamf Protect access token. The token is automatically refreshed if expired. Useful for debugging API calls with `curl` or feeding a token into another tool without managing the OAuth2 flow yourself.

```bash
# Print token as JSON (includes expiry)
jamf-cli protect auth token

# Extract just the token string for scripting
jamf-cli protect auth token --field token

# Force a fresh token exchange (ignores cache)
jamf-cli protect auth token --refresh
```

Output:

```json
{
  "token": "eyJhbGciOi...",
  "expires_at": "2026-04-15T15:30:00Z"
}
```

| Flag | Description |
|------|-------------|
| `--refresh` | Force a new token exchange, ignoring any cached token |
