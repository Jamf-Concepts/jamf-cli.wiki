# Jamf Security Cloud Commands

Jamf Security Cloud commands live under the `security` namespace (alias `sec`). For shared CLI patterns (scaffold, `--set`, dry-run, destructive confirmation), see [[CLI Patterns]].

```
jamf-cli security <resource> <action> [flags]
```

## Two halves, two credentials

Two different APIs serve Jamf Security Cloud. They take two different sets of credentials, and one `security` profile can carry both.

| Half | Marker in `--help` | Resources | Served on | Credentials from |
|------|--------------------|-----------|-----------|------------------|
| **Radar API** | `(Security Cloud · Radar API)` | `risk`, `device-lifecycle`, `stream`, `status`, `verification`, `well-known`, `jwks` (seven, and no others) | `api.wandera.com` / `sse.jamf.com` | `jamf-cli security setup` (three scoped application ID/secret pairs) |
| **Platform gateway** | `(Security Cloud · platform gateway)` | everything else: `dns-*`, `ztna-*`, `content-categories`, `device-groups`, `uem-*`, `enrollment-activation-profiles` | `https://{region}.api.jamfcloud.com/securitycloud/…` | `jamf-cli platform setup` (a platform gateway credential) |

Every command says which one serves it, in two places. Its `Short` carries it in words, which is also what `security <TAB>` shows, since shell completion uses `Short`:

```bash
jamf-cli security --help
#   dns-zones          Manage dns-zones (Security Cloud · platform gateway)
#   risk               Manage risk (Security Cloud · Radar API)
```

And the command catalog carries the same fact as an `api` field (`platform-gateway` or `radar`), for scripts:

```bash
jamf-cli commands -o json | jq -r '.[] | select(.product=="security") | .command + "  " + (.api // "")'

# Just the gateway-served half
jamf-cli commands -o json | jq -r '.[] | select(.product=="security" and .api=="platform-gateway") | .command'
```

`security setup` declares neither: it writes credentials and calls no API.

## Authentication Model

### The Radar half

Unlike Jamf Pro, Protect, and School, the Radar APIs provision a **separate application ID/secret pair per API**. Each of Risk, Device Lifecycle, and Shared Signals & Events is its own "Security Integration" under **Settings > Security Integrations** in the Radar portal, and the JWT you get back is scoped to exactly one API.

`jamf-cli` tracks all three credential pairs independently. Configure whichever you have access to. A command for an unconfigured API fails on its own, naming that API, rather than the whole namespace refusing to start:

```json
{
  "error": "general",
  "exitCode": 1,
  "exitCodeName": "general",
  "message": "list: Risk API credentials are not configured; run 'jamf-cli security setup'"
}
```

Device Lifecycle and SSE produce the equivalent message for themselves. A profile carrying only the gateway credential runs every gateway-served command and reports exactly which Radar pair is missing when you reach for one.

There is **no per-tenant URL** to configure. All three APIs share one global production host, and tenancy is carried inside the credentials themselves. (Environment/profile overrides for the host exist in case regional or sandbox hosts appear; see [[Configuration & Profiles#Jamf Security Cloud]].)

### The platform gateway half

The DNS, ZTNA, content-category, device-group, UEM Connect and enrollment resources are served on the Jamf Platform gateway. They need a **platform gateway credential** (an API integration created in Jamf Account) rather than the Radar pairs. Set that up with `jamf-cli platform setup`, or by hand:

```bash
# Platform environment scope — the level to prefer, and verified to reach
# the whole gateway-served Security Cloud surface
jamf-cli config add-profile my-jsc \
  --url https://eu.api.jamfcloud.com \
  --auth-method platform \
  --environment-id <platform-environment-id>

# Tenant scope — the legacy level
jamf-cli config add-profile my-jsc-tenant \
  --url https://eu.api.jamfcloud.com \
  --auth-method platform \
  --tenant-id <security-cloud-tenant-id>
```

A gateway-served command with no platform credentials resolved fails with `this command requires platform gateway auth` and a `config add-profile` line. See [[Platform API GA Migration]] for regions, scope levels and the GA base URL.

> **Which scope level.** An **environment-scoped** credential is wire-verified to reach every gateway-served Security Cloud command: content categories, DNS, ZTNA, UEM Connect and device groups all answered 200 on one EU environment credential. That is the recommended level for new integrations, and the one to prefer here. Tenant scope (`X-Tenant-Id`) is the legacy level; a tenant credential that lacks the Security Cloud grants answers `403 BAD_PERMISSIONS`, which is a grants answer rather than a statement that the level cannot work. But `device-groups` has a scope-specific gateway fault under it, [noted below](#device-groups-device-groups). The two levels are mutually exclusive: supplying both is refused.

### One profile, both halves

`security setup` and `platform setup` both **merge** into the named profile rather than replacing it, so you can run both against one profile name and end up with a profile that reaches everything:

```bash
jamf-cli security setup --profile-name jsc    # Radar pairs
jamf-cli platform setup --profile-name jsc    # gateway credential + scope
jamf-cli -p jsc security risk list            # Radar
jamf-cli -p jsc security dns-zones list       # gateway
```

On a re-run, a pair you skip is left as it was rather than removed. To drop a pair, remove the profile (`jamf-cli config remove-profile <name>`) and run setup again with only what you want.

## Aliases

| Command | Alias |
|---------|-------|
| `security` | `sec` |
| `device-lifecycle` | `lifecycle`, `dl` |
| `enrollment-activation-profiles` | `eap` |

`enrollment-activation-profiles` keeps its long name because the spec tag it derives from is shared with UEM Connect's deploy-only `uem-activation-profiles`. Use `eap`.

## Setup

```bash
# Radar APIs — interactive wizard, one application ID/secret pair per API
jamf-cli security setup

# Save under a custom profile name (default: "security")
jamf-cli security setup --profile-name radar

# Platform gateway half (default profile name: "platform")
jamf-cli platform setup
```

The Radar wizard prompts for the Risk, Device Lifecycle, and Shared Signals & Events application ID/secret pairs in turn. **Leave an application ID blank to skip that API.** Secrets are stored in the system keychain. See [[Setup Guide#Jamf Security Cloud Quick Start]] for the full walkthrough.

### `security setup` flags

| Flag | Description |
|------|-------------|
| `--profile-name` | Profile name (default: `security`) |

`security setup` always collects credentials through interactive prompts with hidden input, so it cannot be run with `--no-input`. For CI/CD, use environment variables:

| Variable | API |
|----------|-----|
| `JAMFSECURITY_RISK_CLIENT_ID` / `_SECRET` | Risk |
| `JAMFSECURITY_LIFECYCLE_CLIENT_ID` / `_SECRET` | Device Lifecycle |
| `JAMFSECURITY_SSE_CLIENT_ID` / `_SECRET` | Shared Signals & Events |
| `JAMFSECURITY_URL`, `JAMFSECURITY_SSE_URL` | Host overrides (rarely needed) |

Set both halves of a pair or neither: an ID via env with the secret coming from a profile is refused. The gateway half reads the ordinary platform variables (`JAMF_URL`, `JAMF_CLIENT_ID`, `JAMF_CLIENT_SECRET`, and either `JAMF_ENVIRONMENT_ID` or `JAMF_TENANT_ID`, not both). See [[Configuration & Profiles#Jamf Security Cloud]].

## Request bodies on write commands

Every `security` write command that takes a body, on both halves, accepts the same inputs, and `--scaffold` prints the template:

```bash
jamf-cli security dns-zones create --scaffold > zone.json
# ... edit zone.json ...
jamf-cli security dns-zones create --from-file zone.json

# Or skip the file entirely — the body can arrive on stdin
jamf-cli security dns-zones create --scaffold | vipe | jamf-cli security dns-zones create

# Overlay individual fields onto the body, or build a small body outright
jamf-cli security dns-zones create --from-file zone.json --set name=corp-internal
```

| Flag | Behaviour |
|------|-----------|
| `--from-file <path>` | Request body from a **JSON or YAML** file. Omit it and the body is read from **stdin** |
| `--set key=value` | Repeatable, supports `nested.keys`; **overlays onto** the body |
| `--scaffold` | Print an example body and exit (no auth needed) |

Points worth knowing:

- The flag is `--from-file`, the same name Jamf Pro's modern and Classic commands use, and the same one Protect and School use. It was `--file` on Platform and Security Cloud alone until those were unified. **That spelling is gone rather than deprecated** — `--file` now answers `unknown flag: --file` with `hint: did you mean --from-file?` and exit 2, so a script passing it fails loudly instead of two spellings surviving in parallel. The hint is looked up rather than guessed by edit distance (which would have suggested `--field`, an output selector), and it appears in the `hint` field of `-o json` rather than only on stderr. (`--file` does still mean an *upload* payload on the commands that send one, such as `pro packages upload`. That is a different thing: there is no pipe equivalent, because the transport needs a filename and a length.)
- **Stdin works** when `--from-file` is absent. An empty pipe is not a body: a CI runner hands every process a stdin that is not a terminal and carries nothing, so that reads as "no body given". A named `--from-file` that is empty *is* an error — naming a file and not naming one are different instructions.
- `--set` here **overlays** onto a `--from-file` or piped body. Classic's `--set` differs: it builds the whole body and refuses to be combined with a file.
- `--set` **refuses to overwrite a non-object field** rather than discarding it: `--set ipsec.esp.lifetimeInSec=14400` over a body whose `ipsec` is a string answers `cannot set nested key under non-object field "ipsec"`. Silently replacing it is a data-loss edit reported as success.
- `--set` builds an *object*, so it cannot express a request body that is a **top-level JSON array**. `dns-custom-hostname-mappings update` is one; use `--from-file` for it.
- **A piped body over 10MB is refused**, not truncated: `stdin body exceeds 10MB; use --from-file for a larger payload`. The cap previously returned `io.EOF`, indistinguishable from real end-of-input, and a cut YAML document still parses — so a long desired-state document lost its trailing fields and reported success. Use `--from-file` for a payload that size.
- `--out-file`, `--select`, `--compact`, `--quiet` and `--no-hints` work on every command in the namespace; `--select` and `--compact` narrow rows for every column format.
- **Enum-constrained fields list their values in `--help`**, under `Allowed values:`, one line per dotted field path. A `[]` suffix on the path means the constraint is on each array *element*: `ipsec.esp.encryption[]: 3des, aes128, aes256` means every element of that array must be one of the three. A scaffold cannot show this; it renders an enum as `""`.
- A scaffold shows **one specimen element** inside an array of objects, and prefers a spec example over a placeholder. It is a template to edit, never something to pipe through unread.
- `-n, --dry-run` is honoured on these writes: the method, resolved path and body go to **stderr** and nothing is sent. The preview comes **before** the confirmation prompt, so `-n` works on destructive commands without `--yes`.
- An empty list prints `[]`, never `null`, so it is safe to pipe into `jq`.

## `apply`: create-or-update by name

Five gateway resources take `apply`, the same idempotent verb the `pro` namespace has: `dns-zones`, `ztna-apps`, `ztna-gateways`, `ztna-grouped-gateways` and `device-groups`. (`platform ai-policies` is the sixth, outside this namespace; see [[Jamf Platform Commands]].)

`apply` reads a body, takes the `name` out of it, and looks that name up in the collection. Absent, it creates. Present, it updates — after a confirmation, since you asked for "apply" and may not have known the name was taken. `--yes` skips the prompt, which is what a pipeline wants.

```bash
# Idempotent: run it twice, get one gateway
jamf-cli security ztna-gateways apply --from-file gateway.yaml --yes

# Scaffold, edit, apply — no temp file
jamf-cli security ztna-gateways apply --scaffold | vipe | jamf-cli security ztna-gateways apply --yes

# Which branch would run? The lookup is a read, so -n answers honestly
jamf-cli security dns-zones apply --from-file zone.yaml --dry-run
# [dry-run] Would create dns-zone "corp-internal"
# [dry-run] POST /securitycloud/v1/dns/zones
```

Four things to know:

- **The name comes from the body, never a flag.** `apply`'s contract is that the input is the desired state and carries its own identity, so there is no `--name` to disagree with it. A body with no `name`, or a `name` that is not a non-empty string, is refused before anything is sent.
- **Four of the five update with PATCH, so fields you omit keep their current values.** `device-groups` is the exception: its update is a `PUT` and replaces the group wholesale. `pro` and `classic` `apply` replace too, because those resources publish a PUT. Each command's `--help` says which it has. If you mean "make it exactly this", send a complete body — `--scaffold` prints one.
- **A failed lookup is not a create.** Only a genuine "not found" takes the create branch; an auth error or a 5xx during the lookup aborts, because treating a failed read as absence is how you get a duplicate.
- **The lookup and the create are two requests**, so two runs racing on the same absent name — a CI retry, or concurrent jobs — can both create one. No spec in this namespace declares a name-uniqueness `409`, so the server is not a backstop. Serialise `apply` per resource where that matters.

The name lookup lists the collection and matches client-side, accumulating matches across **every** page before deciding: a name repeated either side of a 100-item page boundary is an ambiguity error rather than a silent resolution to whichever copy sorted first. A name that matches an item the list returns **no ID** for is reported as exactly that, rather than as "not found" — which for `apply` used to read as "create it". [Device groups](#device-groups-device-groups) are the live case.

`apply` also carries the same `jamf:scopes` annotation its sibling verbs carry, which it lacked before v1.29.0 — so the scope-level note the CLI appends to a missing-scope `400` now fires for it, and it appears under `scopes` in `jamf-cli commands -o json`.

The Radar half has no `apply` and should not: `/sse/v1/stream` and `/sse/v1/status` are singletons whose `update` is already an idempotent create-or-replace, `/risk/v1/override`, `/sse/v1/verification` and the device-lifecycle purge are actions, and `/risk/v2/devices` is read-only. There is no named collection to resolve against. A generator test (`TestNoSecurityResourceQualifiesForApply`) fails if a spec refresh ever adds one.

## Radar API commands

### Device Risk (`risk`)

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
jamf-cli security risk override --from-file override.json

# Set the scalar fields inline (combine with a body file for deviceIds)
jamf-cli security risk override --set risk=<risk-level> --set source="manual review"
```

#### `risk list` flags

| Flag | Description |
|------|-------------|
| `--guid` | Return a single device by its `guid` |
| `--external-id` | Return a single device by its `externalId` |

#### `risk override` body

```json
{
  "deviceIds": [],
  "risk": "",
  "source": ""
}
```

> `deviceIds` is declared upstream as an array with **no element schema at all**, so `--scaffold` can only render `[]`: there is nothing for the CLI to describe. It is the one opaque array in the Security Cloud surface; every other empty `[]` in a scaffold is an array of plain scalars (IDs, IPs, hostnames, subnets).

### Device Lifecycle (`device-lifecycle`, `dl`)

Purge devices from Jamf Security Cloud. **The most destructive command in the CLI**: it requires `--yes` or an interactive confirmation. Requires the **Device Lifecycle** API credentials.

```bash
# Scaffold, edit (fill externalIds and/or guids), then purge
jamf-cli security device-lifecycle purge --scaffold > purge.json
# ... edit purge.json ...

# Preview first — the dry-run preview is printed before any confirmation prompt,
# so this works without --yes
jamf-cli security dl purge --from-file purge.json --dry-run

# Execute
jamf-cli security dl purge --from-file purge.json --yes
```

#### `device-lifecycle purge` body

```json
{
  "externalIds": [],
  "guids": []
}
```

> `jamf-cli` fills the customer ID in from the Device Lifecycle credentials at request time, and it is never user-facing. A body that scopes nothing is refused before the preview, since there is nothing worth previewing about a request that cannot be built.

### Shared Signals & Events (SSE)

Configure and monitor the Jamf Security Cloud Shared Signals & Events transmitter, an OpenID Shared Signals Framework stream. Requires the **Shared Signals & Events** API credentials.

#### Stream configuration (`stream`)

```bash
# Get the current event stream configuration
jamf-cli security stream get

# Create or replace the event stream configuration
jamf-cli security stream update --from-file stream.json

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

#### Stream status (`status`)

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

#### Verification (`verification`)

```bash
# Trigger an SSE stream verification event
jamf-cli security verification trigger

# Include a state value echoed back in the verification event
jamf-cli security verification trigger --set state=<opaque-value>

# Print the request-body scaffold
jamf-cli security verification trigger --scaffold
```

#### Discovery (`well-known`, `jwks`): read-only

```bash
# Get the SSE transmitter discovery document (.well-known metadata)
jamf-cli security well-known get

# Get the SSE transmitter's JSON Web Key Set
jamf-cli security jwks get
```

## Platform gateway commands

Every command below needs a platform gateway credential rather than the Radar pairs. An environment-scoped credential is verified to reach all of them.

### DNS & content filtering

#### DNS zones (`dns-zones`)

```bash
jamf-cli security dns-zones list
jamf-cli security dns-zones list --sort name:desc
jamf-cli security dns-zones get <id>
jamf-cli security dns-zones get --name corp-internal

jamf-cli security dns-zones create --scaffold > zone.json
jamf-cli security dns-zones create --from-file zone.json

# Partial update — JSON Merge Patch (RFC 7396). Omitted fields are left alone;
# null clears an optional field.
jamf-cli security dns-zones patch <id> --set name=corp-internal-eu

jamf-cli security dns-zones delete <id> --yes
```

The `create` / `patch` scaffold:

```json
{
  "domains": [
    "example.com"
  ],
  "name": "corp-internal",
  "nameServers": [
    {
      "gatewayId": "gw-eu-01",
      "ip": "203.0.113.53"
    }
  ]
}
```

- **`nameServers[].ip` must be publicly routable.** The server rejects a private address with `422 NAMESERVER_IP_RESTRICTED`: `10.0.0.53` fails, `198.51.100.53` is accepted. An unknown `gatewayId` is `422 GATEWAY_NOT_FOUND`. Neither is documented in the spec. This is the **inverse** of the ZTNA IPSec rule below, where `ipsec.left.subnets[]` must be *private*.
- `list` is **not paginated**: the full set comes back in one response, bounded by a per-customer zone cap. `--sort` accepts `name:asc` / `name:desc` and no other field.
- Setting a *required* field to `null` in a `patch` is rejected with a 400. There is no optimistic locking, so concurrent patches are last-writer-wins.
- The privileges are `ztna:read` / `ztna:create` / `ztna:update` / `ztna:delete`: DNS zones share the ZTNA permission family rather than a `dns:*` one.

#### Search domain (`dns-search-domains`): singleton

```bash
jamf-cli security dns-search-domains get
jamf-cli security dns-search-domains update --set suffix=corp.example.com
jamf-cli security dns-search-domains delete --yes
```

Scaffold: `{"suffix": "corp.example.com"}`. `update` **overwrites** any previously set suffix.

> **`get` on a tenant with no search domain renders `{}` and exits 0.** The server answers `404 SEARCH_DOMAIN_NOT_SET`; that is the documented empty state, so the CLI carries it through as an empty object rather than an error. A 404 arriving for any *other* reason still fails: the allowance matches on the error code as well as the status.

#### Custom hostname mappings (`dns-custom-hostname-mappings`): whole-list replace

```bash
jamf-cli security dns-custom-hostname-mappings get

# get returns the collection envelope; update wants the bare array
jamf-cli security dns-custom-hostname-mappings get | jq '.results' > mappings.json
# ... edit mappings.json ...
jamf-cli security dns-custom-hostname-mappings update --from-file mappings.json

jamf-cli security dns-custom-hostname-mappings delete --yes
```

The body is a **top-level JSON array** that replaces the entire mapping set:

```json
[
  {
    "aRecords": ["203.0.113.10"],
    "aaaaRecords": ["2001:db8::10"],
    "hostname": "app.example.com",
    "secureDns": false,
    "ztna": false
  }
]
```

`--set` builds an object and therefore cannot express this body, so **`--from-file` is the only route**. `update` overwrites the previous mappings (at most 500 entries); there is no per-entry edit. `get` returns the standard collection envelope `{results, totalCount}` rather than the bare array `update` wants, so unwrap `.results` when round-tripping.

#### Content categories (`content-categories`): read-only

```bash
jamf-cli security content-categories list
```

Not paginated. These are the `categoryName` values that `ztna-apps create` requires.

### Zero Trust Network Access (ZTNA)

#### Apps (`ztna-apps`)

```bash
jamf-cli security ztna-apps list
jamf-cli security ztna-apps get <appId>
jamf-cli security ztna-apps create --from-file app.json
jamf-cli security ztna-apps patch <appId> --set security.riskControls.levelThreshold=HIGH
jamf-cli security ztna-apps delete <appId> --yes

# The catalog of predefined SaaS app definitions — pass an id as predefinedAppId
jamf-cli security ztna-predefined-apps list
```

Enum values in `--help`: `routing.type` (`CUSTOM`, `DIRECT`), `routing.dnsIpResolutionType` (`IPv4`, `IPv6`), `security.riskControls.levelThreshold` (`LOW`, `MEDIUM`, `HIGH`), and the same pair again under `groupOverrides.routingOverrides[].routing.*`.

Four things the scaffold cannot tell you:

- **`categoryName` is required and the scaffold renders it empty**, and `""` is the one value the server rejects (`400 [INVALID_FIELD] categoryName: must not be blank`). `Uncategorized` is what tenants' own apps usually carry; `content-categories list` has the rest. A category that does not exist is a `409 MISSING_CATEGORY_NAME`, distinct from the 400 for a blank one.
- **Setting `predefinedAppId` makes `name` and `hostnames` inherited from the template, and a supplied `name` is silently dropped**: the create answers `201` and the app reads back `name: null`. Consequence: **a predefined-derived app cannot be reached with `--name`**, and the failure reads `no item with name "…"`, indistinguishable from a typo. Address those apps by ID. Reusing a template another app already holds is refused, `409 CONFLICT`.
- **An unknown key under `security` is silently accepted and dropped.** The schema declares `additionalProperties: false` and the server does not enforce it, so `--set security.riskControls.enabld=true` answers 201 and does nothing.
- **`create` returns `{id, href}`, not the created app.** Follow with a `get` if you need the fields back.

#### Dedicated gateways (`ztna-gateways`)

```bash
jamf-cli security ztna-gateways list
jamf-cli security ztna-gateways get <gatewayId>
jamf-cli security ztna-gateways create --from-file gw.json

# Partial IPSec edit — deep-merged server-side, so send only what changes
jamf-cli security ztna-gateways patch <gatewayId> --set ipsec.esp.lifetimeInSec=14400

jamf-cli security ztna-gateways delete <gatewayId> --yes

# Jamf-managed shared gateways available to the tenant (id and name only)
jamf-cli security ztna-shared-gateways list
```

`--help` lists the full cipher-suite enums (`ipsec.{esp,ike}.{dhGroups,encryption,integrity}[]`), `ipsec.keyExchange` (`ikev1`, `ikev2`), the 13 `datacenter` values, and the 11 `ipsec.right.vendor` values.

- **`ipsec.right.vendor` is case-sensitive.** `"cisco"` for `"Cisco"` is rejected with a `400 INVALID_FIELD` carrying **no `field`** and the generic "Request body is missing or malformed." The correctly-cased value instead gets properly attributed per-field errors.
- **`ipsec.left.subnets` is capped at one element; `right.subnets` is not.** Two left subnets earn `400 [INVALID_FIELD] field=ipsec "IPSec configuration is not valid."`, which names neither the field nor the cardinality. Left subnets must be **private** (the inverse of the DNS nameserver rule). `right.subnets` round-trips more than one, but the server returns them in its own order, so an export/re-apply is not byte-stable.
- **`contact` is required**: omitting it is `400 [INVALID_FIELD] contact: must not be null`.
- **`patch` prints nothing on success.** It sends `application/merge-patch+json` and expects `204`, so there is no body to render. The server-side deep merge is real: patching `ipsec.esp.lifetimeInSec` alone leaves `ike`, `left.subnets` and `right.subnets` untouched.
- **`create` returns `{id, href}`**, not the gateway.
- `dedicatedIps.ips` is server-allocated and read-only, so it is correctly absent from the scaffold.
- The per-datacenter **availability-zone source IPs a peer firewall must allow** are documented only in the spec's `availabilityZones` property description (`specs/platform/securitycloud_ztna_api.json`), since `--help` does not render property descriptions.

#### Grouped gateways (`ztna-grouped-gateways`)

```bash
jamf-cli security ztna-grouped-gateways list
jamf-cli security ztna-grouped-gateways get <groupedGatewayId>
jamf-cli security ztna-grouped-gateways create --from-file group.json
jamf-cli security ztna-grouped-gateways patch <groupedGatewayId> --set routingStrategy=NEAREST
jamf-cli security ztna-grouped-gateways delete <groupedGatewayId> --yes
```

Scaffold:

```json
{
  "gatewayIds": ["a1b2", "c3d4"],
  "name": "EU Grouped Gateway",
  "recoveryDelayInSec": 3600,
  "routingStrategy": "",
  "tenantIds": ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
}
```

- **`recoveryDelayInSec` is a required enum of five integers**: `300`, `1800`, `3600`, `10800`, `28800`. The server **rejects** `0`, the value you get by forgetting the field, for every routing strategy including the two whose own prose says the field is ignored. Omitting it or sending `null` is `400 … must not be null`.
- `routingStrategy` is `ACTIVE_STANDBY`, `RANDOM` or `NEAREST`, and the scaffold renders it empty.
- Grouping a gateway that belongs to a shared gateway is `422 SHARED_GATEWAY_MEMBER`.
- **`create` returns `{id, href}`.**

### Device groups (`device-groups`)

```bash
jamf-cli security device-groups list
jamf-cli security device-groups get <groupId>
jamf-cli security device-groups get --name "Engineering Team"
jamf-cli security device-groups create --set name="Engineering Team"
jamf-cli security device-groups update <groupId> --set name="Engineering"
jamf-cli security device-groups apply --set name="Engineering Team" --yes
jamf-cli security device-groups delete <groupId> --yes
```

A group carries a `name` and nothing else, so `update` changes the name and nothing else, and it **prints nothing on success**: it sends `PUT /securitycloud/v2/groups/{groupId}`, which answers `204` with no body. Read the change back with `list`. The default group cannot be deleted.

Versions are mixed across the verbs, which matters only when reading a `-vv` log or an audit event: `list` and `update` are `v2`, `create`, `get` and `delete` are `v1`. `apply` resolves the name against the v2 list, creates on the v1 collection and updates on the v2 item. All verified end to end on an EU environment credential 2026-09-11 — create, `update --set name=…` (silent, exit 0), `list` showing the new name, delete.

> **Only the implicit "Default Group" comes back without an ID.** `list` returns it as `{"name": "Default Group"}` with no `id`, because it is not a stored group; every stored group carries its `id`, so `--name`, `get`, `update` and `delete` all work normally on a group you created. That one name is the exception, and reporting it absent would read as a typo to a person and as "create it" to `apply`, so the CLI names the problem instead:
>
> ```
> $ jamf-cli security device-groups apply --set "name=Default Group" --yes
> found 1 item(s) named "Default Group" in /securitycloud/v2/groups, but the list
> returns no ID for them; identify the item by ID instead
> ```
>
> Observed 2026-09-11 on a tenant holding the Default Group plus one created group. An earlier note here said the *whole* collection came back without IDs; that was measured on a tenant holding nothing but the Default Group, so it generalised from a collection of one row.

> **`URI_NOT_TEMPLATED` here is the scope level, not your grants.** Under **tenant** scope, `device-groups list` answers
>
> ```
> [URI_NOT_TEMPLATED] Failed to (fully) template URI to the downstream service.
> See logs from the request templater.
> ```
>
> on `GET /securitycloud/v2/groups`, exit code 1 — re-confirmed 2026-09-11 on a tenant-scoped credential for the same tenant whose environment-scoped credential returns the group list from that same v2 path. The v2 groups path templates under `X-Environment-Id` and fails to template under `X-Tenant-Id`. This is an upstream gateway fault; nothing on the CLI side changes it. Use an environment-scoped credential.

> **The v2 `PUT` works now, and `update` sends it.** This page previously recorded the CLI withholding it at generate time, because it answered `404 NOT_FOUND` for a group `list` returned in the same invocation. The handler was fixed on 2026-09-04, spec build v2082 then withdrew `GET`/`PUT /v1/groups` outright, and the withholding is gone — leaving it in place would have shipped a `device-groups` with no `update` subcommand at all, which is the failure mode of a stale withholding entry: a silently missing command rather than a broken one.

### UEM Connect (`uem-*`)

Connect a UEM platform to Jamf Security Cloud and manage its device sync.

```bash
jamf-cli security uem-connectors list
jamf-cli security uem-connectors get <configId>   # no name to resolve — take the id off the list
jamf-cli security uem-connectors create --from-file connector.json
jamf-cli security uem-connectors delete <configId> --yes

jamf-cli security uem-connector-enablement enable <configId> --set enabled=true
jamf-cli security uem-connector-enablement disable <configId>

jamf-cli security uem-sync trigger <configId>
jamf-cli security uem-sync list <configId>
jamf-cli security uem-sync cancel <configId>

jamf-cli security uem-sync-settings get <configId>
jamf-cli security uem-sync-settings update <configId> --from-file settings.json

jamf-cli security uem-activation-profiles deploy-to-uem <code> --from-file deploy.json
```

#### `uem-connectors create`: the hardest command in the namespace

```bash
jamf-cli security uem-connectors create --scaffold > connector.json
# ... edit, then ...
jamf-cli security uem-connectors create --from-file connector.json
```

```json
{
  "authStrategy": "JAMF_PRO_OAUTH",
  "deviceSyncAuth": {
    "clientId": "1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
    "clientSecret": "abcXYZ123secret",
    "password": "s3cr3t",
    "username": "svc-jsc"
  },
  "isoCountry": "US",
  "tenantId": "acme-tenant",
  "url": "https://yourcompany.jamfcloud.com",
  "vendor": "JAMF_PRO"
}
```

- **A tenant holds at most one connector, whatever its vendor.** A second create answers `409 CONNECTOR_CONFIG_ALREADY_EXISTS`, and that check runs *after* auth-config validation but *before* the credentials are checked against the UEM instance.
- **The request body is a discriminated union over ten vendor shapes, keyed on `vendor`.** `--help` names all ten and `--scaffold` renders the **first**, `JamfProConnectorCreateRequest`, which is the only wire-verified branch. The `Allowed values:` line for `authStrategy` therefore spans every variant (`JAMF_PRO_OAUTH`, `BASIC`, `M2M`, `USERNAME_PASSWORD`, `CITRIX_CLOUD_ADMIN`, `CITRIX_CLOUD_ADMIN_OAUTH`) and is **wider than the shape the scaffold shows**: the last three are Citrix/XenMobile strategies rather than Jamf Pro ones. That is the honest rendering of a union in flat help text, and a trap when reading it.
- **`deviceSyncAuth` in the scaffold is the union of the OAuth and BASIC credential pairs**: `clientId`/`clientSecret` *and* `username`/`password` together. Delete the half your `authStrategy` does not use.
- **`authStrategy: M2M` takes a `tenantId` and no credentials at all**: Security Cloud self-provisions what it needs on the named Jamf Pro, and `url` is then ignored. **But the Jamf Pro API role and integration it provisions survives the connector's `DELETE`**, so repeated create/delete cycles leak an enabled integration per create onto the target instance, invisible from the connector response. `jamf-cli pro api-integrations list` against the instance (with an instance profile, since that command is refused on a gateway profile) is the only way to see them.
- **Put the secret in `--from-file`, never in `--set`.** `--set deviceSyncAuth.clientSecret=…` puts it in shell history and `ps` output.
- Error ladder, in order: no `authStrategy` → `500 INTERNAL_ERROR`; `authStrategy` with no `deviceSyncAuth` → `422 VALIDATION_FAILED ": invalid auth configuration for Jamf PRO"`; a complete body on a tenant that already has a connector → `409 CONNECTOR_CONFIG_ALREADY_EXISTS`.
- A read returns `clientId` and `username` but never a secret, so a `JAMF_PRO_OAUTH` connector cannot be exported and re-created. An `M2M` one can, since `tenantId` is on both the request and the response.

#### `uem-sync-settings update`: a full replacement

```bash
# Read the current values...
jamf-cli security uem-sync-settings get <configId>

# ...but build the body from the scaffold: get and update do NOT share a shape
jamf-cli security uem-sync-settings update --scaffold > settings.json
# ... edit settings.json ...
jamf-cli security uem-sync-settings update <configId> --from-file settings.json
```

- **It replaces the whole settings object**, so every field you omit resets to its default. Start from the current values.
- **`get` and `update` do not share a shape.** `get` returns the whole connector config (`id`, `customerId`, `connected`, `latestSync`, `url`, `deviceSyncAuth` and the rest), with `autoDeviceDeletion` and `disableSyncOnAuthError` nested under `syncConfig`. `update` accepts ten fields, with those two flat. `get` output therefore cannot be piped into `update --from-file`; read it and transcribe into the scaffold.
- **`refreshRateMinutes` enforces its enum**: `60`, `120`, `240`, `480`, `720`, `1440`. Anything else (including `0`, `1` and `360`) is `422 VALIDATION_FAILED`, and the message leaks the accepted set while leaving `field` null.
- **`deviceUnmanagedThreshold` is silently ignored for `JAMF_PRO` connectors.** It answers `204` and reads back `0`, whatever you sent, so a grace period set on a Jamf Pro connector does not exist, with the enum in `--help` (`0, 1, 3, 5, 7, 14`) implying otherwise. The field was also *redefined* under the same name: it used to mean consecutive absent syncs with `0` disabling the grace period, and now means days since last check-in with `0` meaning "platform default (3 days)".
- **The body's `vendor` must match the connector's stored vendor**: a mismatch is `422 VENDOR_MISMATCH`. The field selects which vendor-specific settings apply; it never selects *which* connector is updated (the `<configId>` path does), and a connector's vendor cannot be changed here at all. This is documented in the spec's operation description but not in `--help`, which renders only the first paragraph.
- `concurrentSyncEnabled` is writable and part of the replacement, so omitting it resets it to its default.

#### Enablement, sync runs and UEM deployment

- `uem-connector-enablement enable <configId>` takes a body (`{"enabled": true}`); `disable` takes none. Both are idempotent.
- `uem-sync trigger` returns `202 Accepted` immediately, since the sync is asynchronous. Poll `uem-sync list <configId>` for progress (newest first). `uem-sync cancel` is best-effort; the run may finish before it takes effect.
- `uem-activation-profiles deploy-to-uem <code>` is the last step of automated UEM Connect onboarding: it pushes the Jamf Security configuration profiles to the UEM platform for one activation-profile code. Enums: `platform` (`SUPERVISED_MAC`, `SUPERVISED_IOS`, `UNSUPERVISED_IOS`, `BYOD_IOS`), `uem` (`JAMF`).
- Only `uem-sync list` declares pagination parameters upstream; most Security Cloud lists ignore `page`/`page-size` and return everything.

### Enrollment activation profiles (`enrollment-activation-profiles`, `eap`)

The object `uem-activation-profiles deploy-to-uem` deploys. This resource mints and manages the code; UEM Connect only holds the deploy action.

```bash
# --origin is required, and PUBLIC_API is its only legal value
jamf-cli security eap list --origin PUBLIC_API

jamf-cli security eap create --scaffold > profile.json
# ... edit profile.json ...
jamf-cli security eap create --from-file profile.json

jamf-cli security eap get <activationProfileId>
jamf-cli security eap pause <activationProfileId>
jamf-cli security eap resume <activationProfileId>
jamf-cli security eap delete-multiple --set codes='["<code>"]' --yes
```

The `create` scaffold:

```json
{
  "capabilities": {
    "dataPolicy": false,
    "networkSecurity": false,
    "note": "Enabled for compliance requirements",
    "vulnerabilityManagement": false
  },
  "groupId": "group-123",
  "name": "My Activation profile",
  "origin": "PUBLIC_API",
  "platforms": ["iOS"]
}
```

This resource behaves unlike anything else in the namespace, and every point below is invisible from the spec:

- **The read model is a `code` and nothing else.** `get` returns `{"code": "…"}` and not the name, platforms, capabilities or state the create sent. `list` unwraps to a bare array of the same one-field objects. **A create's input cannot be read back.**
- **`create` answers `{"code": "…"}`**, despite declaring an `{id, href}` body with a `Location` header. Take the code; there is no `id` to read.
- **`pause` and `resume` have no observable effect on any GET**, and print nothing on success (both are `204`-no-body and idempotent).
- **`delete-multiple` is a soft delete the read surface does not reflect.** After it answers `204`, `get <code>` still answers `200` and `list` still returns the code, indistinguishable from a live profile. Only a *write* reveals it: `pause` on a deleted code answers `409 STATE_CONFLICT` ("… is already deleted."), in a framework error envelope carrying no `traceId`. You can neither confirm a delete nor filter deleted profiles out of a list, and every profile ever created is a permanent row.
- **`capabilities.networkSecurity` and `capabilities.vulnerabilityManagement` must be both on or both off**: `400 [INVALID_FIELD] capabilities: networkSecurity and vulnerabilityManagement must both be enabled or both disabled`.
- `platforms` accepts `iOS` and `MAC` only, and the server applies the 1–2 size limit **after** de-duplication, so `["iOS","MAC","iOS"]` is accepted.
- **`groupId` is not validated.** A mistyped group answers `201` with the profile scoped to nothing. `capabilities.note`'s length limit is likewise unenforced.
- `list` requires `--origin`; cobra refuses the call client-side without it. The two halves report an out-of-enum origin differently: `400 … Unknown origin value.` on `list`, but `400 … Origin not provided.` on `create`, which misreports the cause.

## Command Summary

| Command | Action | API | Destructive |
|---------|--------|-----|-------------|
| `security setup` | Configure Radar credentials | — | |
| `security risk list` | List device risk status | Radar | |
| `security risk override` | Override calculated device risk | Radar | |
| `security device-lifecycle purge` | Purge devices | Radar | ✓ |
| `security stream get` | Get stream configuration | Radar | |
| `security stream update` | Create/replace stream configuration | Radar | |
| `security stream delete` | Delete stream configuration | Radar | ✓ |
| `security status get` | Get stream status | Radar | |
| `security status update` | Update stream status | Radar | |
| `security verification trigger` | Trigger stream verification | Radar | |
| `security well-known get` | Get transmitter discovery document | Radar | |
| `security jwks get` | Get transmitter JSON Web Key Set | Radar | |
| `security dns-zones list` / `get` / `create` / `apply` / `patch` / `delete` | DNS zone CRUD | Gateway | `delete` |
| `security dns-search-domains get` / `update` / `delete` | Tenant search domain (singleton) | Gateway | `delete` |
| `security dns-custom-hostname-mappings get` / `update` / `delete` | Custom hostname mappings (whole-list) | Gateway | `delete` |
| `security content-categories list` | List content categories | Gateway | |
| `security ztna-apps list` / `get` / `create` / `apply` / `patch` / `delete` | ZTNA access policies | Gateway | `delete` |
| `security ztna-predefined-apps list` | Predefined SaaS app catalog | Gateway | |
| `security ztna-gateways list` / `get` / `create` / `apply` / `patch` / `delete` | Dedicated ZTNA gateways | Gateway | `delete` |
| `security ztna-shared-gateways list` | Jamf-managed shared gateways | Gateway | |
| `security ztna-grouped-gateways list` / `get` / `create` / `apply` / `patch` / `delete` | Grouped ZTNA gateways | Gateway | `delete` |
| `security device-groups list` / `get` / `create` / `apply` / `update` / `delete` | Security Cloud device groups | Gateway | `delete` |
| `security uem-connectors list` / `get` / `create` / `delete` | UEM connector | Gateway | `delete` |
| `security uem-connector-enablement enable` / `disable` | Pause/resume connector sync | Gateway | |
| `security uem-sync trigger` / `list` / `cancel` | Sync runs | Gateway | |
| `security uem-sync-settings get` / `update` | Connector sync settings | Gateway | |
| `security uem-activation-profiles deploy-to-uem` | Push JSC profiles to the UEM | Gateway | |
| `security enrollment-activation-profiles list` / `get` / `create` / `pause` / `resume` / `delete-multiple` | Enrollment activation profiles | Gateway | `delete-multiple` |

## Notes

- **No name-to-ID resolution on the Radar half.** You supply every identifier (`guid`, `externalId`, `deviceIds`) directly; there are no `--name` lookups. The gateway half does have `--name` on most `get`/`patch`/`update`/`delete` commands, resolved by listing the collection and matching across every page. The exceptions are a predefined-derived ZTNA app (whose name is `null` on the wire), the UEM connectors (whose read model carries an `id` and no name, so the flag has nothing to match), the enrollment activation profiles, where the flag is not emitted at all because the read model is a `code` and nothing else, and the implicit device-group "Default Group", which the list returns with no `id` — reported as such rather than as absent.
- **Body writes take `--from-file` (JSON *or* YAML) and/or `--set key=value`**, with `--scaffold` to print the template. `--set` overlays onto a `--from-file` body. Leave `--from-file` off and the body is read from **stdin**, so `--scaffold | edit | apply` pipes end to end. (Both the flag name and the stdin route are new: these commands took `--file` and read no pipe, which made them the only namespace where a body had to reach a temp file first.) See [[CLI Patterns]].
- **Privileges.** The gateway half carries per-operation permissions the catalog reports: `ztna:*` (also used by DNS zones), `content-categories:read`, `device-groups:*`, `search-domains:*`, `custom-hostname-mappings:*`, `uem-connect:*`, `activation-profiles:*`. List them with `jamf-cli commands -o json | jq -r '.[] | select(.product=="security") | .command + " " + ((.privileges // []) | join(","))'`.
- **A 403 names the permission in Jamf Account's own words and exits 5**, not 1:

  ```json
  {
    "error": "permission_denied",
    "exitCode": 5,
    "exitCodeName": "permission_denied",
    "hint": "grant the Jamf Platform API integration these permissions in Jamf Account: Secure enterprise access > Content categories: Read (content-categories:read). Names are as the permission picker shows them: https://developer.jamf.com/platform-api/reference/jamf-pro-permissions-map",
    "message": "list: API request failed with status 403, traceId 213a…e4f7 (method=GET, url=https://eu.api.jamfcloud.com/securitycloud/v1/categories): [BAD_PERMISSIONS] The given token was not authorized to access the requested resource."
  }
  ```

  You search the picker by *name*, which is why the hint prints the name and not the slug alone. `security dns-zones list` gives the same shape with **Secure enterprise access > Zero-Trust Network Access (ZTNA): Read (`ztna:read`)**: DNS zones need the **ztna** grant rather than a `dns:` one, which is not guessable from the command name.
- **A `403 BAD_PERMISSIONS` on the gateway half is a grants answer, not a routing one.** It says the integration in hand lacks the permission; it does not say the endpoint or the scope level is wrong. **`jamf-cli platform setup` does not answer it either.** It used to probe `content-categories` and report a Security Cloud entitlement verdict; that verdict was unsound, because one read establishes nothing about the other 28 Platform API resources and `BAD_PERMISSIONS` is indistinguishable from a single missing grant — wire-checked 2026-09-08 on one organization, a tenant credential answered `BAD_PERMISSIONS` on `/securitycloud/v1/categories` while an environment credential in the same organization answered 200 with 36 categories, so the summary told a demonstrably entitled organization it had no entitlement. Setup now validates the credentials and the scope ID, reports which resource groups the credential's *level* declares, and says where a permissions answer comes from: the 403 itself, which names the permission.
- **Output defaults to JSON.** Add `-o table`/`-o yaml`/`-o csv` as needed. See [[Output Formats]].
- Exit codes, including **8** (refused by policy) and **5** (a platform 403), are in [[Error Handling & Exit Codes]].

For copy-paste recipes, see [[Security Cloud Workflows]]. For the gateway itself (regions, scope levels, the GA base URL) see [[Platform API GA Migration]] and [[Jamf Platform Commands]].
