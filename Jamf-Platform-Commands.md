# Jamf Platform Commands

`jamf-cli platform` is the namespace for Jamf Platform services that are **not** Jamf Pro surfaces: Jamf AI Governance, Jamf Account (licensing, partners, SSO) and the platform audit event log. Thirty-five commands across ten resource groups.

The Jamf Platform Gateway serves everything under `platform`, and every command needs a platform-auth profile. See [[Platform API GA Migration]] for the GA base URL and credentials, and [[Setup Guide]] for `platform setup`.

> **Why these are not under `pro`.** Platform API commands that manage Jamf Pro resources (blueprints, compliance benchmarks, platform devices and device groups, DDM reports) live under `pro`; see [[Platform API Commands]]. The three families on this page do not. AI Governance is scoped at the platform-environment level; Jamf Account is organization-level licensing and identity configuration; audit reads the platform's own event log. None of them require a Jamf Pro tenant to exist, so putting them under `pro` would have implied one.

## Scope is a property of the credential, not a flag

An API integration is created at **one** of three levels in the Jamf Account portal, and its credential only works at that level. This is a choice between integrations: you cannot flip a profile from one level to another and expect the same client ID to keep working.

| Level | Header sent | What it reaches on this page |
|---|---|---|
| organization | *none* (resolved from the access token) | Jamf Account (`account-licenses`, `deal-registrations`, `distributor-*`, `sso-*`) |
| platform environment | `X-Environment-Id` | AI Governance, `platform audit` (**the level to prefer**) |
| tenant | `X-Tenant-Id` | the legacy level; nothing on this page accepts it |

> **AI Governance is environment-scoped, not organization-scoped.** This page listed it under both levels and that was wrong. Its spec declares `environment` alone and the wire agrees: probed 2026-09-05 in US, `GET /ai/governance/policies/v1/policies` with no scope header answers `400 REQUEST_CONTEXT_NOT_PROVIDED`, with `GET /licensing/v1/licenses` at 200 in the same run as the control. So an organization-scoped profile reaches the Jamf Account commands and nothing else on this page, and `platform setup` says so in its closing summary. `jamf-cli commands -o json` carries each command's declared level under `scopes`.

```bash
# Organization scope — supply neither ID. The gateway host selects platform auth.
jamf-cli config add-profile org --url https://us.api.jamfcloud.com --auth-method platform

# Platform environment scope
jamf-cli config add-profile env --url https://eu.api.jamfcloud.com \
  --auth-method platform --environment-id <environment-id>

# Or answer the prompts, which ask for the environment ID first and stop there if you give one
jamf-cli platform setup
```

Environment and tenant are mutually exclusive; supplying both (on the profile, as flags, or as `JAMF_ENVIRONMENT_ID` + `JAMF_TENANT_ID`) is refused before anything is sent. An explicitly supplied level replaces the profile's rather than joining it, so `--environment-id` against a tenant profile means "use this environment".

## Aliases

| Command | Alias |
|---------|-------|
| `ai-policies` | `aip` |
| `ai-tools` | `ait` |
| `account-licenses` | `lic` |
| `deal-registrations` | `deals` |
| `distributor-configuration` | `dcfg` |
| `distributor-purchase-orders` | `dpo` |
| `distributor-quotes` | `dq` |
| `sso-connections` | `ssoc` |
| `sso-domains` | `ssod` |

`platform audit` has no alias.

> **Identifiers.** Like every Platform API command, these take the resource **ID** positionally and resolve names through `--name`. Passing a name positionally sends it to the API as an ID. Two exceptions: `platform sso-domains allocation`, whose path parameter *is* the domain name and which therefore has no `--name` (see [SSO domains](#sso-domains-ssod)), and `platform ai-policies apply`, which takes no identifier at all and reads the name out of the body.
>
> A `--name` lookup lists the collection and matches client-side. Since v1.29.0 it accumulates matches across **every** page before deciding, so a name repeated either side of a 100-item page boundary is an ambiguity error rather than a silent resolution to whichever copy sorted first; and a name that matches an item the list returns no ID for is reported as exactly that rather than as "not found". The ambiguity error no longer suggests passing a positional ID on `apply`, which has none.

---

## Jamf AI Governance (`aip`, `ait`)

Thirteen commands. AI Governance manages per-tool policies (what an AI coding tool is permitted to do) and reads the vendor JSON Schemas those policies are validated against. Needs an **environment**-scoped credential; see the note above.

### Policies (`ai-policies`, `aip`)

| Command | Description |
|---|---|
| `list` | List active policies for the tenant |
| `get <policyId>` | Get a policy with its current draft settings |
| `create` | Create a policy with draft settings |
| `apply` | Create or update by the `name` in the body, writing a draft |
| `patch <policyId>` | Replace the draft settings on a policy |
| `publish <policyId>` | Snapshot the draft as a new immutable version |
| `versions <policyId>` | List published versions |
| `version <policyId> <versionNumber>` | Get one published version's settings snapshot |
| `deployment <policyId>` | Deployment state across the blueprints referencing this policy |
| `delete <policyId>` | Archive the policy (destructive, needs `--yes`) |

```bash
# Discover the tools and their current schema versions first
jamf-cli platform ai-tools list

# Print the create body template (no auth needed)
jamf-cli platform ai-policies create --scaffold
```

```json
{
  "description": "AI governance policy for engineering team",
  "name": "Claude Code - Engineering",
  "schemaVersion": "2026-05-12",
  "settings": {},
  "toolId": "com.anthropic.claudecode"
}
```

```bash
# Create (writes a draft — nothing is published yet)
jamf-cli platform ai-policies create --from-file policy.json

# Or idempotently, keyed on the policy name in the body
jamf-cli platform ai-policies apply --from-file policy.json --yes

# Publish the draft as an immutable version
jamf-cli platform ai-policies publish <policyId>

# Inspect the version history
jamf-cli platform ai-policies versions <policyId>
jamf-cli platform ai-policies version <policyId> 1

# Which blueprints reference this policy, and their deployment state
jamf-cli platform ai-policies deployment --name "Claude Code - Engineering"

# Archive it
jamf-cli platform ai-policies delete <policyId> --yes
```

### Draft and published versions are separate

`create` and `patch` write a **draft** (`hasDraft: true`); `publish` promotes it to an immutable `PolicyVersion` and takes **no request body**. A fresh policy has `currentVersionNumber: null` until you publish.

```bash
# Publishing when nothing is pending is an error, not a no-op
jamf-cli platform ai-policies publish <policyId>
# 409 NO_DRAFT_TO_PUBLISH
```

`publish` is therefore not idempotent. Neither is `delete`: it archives the policy (published versions are retained for the audit trail), and a second `delete` on the same ID answers `404 POLICY_NOT_FOUND` (verified 2026-09-11). An archived policy is invisible to both `get` and `list`.

> **`delete` declares a `409 POLICY_IN_USE` that has not been observed.** The spec says archiving is refused while a blueprint references the policy, and `delete --help` repeats it. The last wire probe of that case (2026-08-30) got a clean **204** and left the blueprint pointing at a policy nothing can read — no referential guard, the opposite of Security Cloud's `*_REFERENCED_BY_*` 409s — and nothing has re-probed it since. Treat the 409 as a declaration, not as a backstop: detach the policy from its blueprints yourself before archiving it.

> **`patch` replaces `settings` wholesale; it does not merge.** Despite being a PATCH sent as `application/merge-patch+json`, the server treats `settings` as a full replacement. Seed `{permissions: …, env: …}`, patch with `{permissions: …}` alone, and `env` is gone. `name` and `description` *are* leave-unchanged-if-omitted, so the two halves of one request body behave differently. Both `schemaVersion` and `settings` are required, so there is no partial-edit body to build in the first place.
>
> **Consequence: `--set settings.x=y` silently discards every other setting**, and the same applies to `apply`, whose update is this PATCH. `apply --help` names `settings` as replaced-wholesale rather than claiming the merge semantics the content type implies. Read the policy, edit the whole `settings` object, send it back with `--from-file`:
>
> ```bash
> jamf-cli platform ai-policies get <policyId> -o json > policy.json
> # edit the whole settings object in policy.json
> jamf-cli platform ai-policies patch <policyId> --from-file policy.json
> ```

### `apply`: create or update by the name in the body

`apply` composes the resource's own `list`, `create` and `patch`. It reads a body, takes the `name` out of it, and looks that name up: absent, it creates; present, it updates after a confirmation (`--yes` skips the prompt).

```bash
# Idempotent: run it twice, get one policy
jamf-cli platform ai-policies apply --from-file policy.json --yes

# Scaffold, edit, apply — no temp file, because the body can arrive on stdin
jamf-cli platform ai-policies apply --scaffold | vipe | jamf-cli platform ai-policies apply --yes
```

Four properties a script can rely on:

- **The name comes from the body, never a flag.** There is no `--name` on `apply` to disagree with the input, which is the desired state and carries its own identity. A body with no `name`, or a `name` that is not a non-empty string, is refused before anything is sent.
- **A failed lookup is not a create.** Only a genuine "not found" takes the create branch; an auth error or a 5xx during the lookup aborts, because treating a failed read as absence is how you get a duplicate.
- **The lookup and the create are separate requests**, so two runs racing on the same absent name — a CI retry, or concurrent jobs — can both create one. No spec here declares a name-uniqueness `409`, so the server is not a backstop. Serialise `apply` per policy where that matters.
- **`apply` writes a draft and does not publish it.** A draft is not enforced until `platform ai-policies publish <id>`, so follow a successful apply with one. Folding the publish in would leave no way to write a draft alone, and publishing with nothing pending answers 409.

Its update is the same PATCH `patch` sends, with the same wholesale `settings` replacement, and as of v1.29.0 with the same `Content-Type`: it used to send `application/json` to the URL `patch` sends `application/merge-patch+json` to — two commands documented as having the same semantics diverging on the wire. Confirmed 2026-09-11 at `-vv`: both now send `application/merge-patch+json` and both answer `204`.

`apply` also carries the `jamf:scopes` annotation its sibling verbs carry, which it lacked before v1.29.0 — so the note the CLI appends to a missing-scope `400` now fires for it, and it appears under `scopes` in `jamf-cli commands -o json`.

### Concurrent edits are last-writer-wins

The API has an optimistic-lock protocol and **the CLI cannot use it.** `PolicyDetail` carries a nullable `version` counter, the detail `GET` returns it as a strong `ETag`, and `PATCH` accepts it back as an `If-Match` precondition, answering `409 POLICY_VERSION_CONFLICT` when the policy has moved on. But `If-Match` is a **header** parameter, and the platform command generator renders query parameters only — so no flag is emitted for it, `patch` and `apply` are always unconditional, and two people editing one draft still resolve as last-writer-wins with nothing reported.

Observed 2026-09-11 on an EU environment credential: a freshly created policy reads `version: 0` and its `GET` carries `ETag: "0"`; one `patch` took it to `version: 1`; and **every `PATCH` increments the counter whether or not it changed anything** — that patch resent the same `settings: {}`. `version` is independent of `currentVersionNumber`, which only `publish` moves.

> **`version: null` is a legacy policy, not an unpopulated field.** A policy predating the rollout has no ETag at all: both policies on the probe tenant, created 2026-07-01, answer `version: null` and their `GET` sends no `ETag` header. Those can never be updated conditionally by anyone.

### `list` paginates and sorts

Unusual on this gateway, where most list endpoints ignore both. `page` is 0-based server-side, `totalCount` is the unfiltered total, and the CLI auto-paginates for you.

```bash
# Sort: property:(asc|desc) over createdAt, updatedAt or name — anything else is a 400
jamf-cli platform ai-policies list --sort updatedAt:desc
jamf-cli platform ai-policies list --sort name:asc -o table

# Only policies whose stored schemaVersion differs from the tool's current one
jamf-cli platform ai-policies list --schema-drift
```

> **`--schema-drift` narrows the list rather than filtering on a boolean.** It sends the parameter only when set: server-side, `schema-drift=false` returns *everything*, so a "show me the non-drifted ones" reading of it would be wrong. To see drifted policies, pass the flag; to see all of them, omit it.

### Tools and schemas (`ai-tools`, `ait`)

| Command | Description |
|---|---|
| `list` | List available vendor tools with their current schema versions |
| `get <toolId>` | Tool metadata, including every available schema version |
| `schema <toolId> <schemaVersion>` | The vendor JSON Schema for that pair |

```bash
jamf-cli platform ai-tools list
jamf-cli platform ai-tools get com.anthropic.claudecode
jamf-cli platform ai-tools schema com.anthropic.claudecode 2026-05-12
```

> **Read the schema before you trust a `settings` key.** `ai-tools schema` returns a large JSON Schema (roughly 250 KB for `com.anthropic.claudecode`), and that schema, rather than the API, decides what happens to an unrecognised key. `com.anthropic.claudecode` declares `additionalProperties: true` and stores a bogus key silently; `com.openai.codex` sets `false` and answers `422 SCHEMA_VALIDATION_FAILED` naming the offending property. A typo in `--set settings.…` is therefore caught for some tools and quietly persisted for others. A *declared* field with a bad value is always caught, and the error names the legal enum.
>
> There is no table shape for a JSON Schema and none is offered, so read it as JSON or pipe it to `jq`.

### AI Governance error codes

The envelope is the gateway's, `{httpStatus, traceId, errors}`. It was documented here as a shorter `{traceId, errors}`; that was a spec gap rather than a second shape — `httpStatus` is declared required now, and the wire always sent it.

| Code | Meaning |
|---|---|
| `TOOL_ID_UNKNOWN` | no such `toolId` |
| `SCHEMA_VERSION_UNKNOWN` | no such schema version; arrives as **422**, now declared alongside the 404 |
| `SCHEMA_VALIDATION_FAILED` | `settings` rejected by the vendor schema |
| `POLICY_NOT_FOUND` | no such policy, or it has been archived |
| `NO_DRAFT_TO_PUBLISH` | `publish` with nothing pending |
| `POLICY_VERSION_CONFLICT` | a conditional `PATCH` whose `If-Match` is stale — unreachable from this CLI, which sends no `If-Match` |
| `POLICY_IN_USE` | declared on `delete` for a blueprint-referenced policy, and not observed; see above |

A non-UUID `policyId` is a 404, not a 400.

---

## Jamf Account (`lic`, `deals`, `dcfg`, `dpo`, `dq`, `ssoc`, `ssod`)

Eighteen commands covering organization-level licensing, partner deal registration, the distributor purchase-order surface, and SSO connection and domain configuration.

> **US-only, permanently, and organization-scoped.** These are organization-level services served from one region by design rather than a rollout gap, so there is no point re-probing EU or APAC. A profile pointed at a non-US gateway is **refused before any request is sent**; the EU and APAC gateways answer a bare `404 page not found` for these paths, which reads as a wrong path rather than a wrong region, which is why the refusal exists. The credential must additionally be organization-scoped: created at the organization level in Jamf Account, with neither a tenant ID nor an environment ID on the profile. The organization is resolved from the access token, so no scope header is sent.

```bash
jamf-cli config add-profile jamf-account \
  --url https://us.api.jamfcloud.com --auth-method platform
jamf-cli -p jamf-account platform account-licenses list
```

### Licensing and deal registration

```bash
# Every licence held by the organization resolved from the token
jamf-cli platform account-licenses list
jamf-cli platform account-licenses list -o table

# Every deal registration submitted by the partner organization,
# including ones since denied or expired
jamf-cli platform deal-registrations list
```

Neither endpoint paginates: the full set arrives in one response and `totalCount` reflects it. An organization with none gets an empty `results` array and `totalCount: 0`.

> The licence **activation code** is deliberately not a column in table output. It is the value that entitles an installation, so it belongs in a JSON read someone asked for rather than in the output of a bare `list`. Use `-o json` (or `--select`) when you need it.

### Distributor operations

For organizations registered as Jamf distributors: read the integration configuration, read a quote, and validate or submit a purchase order against it.

```bash
jamf-cli platform distributor-configuration get
jamf-cli platform distributor-configuration patch --from-file config.json

jamf-cli platform distributor-quotes get Q-0012345

# Validate before submitting — same rules, no side effect
jamf-cli platform distributor-purchase-orders validate --from-file po.json
jamf-cli platform distributor-purchase-orders create --from-file po.json
jamf-cli platform distributor-purchase-orders get PO-88231

# Templates for the three write bodies
jamf-cli platform distributor-purchase-orders create --scaffold
jamf-cli platform distributor-configuration patch --scaffold
```

`distributor-configuration patch` is a partial update: only the fields present in the body change.

> ### Known upstream issue: the distributor 400 is not your permissions
>
> As of 2026-09-01 all five distributor operations answer an undocumented **400** for every caller, including `patch` and including calls carrying a deliberately bogus ID:
>
> ```
> 400 [UPSTREAM_ERROR] "Failed to <verb> ... via Skyway distributor service"
> ```
>
> This is Jamf Account's own call to the Skyway distributor service failing **before your request is evaluated**. No credential, privilege grant or distributor registration changes the answer, so do not go hunting for a permission. The CLI detects the fault and appends a note saying so, so the error you see is not a bare `[UPSTREAM_ERROR]`. Report it to Jamf Support with the `traceId` if one is present.
>
> The wording of the upstream fault has already changed once (it was previously an OAuth `invalid_scope` error) without the surface becoming usable, so treat this section as a snapshot: re-check rather than assuming it is still true.

### SSO connections (`ssoc`)

| Command | Description |
|---|---|
| `list` | Every identity provider connection enabled for the organization, across all regions |
| `get <connectionId>` | One connection, with the provider settings for its type and the domains it serves |
| `create` | Create a connection and assign its domains and products in one call |
| `update <connectionId>` | Replace the settings and reapply domains and products |
| `delete <connectionId>` | Delete it (destructive, needs `--yes`) |

```bash
jamf-cli platform sso-connections list
jamf-cli platform sso-connections get --name "Example Corp Entra"

jamf-cli platform sso-connections create --scaffold
jamf-cli platform sso-connections create --from-file connection.json
jamf-cli platform sso-connections update <connectionId> --from-file connection.json
jamf-cli platform sso-connections delete <connectionId> --yes
```

`--help` on `create` and `update` lists the allowed values for every enum-constrained field, which is what a scaffold cannot show:

```
connectionType:                          OIDC, WAAD, OKTA, GOOGLE_APPS
connection.region:                       US, EU, AU, JP, RAMP
connection.pkceAuthType:                 PLAIN, S256, AUTO, DISABLED
connection.tokenEndpointAuthMethod:      CLIENT_SECRET_POST, PRIVATE_KEY_JWT
enabledProducts[].product:               ACCOUNT, PRO, PROTECT, SCHOOL, SECURITY_CLOUD,
                                         JETP, ROUTINES, INSIGHTS, ELEVATE
```

Deleting a connection does not release its domains: users on the domains it served stop being redirected to the identity provider and fall back to whatever else is configured, while the domains themselves stay claimed and verified.

### SSO domains (`ssod`)

| Command | Description |
|---|---|
| `list` | Every domain claimed by the organization, in every status, plus domains shared with it |
| `create` | Claim a domain and return its `verificationKey` |
| `verify <domainId>` | Re-check DNS for the TXT record and report `domainStatus` |
| `delete <domainId>` | Remove a domain (destructive, needs `--yes`) |
| `allocation <domain>` | Which connections a domain is assigned to, and whether Jamf ID sign-in is on |

```bash
jamf-cli platform sso-domains list

# Claim a domain — created PENDING, with a verificationKey to publish as a TXT record
jamf-cli platform sso-domains create --set domain=example.com

# Re-check DNS. A failed check is a 200 — read domainStatus, don't rely on the exit code
jamf-cli platform sso-domains verify <domainId>
jamf-cli platform sso-domains verify --name example.com

# Is this domain in use before you change or delete its connection?
jamf-cli platform sso-domains allocation example.com

jamf-cli platform sso-domains delete --name example.com --yes
```

A domain cannot be assigned to a connection until it is `VERIFIED`. `list` marks a domain another organization has shared with yours as `sharedDomain: true`, carrying the owning organization's `accountId`.

> **Two identifier quirks on this resource.**
>
> - **`--name` matches the `domain` property** rather than a `name` field: an SSO domain has no name, and its only other handle is an opaque ID. `--name example.com` is therefore the natural lookup on `verify` and `delete`.
> - **`allocation` takes the domain positionally and has no `--name`.** Its path parameter already *is* the hostname, so resolving a name to the numeric ID and substituting it produced a `404 Domain not found` for a call that works when you pass the domain. The CLI therefore does not emit the flag.

---

## Platform Audit (`platform audit`)

Four commands reading the **platform's audit event log**: who called what, through which transaction, against which resource.

> **This is not `pro audit`.** `jamf-cli pro audit` runs cross-resource *health checks* against a Jamf Pro instance (undeployed blueprints, stale configuration, failed declarations) and reports findings. `jamf-cli platform audit` queries an event log and reports events. Different namespaces, different jobs; do not substitute one for the other in a script.

> **Environment scope only.** Audit needs a profile carrying an **environment ID**. An organization-scoped profile sends no scope header and the gateway answers `400 REQUEST_CONTEXT_NOT_PROVIDED`, and the CLI appends a note naming the fix, because the gateway's own message says a scope was not found without saying which kind would work. A tenant-scoped profile answers `400 INVALID_REQUEST_CONTEXT_TYPE`, which already names both the level sent and the level expected, so the CLI passes that one through untouched. Unlike Jamf Account, audit is served in **every** region.

| Command | Description |
|---|---|
| `sources` | The audit sources available in your environment and the event types each has emitted |
| `list` | Filter audit events, newest-first |
| `lineage <resourceId>` | Complete transactions that touched a resource |
| `transaction <txId>` | Every event for one transaction, ordered by time |

```bash
# Start here — it populates the filter vocabulary for `list`
jamf-cli -p env platform audit sources
jamf-cli -p env platform audit sources --since 2026-08-01T00:00:00Z
```

`sources` returns one entry per source with its event types. Observed 2026-09-11 on an EU environment: `api-gateway` (`http.request`), `blueprints` (five `blueprint.*` types), `ai-policy` (four `ai-policy.*` types) and `uem-connect` (five `connector.*` types). Its `--since` is optional and defaults to 90 days ago.

### `list` has two required-parameter rules

`--since` is required, **and** at least one of `--actor`, `--audit-source`, `--audit-type`, `--resource-id`.

```bash
# Omitting --since: refused by the CLI before anything is sent
jamf-cli platform audit list
# usage error, exit 2: required flag(s) "since" not set

# --since alone reaches the server and is refused there
jamf-cli platform audit list --since 2026-09-01T00:00:00Z
# 400 MISSING_REQUIRED_FILTER
#   "At least one of actor, audit-source, audit-type, resource-id is required"
```

The second rule cannot be expressed as a required flag, since cobra can insist on one flag and not on one-of-four, so the command's `--help` text states it and the server enforces it.

```bash
# A filtered read
jamf-cli platform audit list \
  --since 2026-09-01T00:00:00Z --audit-source api-gateway --page-size 50

# Event types take comma-separated values (max 50) and trailing wildcards
jamf-cli platform audit list --since 2026-09-01T00:00:00Z --audit-type 'blueprint.*'

# Bound the window at both ends; --until defaults to now
jamf-cli platform audit list --since 2026-09-01T00:00:00Z --until 2026-09-02T00:00:00Z \
  --resource-id <resource-id>

# Actor ids from auth0 carry a pipe, which must be URI-encoded as %7C
jamf-cli platform audit list --since 2026-09-01T00:00:00Z --actor 'auth0%7C1234567890'
```

Every event carries `auditId`, `auditSource`, `auditType`, `environmentId`, `orgId`, `resourceId`, `tenantId`, `time` and `txId`, so a `list` result hands you the `txId` and `resourceId` the other two commands take. **The rest of the shape depends on the source**, which is not obvious from one sample: an `api-gateway` event carries `actor{id,kind}` and `requestContext{method,path,remoteIp,userAgent,oauthClientId,…}` and no `data`, while a service event (`ai-policy`, `blueprints`, `uem-connect`) carries `data{before,after}` and neither `actor` nor `requestContext`. Both observed 2026-09-11.

### Audit pages by cursor, with no `--all`

`list` and `lineage` take `--page-size` and `--cursor`, not `--page`. The CLI's auto-pagination loop only handles `page` + `page-size`, so it does not apply here and there is **no `--all` flag** on either command: you page manually, by passing the previous response's `nextCursor` back as `--cursor`.

`list` allows a page size of 1–200 (default 50); `lineage` counts *transactions* and allows 1–100 (default 25).

```bash
# lineage prints the whole envelope, so its nextCursor is readable
page=$(jamf-cli platform audit lineage <resource-id> --page-size 25 -o json)
cursor=$(printf '%s' "$page" | jq -r '.nextCursor // empty')
[ -n "$cursor" ] && jamf-cli platform audit lineage <resource-id> \
  --page-size 25 --cursor "$cursor"
```

> **Caveat on `list`.** Like every generated list command it unwraps the response envelope to the bare `items` array, which means `nextCursor` is **not** in its output. A `list` page past the first therefore cannot be driven from the command's own result: set `--page-size` to 200 and narrow the window with `--since`/`--until` and the filters instead, or recover the cursor from `-vvv` body logging. `lineage` is unaffected, because it is not treated as a list and prints the envelope intact.

```bash
# Everything that touched one resource, with each transaction's full context
jamf-cli platform audit lineage <resource-id> --since 2026-09-01T00:00:00Z
jamf-cli platform audit lineage <resource-id> --audit-type 'blueprint.*' --page-size 25

# One transaction end to end
jamf-cli platform audit transaction <tx-id>
```

`lineage` returns *complete* transactions (every event in each one, not only the events matching the resource), which is what gives you the context for what triggered a change.

> **Reading a refusal.** Ownership is checked before capability, so a foreign `X-Environment-Id` masks whether your credential holds `audit:read`. A `502` from these endpoints is evidence of a grant rather than of a missing one.

---

## Required privileges

Platform capabilities are granted when the API integration is created, in the Jamf Account portal's Platform API integrations picker. You search the picker by **name**, so both spellings are given below; the CLI prints them in a 403 and carries them in the command catalog (`jamf-cli commands -o json` → `privileges`, `gatewayPermissions`, with the declared scope level under `scopes`).

| Commands | Capability | Jamf Account picker |
|---|---|---|
| `ai-policies list`/`get`/`versions`/`version`/`deployment`, `ai-tools *` | `ai-policies:read` | Compliance > AI policies: Read |
| `ai-policies create` | `ai-policies:create` | Compliance > AI policies: Create |
| `ai-policies patch`, `publish` | `ai-policies:update` | Compliance > AI policies: Update |
| `ai-policies delete` | `ai-policies:delete` | Compliance > AI policies: Delete |
| `audit *` | `audit:read` | Admin identity and access > Audit events: Read |

The **Jamf Account commands report no privileges in the catalog**, because upstream strips that metadata from the published specs they are generated from. The grants they need, all under **Organization management** in the picker, are:

| Commands | Capability | Jamf Account picker |
|---|---|---|
| `account-licenses list` | `licensing:read` | Licensing: Read |
| `deal-registrations list` | `deal-registration:read` | Partner deal registration: Read |
| `distributor-*` | `distributor-actions:read` / `:create` / `:update` | Distributor actions |
| `sso-connections *` | `sso-connections:read` / `:create` / `:update` / `:delete` | SSO connections |
| `sso-domains *` | `sso-domains:read` / `:create` / `:update` / `:delete` | SSO domains |

A permission failure on any `platform` command exits **5** rather than 1. See [[Error Handling & Exit Codes]].

## See also

- [[Platform API GA Migration]]: the GA base URL, credentials, scope levels and the refused-command list
- [[Platform API Commands]]: blueprints, compliance benchmarks, platform devices and DDM reports (under `pro`)
- [[Setup Guide]]: `platform setup` and first-run configuration
- [[Configuration & Profiles]]: profiles, scope IDs and secret references
- [[Error Handling & Exit Codes]]: exit 5 for a 403, exit 8 for a policy refusal
- [[CLI Patterns]]: `--from-file`, `--set`, `--scaffold`, `--dry-run`, output formats
