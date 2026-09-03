# Protect Workflows

Copy-paste recipes for Jamf Protect administration. For command details, see [[Jamf Protect Commands]]. For shared patterns (apply, scaffold, export), see [[CLI Patterns]].

## Instance Overview

```bash
# Full instance dashboard: endpoint counts, security config, alerts, compliance, roles
jamf-cli protect overview

# Machine-readable overview for alerting pipelines
jamf-cli protect overview -o json
```

## Import Community Analytics and Build a Detection Set

The [jamf/jamfprotect](https://github.com/jamf/jamfprotect) repository provides community-maintained analytics in YAML format. This walkthrough imports the [OpenClaw agentic AI detections](https://github.com/jamf/jamfprotect/tree/main/custom_analytic_detections/agentic_detections), creates an analytic set for them, and wires them together.

### Import the analytics

```bash
# Clone the community repository
git clone --depth 1 https://github.com/jamf/jamfprotect.git

# Import the OpenClaw agentic detections
jamf-cli protect analytics import \
  --dir jamfprotect/custom_analytic_detections/agentic_detections/
```

Output:

```
Created analytic "OpenClawDirectoryCreated"
Created analytic "OpenClawGatewayPersistence"
Created analytic "OpenClawInstallation"
Created analytic "OpenClawOnboard"
Created analytic "OpenClawSkillsInstallClawhub"
```

> **Note:** The `import` command is idempotent — existing analytics (matched by name) are updated, new ones are created. Re-running the same import is safe.

### Create an analytic set with the imported analytics

Analytic sets reference analytics by name, so you can create the set in one step:

```bash
# Create a set referencing the OpenClaw analytics by name
echo '{
  "name": "OpenClaw Detections",
  "description": "Community analytics for detecting OpenClaw agentic AI activity",
  "types": ["Report"],
  "analytics": [
    "OpenClawDirectoryCreated",
    "OpenClawGatewayPersistence",
    "OpenClawInstallation",
    "OpenClawOnboard",
    "OpenClawSkillsInstallClawhub"
  ]
}' | jamf-cli protect analytic-sets apply
```

Alternatively, build the set incrementally:

```bash
# Create an empty set first
echo '{"name":"OpenClaw Detections","description":"OpenClaw agentic AI detections","types":["Report"],"analytics":[]}' \
  | jamf-cli protect analytic-sets apply

# Add analytics one at a time
jamf-cli protect analytic-sets add-analytic "OpenClaw Detections" --analytic OpenClawDirectoryCreated
jamf-cli protect analytic-sets add-analytic "OpenClaw Detections" --analytic OpenClawGatewayPersistence
jamf-cli protect analytic-sets add-analytic "OpenClaw Detections" --analytic OpenClawInstallation
```

> **Note:** Adding an analytic that already exists in the set is a no-op — safe to run repeatedly.

### Add the set to a plan

Plans reference all components by name, so you can export, edit, and re-apply:

```bash
# Export the current plan — all references are human-readable names
jamf-cli protect plans export "Production Plan" > plan.json

# Add the OpenClaw set using jq
jq '.analyticSets += [{"name": "OpenClaw Detections", "type": "Report"}]' plan.json \
  | jamf-cli protect plans apply --yes
```

### Import other community analytics

```bash
# Import all custom analytics
jamf-cli protect analytics import \
  --dir jamfprotect/custom_analytic_detections/

# Import smartcard-related detections only
jamf-cli protect analytics import \
  --dir jamfprotect/custom_analytic_detections/smartcard_config_activity/

# Import a single analytic
jamf-cli protect analytics import \
  --file jamfprotect/custom_analytic_detections/webapp_created.yaml
```

## Export/Import Round-Trip

Back up a configuration, migrate between tenants, or version-control your Protect settings. Exported files use **names** for all references (not IDs/UUIDs), making them portable across tenants and human-readable for review.

```bash
# Export a plan to JSON — all references are names
jamf-cli protect plans export "Production Plan" > plan.json

# Export to YAML
jamf-cli protect plans export "Production Plan" -o yaml > plan.yaml

# Import into another tenant (names are resolved to IDs automatically)
jamf-cli protect plans apply --from-file plan.json --yes -p protect-staging

# Round-trip an analytic set — analytics referenced by name
jamf-cli protect analytic-sets export "Threat Detection" \
  | jamf-cli protect analytic-sets apply --yes -p protect-staging

# Round-trip a unified logging filter set (v1.27.0+) — filters referenced by name
jamf-cli protect ulfs export "Auth Logging" \
  | jamf-cli protect ulfs apply --yes -p protect-staging

# Export all analytics as individual YAML files
mkdir -p analytics
jamf-cli protect analytics list -o json | jq -r '.[].name' | while read name; do
  jamf-cli protect analytics export "$name" -o yaml > "analytics/${name}.yaml"
done

# Import them all into another tenant
jamf-cli protect analytics import --dir analytics/ -p protect-staging
```

> **Note:** Plans, analytic sets, and all other resources can be exported from one tenant and applied to another as long as the referenced resources (action configs, exception sets, analytics, etc.) exist by the same name in the target tenant.

> To capture or replay **every** resource in one command rather than one at a time, use `protect backup` / `protect restore` — see [Nightly Tenant Backup into Git](#nightly-tenant-backup-into-git) and [Clone a Tenant: Dev to Prod Promotion](#clone-a-tenant-dev-to-prod-promotion) below. They write the same portable, name-referenced documents these `export` commands produce, and restore resolves the references in dependency order so the "must already exist by name" caveat above is handled for you.

## Nightly Tenant Backup into Git

`protect backup` writes one file per object in the same portable form `export` produces, so a backup directory diffs cleanly and belongs in version control. This is the whole-tenant equivalent of the per-resource round-trip above.

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO=/srv/protect-config
export JAMF_CLI_ARGS='--quiet --no-input'   # note: NOT -o json — see below

cd "$REPO"
git pull --ff-only

# Capture the tenant. Stale documents from earlier runs are pruned and reported,
# so the tree always describes the tenant as it is now.
jamf-cli protect backup --output ./tenant --format yaml -p protect-prod

git add -A tenant
git diff --cached --quiet && { echo "no configuration drift"; exit 0; }
git commit -m "protect: nightly capture $(date -u +%Y-%m-%dT%H:%M:%SZ)"
git push
```

Three things to get right before this runs unattended.

**Do not put `-o json` in `JAMF_CLI_ARGS` for this step.** `--output` on `protect backup` is a destination directory, so a local flag shadows the inherited one and the `-o` shorthand is unavailable — the run would exit 2. Use `--format json` if you want JSON files. (`protect restore` takes `--input` and keeps `-o` as normal.) See [[CI/CD & Scripting]] for how `JAMF_CLI_ARGS` is applied.

**Keep the two secret-bearing documents out of the repository.** `action-configs` and `data-forwarding` are written `0600` and reported at the end of the run, because an HTTP report client's request headers are captured verbatim — a bearer token or API key among them — and data forwarding's `cloudformation` blob embeds a tenant-specific IAM ExternalId. Git records no non-execute permissions, so a clone hands every file back `0644`. Either exclude them from the capture, ignore them, or encrypt them:

```bash
# Option 1 — never capture them
jamf-cli protect backup --output ./tenant \
  --exclude action-configs,data-forwarding

# Option 2 — capture but do not commit
cat >> .gitignore <<'EOF'
tenant/action-configs/
tenant/data-forwarding.yaml
tenant/data-forwarding.json
EOF

# Option 3 — commit them encrypted (git-crypt, one-time setup)
git-crypt init
cat >> .gitattributes <<'EOF'
tenant/action-configs/** filter=git-crypt diff=git-crypt
tenant/data-forwarding.* filter=git-crypt diff=git-crypt
EOF
```

Option 1 is the safest default, but note that a backup taken with `--exclude action-configs` cannot restore the action configs a plan references by name — the restore will report them missing in the target. See [[Secrets & Keychain]].

**Decide what a partial failure should mean to the scheduler.** A resource that fails to export is recorded in `_failures.yaml` and the run continues, but the command exits non-zero so the job can tell an incomplete capture from a good one. Add `--allow-partial-failure` only if you would rather have the commit than the alert:

```bash
jamf-cli protect backup --output ./tenant --allow-partial-failure \
  || echo "backup failed outright" >&2
```

Exit codes are in [[Error Handling & Exit Codes]].

### Verify the tree before you trust it

```bash
# What did the last run prune, and what would this one prune?
jamf-cli protect backup --output ./tenant -n

# What is in the tree
find ./tenant -name '*.yaml' | wc -l
cat ./tenant/_meta.yaml          # which tenants have written here, and the last run's counts
cat ./tenant/_failures.yaml      # present only if something failed
```

`-n, --dry-run` on `protect backup` covers the pruning only. Documents are still written — that is what `--output` asked for — but nothing is deleted and every removal the run would have made is reported `[dry-run]`.

> **Never point `protect backup` at another tenant's backup directory.** Pruning is keyed on the object set of the tenant being captured right now, so it would delete the other tenant's documents for every object this one does not have. The run refuses the prune when `_meta` records a different tenant; `--no-prune` writes alongside them and records this tenant too. An unparseable `_meta` beside existing documents refuses the run outright. One directory per tenant is the shape to keep.

## Disaster Recovery: Restore a Tenant from a Backup

```bash
# 1. Preview. Nothing is sent to the API.
jamf-cli protect restore --input ./tenant -p protect-prod -n

# 2. Restore everything, in dependency order
jamf-cli protect restore --input ./tenant -p protect-prod --yes

# 3. Confirm
jamf-cli protect overview -p protect-prod
```

Restore **updates what exists and creates what does not — it never deletes.** An object present in the tenant but absent from the backup is left alone, so a restore converges the objects the backup describes and nothing else. That makes it safe to run against a live tenant, and it also means a restore is not a way to undo a *creation*.

Per-object granularity is the filesystem. There is no `--only "Production Plan"` flag; delete the files you do not want applied:

```bash
# Restore plans and their dependencies, but hold one plan back
cp -R ./tenant ./tenant-partial
ls ./tenant-partial/plans/          # find the file: "Test Plan" is written Test_Plan.yaml
rm ./tenant-partial/plans/Test_Plan.yaml
jamf-cli protect restore --input ./tenant-partial -p protect-prod --yes

# Or narrow by resource
jamf-cli protect restore --input ./tenant \
  --resources analytics,analytic-sets,plans -p protect-prod --yes

# Or restore everything except the identity objects
jamf-cli protect restore --input ./tenant \
  --exclude users,groups,roles -p protect-prod --yes
```

Object names are free text and file names are not, so a name's non-word characters collapse to `_` — `"Test Plan"` is written `Test_Plan.yaml` — and two objects whose names sanitise to the same string get a name-derived discriminator appended so neither overwrites the other. List the directory rather than guessing the file name.

Two resources are captured but never replayed and are reported when skipped: `api-clients` (the server issues a new secret on create, so a replayed client is not the original) and `data-forwarding` (its settings carry credentials the API never returns). `insights` and `connections` are captured as state documents for reference rather than replayed — the insight catalogue is Jamf-published, and identity provider connections have no create API at all. Tenant defaults — the built-in roles, the Default group, the Default Analytic Set — are skipped unless you pass `--include-defaults`.

A mixed result exits **7** (`PartialFailure`), not 1, so a job can observe both halves of a round trip the same way it observes a backup. `--allow-partial-failure` downgrades it.

> **Restore clears where `plans apply` does not.** `plans apply` treats an omitted or empty reference list as "leave existing membership unchanged"; restore's contract is that the target ends up matching the document, so an absent membership list is *sent* as empty. Without that, an analytic set someone attached to a plan after the backup was taken would survive the rollback. The one exception is `usbControlSet`, which has no explicit-null mechanism in the API — a removable storage control set detached after the backup stays attached on the tenant.

## Clone a Tenant: Dev to Prod Promotion

Because every cross-resource reference in a backup is a **name**, a backup taken from one tenant applies to another unchanged. This is the whole-tenant version of the export/import round-trip.

```bash
# 1. Capture the source tenant
jamf-cli protect backup --output ./from-dev -p protect-dev

# 2. Review what is about to land — ordinary YAML, one file per object
find ./from-dev -name '*.yaml' | sort

# 3. Hold back what should not cross the boundary. (api-clients and
#    data-forwarding are never replayed, so they need no action.)
rm -rf ./from-dev/users

# 4. Preview against the target
jamf-cli protect restore --input ./from-dev -p protect-prod -n

# 5. Apply
jamf-cli protect restore --input ./from-dev -p protect-prod --yes

# 6. Re-run to confirm idempotency: the second run should report the same
#    objects applied and nothing failed
jamf-cli protect restore --input ./from-dev -p protect-prod --yes
```

To confirm the clone landed, capture the target and diff the two trees:

```bash
jamf-cli protect backup --output ./from-prod -p protect-prod
diff -r ./from-dev ./from-prod
```

`_meta` differs by construction — it records the tenant that wrote the directory and when — and so does anything you deleted from the source tree in step 3.

Exactly two fields legitimately differ after a clone, and both are correct:

| Field | Why it differs |
|---|---|
| A plan's `commsConfig.fqdn` | The region-assigned IoT endpoint. The target keeps its own. |
| An exception's `analyticUuid` | Rebound by name against the target. Custom analytics get per-tenant UUIDs, so **equality here would mean the rebinding failed.** |

Everything else should match. A verified cross-tenant run: 26 documents applied, 0 failed, the re-run idempotent, and 24 of 32 files byte-identical with all 8 differences accounted for.

> An exception set's target analytic is exported by **name** as well as UUID, and a foreign `analyticUuid` is *rejected* rather than silently accepted — the server answers `createExceptionSet: Action blocked due to dependencies on this resource.`, which names neither the analytic nor the uuid nor the reason. That is why exception sets are restored after the analytics they reference, and why you should not hand-edit a UUID in an exported document.

## Port Analytic Severity Overrides Between Tenants

Jamf-managed analytics cannot be edited — the server refuses `analytics apply` against any of them. What a tenant *can* change is an overlay: the severity the analytic is reported at, and the actions it triggers. That overlay is a tenant's own data and does not travel with `analytics export`, which emits only the community YAML definition and silently drops it.

```bash
# What has this tenant customised?
jamf-cli protect analytics overrides list -p protect-dev

# Port the whole overlay to another tenant
jamf-cli protect analytics overrides export -p protect-dev \
  | jamf-cli protect analytics overrides apply --yes -p protect-prod

# Or keep it in version control alongside the rest of the config
jamf-cli protect analytics overrides export -p protect-prod > overrides.json
git add overrides.json && git commit -m "protect: analytic overlay"

# Replay from the file
jamf-cli protect analytics overrides apply --from-file overrides.json --yes -p protect-prod
```

`apply` is convergent: an absent half of an entry means "no override" and is cleared, so re-applying the same document is idempotent and the target ends up matching the document. Entries naming an analytic that is absent from the target, or that is custom rather than Jamf-managed, are reported and skipped; the rest still apply. A refused entry is reported and the run continues, and the command exits non-zero at the end with both counts.

For a one-off adjustment, use `set` instead — only the flags you pass are sent, so an omitted flag leaves that half of the overlay alone:

```bash
# Downgrade one analytic without touching its actions
jamf-cli protect analytics overrides set BlazingKeylogger --severity Low

# Change the actions without touching the severity
jamf-cli protect analytics overrides set BlazingKeylogger \
  --action Report --action 'Alert={"notify":true}'

# Remove one half, or both
jamf-cli protect analytics overrides set BlazingKeylogger --clear-severity
jamf-cli protect analytics overrides clear BlazingKeylogger --yes
```

> **`analytics list` shows Jamf's baseline severity, not the effective one.** An analytic overridden to `Low` still reads `High` there. Use `overrides list`, which shows baseline, tenant and effective side by side — this is the usual reason an override looks like it did not take.

`protect backup` captures the overlay as the `analytic-overrides` resource and `protect restore` replays it, so a whole-tenant capture already covers this. Port it separately when you want the detections' severity policy promoted on its own schedule.

## Download Installer Package

Download the Jamf Protect agent installer and related artifacts for deployment through Jamf Pro or another MDM.

```bash
# Check available downloads
jamf-cli protect downloads summary

# Download the installer package
jamf-cli protect downloads installer

# Download to a specific path
jamf-cli protect downloads installer -O /tmp/JamfProtect.pkg

# Download the uninstaller
jamf-cli protect downloads uninstaller

# Download all configuration profiles
jamf-cli protect downloads pppc-profile
jamf-cli protect downloads tamper-prevention-profile

# Download certificates
jamf-cli protect downloads root-ca
jamf-cli protect downloads csr
```

## Download Configuration Profiles

Download plan-specific configuration profiles for MDM deployment.

```bash
# Download the mobileconfig for a plan
jamf-cli protect plans config-profile "Default Plan"

# Download a signed profile
jamf-cli protect plans config-profile "Default Plan" --sign

# Exclude specific payloads
jamf-cli protect plans config-profile "Default Plan" --no-pppc --no-system-extension

# Save to a specific path for MDM upload
jamf-cli protect plans config-profile "Default Plan" -O /path/to/deploy.mobileconfig
```

## Manage USB Control Rules

Build and update removable storage control policies from the command line.

```bash
# Create a new USB control set
echo '{"Name":"Corporate USB Policy","DefaultMountAction":"Prevented"}' \
  | jamf-cli protect removable-storage-control-sets apply

# Add a vendor exception (allow SanDisk read-only)
jamf-cli protect removable-storage-control-sets add-rule "Corporate USB Policy" \
  --type vendor \
  --mount-action ReadOnly \
  --vendors "SanDisk"

# Add an encryption rule (allow encrypted volumes full access)
jamf-cli protect removable-storage-control-sets add-rule "Corporate USB Policy" \
  --type encryption \
  --mount-action ReadWrite

# Review the current state
jamf-cli protect removable-storage-control-sets get "Corporate USB Policy" -o json

# Remove the vendor rule
jamf-cli protect removable-storage-control-sets remove-rule "Corporate USB Policy" --type vendor

# Export the full set for version control
jamf-cli protect removable-storage-control-sets export "Corporate USB Policy" > usb-policy.json
```

## Manage Exception Sets

Create and modify exception sets to reduce false positives without editing analytics.

```bash
# Create an exception set for development tools
echo '{"Name":"Developer Tools","Description":"Exceptions for dev workflows"}' \
  | jamf-cli protect exception-sets apply

# Add a path exception
jamf-cli protect exception-sets add-exception "Developer Tools" \
  --type Path \
  --value "/usr/local/bin/my-tool" \
  --ignore-activity IGNORE_ACTIVITIES

# Add another exception
jamf-cli protect exception-sets add-exception "Developer Tools" \
  --type Path \
  --value "/opt/homebrew/bin/brew"

# Review the exception set
jamf-cli protect exception-sets get "Developer Tools" -o json

# Remove an exception
jamf-cli protect exception-sets remove-exception "Developer Tools" \
  --type Path \
  --value "/opt/homebrew/bin/brew"

# Export for backup
jamf-cli protect exception-sets export "Developer Tools" > dev-exceptions.json
```

## Group Unified Logging Filters into a Set — v1.27.0+

Filter sets let you assign a batch of unified logging filters to a plan as a unit, rather than managing them one by one.

```bash
# Import the filters you want to group (community YAML schema)
jamf-cli protect unified-logging-filters import --dir ./ulf-filters/

# Create an empty set
echo '{"name":"Auth Logging","description":"Authentication and login events","filters":[]}' \
  | jamf-cli protect ulfs apply

# Add filters one at a time (idempotent)
jamf-cli protect ulfs add-filter "Auth Logging" --filter "Auth Events"
jamf-cli protect ulfs add-filter "Auth Logging" --filter "Screen Sharing"

# Attach the set to a plan
jamf-cli protect plans export "Production Plan" > plan.json
jq '.unifiedLoggingFilterSets += ["Auth Logging"]' plan.json \
  | jamf-cli protect plans apply --yes

# Confirm which plans use the set
jamf-cli protect ulfs get "Auth Logging" -o table
```

> **Note:** A set assigned to a plan cannot be deleted until it is detached. Deleting an individual filter removes it from every set automatically.
