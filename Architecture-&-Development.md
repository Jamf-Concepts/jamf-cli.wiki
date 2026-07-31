# Architecture & Development

## Project Structure

```
jamf-cli/
├── cmd/jamf-cli/          # Main entry point
├── internal/
│   ├── auth/                 # Auth providers (OAuth2, Platform OAuth2, Token) + Expirer/Refresher interfaces
│   ├── client/               # HTTP client with retry logic — Jamf Pro only
│   ├── commands/             # Hand-written commands (config, setup, completion)
│   │   ├── platform.go       # Platform setup wizard
│   │   ├── pro_*.go          # Hand-written Jamf Pro commands
│   │   ├── pro_blueprints.go, pro_compliance_benchmarks.go, pro_platform_*.go, pro_ddm_reports.go
│   │   │                     # Platform API commands (under pro namespace)
│   │   ├── protect_*.go      # Hand-written Jamf Protect commands
│   │   ├── school.go         # Bridge: wires all Jamf School commands under "school"
│   │   ├── school_*.go       # Hand-written Jamf School commands
│   │   └── pro/
│   │       └── generated/    # Auto-generated Jamf Pro resource commands (DO NOT EDIT)
│   ├── config/               # Config file loading, secret resolution
│   ├── cooldown/             # Destructive operation cooldown (per-profile delay)
│   ├── exitcode/             # Exit code constants and error types
│   ├── keychain/             # macOS Keychain integration
│   ├── output/               # Output formatters (table, JSON, CSV, YAML, XML, plain)
│   ├── platform/             # Platform helpers (Resolver, PrintOne, PrintList)
│   ├── protect/              # Protect helpers (Resolver, PrintOne, PrintList)
│   ├── school/               # School helpers (Resolver — name-to-ID/UUID mapping)
│   ├── registry/             # Shared interfaces (CLIContext, HTTPClient, ProtectClient, PlatformClient, SchoolClient)
│   ├── resolve/              # Device name-to-ID resolution (shared by device actions + flush)
│   └── spinner/              # Terminal spinner animation
├── generator/                # Code generator (see generator/README.md)
│   ├── parser/               # Modern API generator (OpenAPI → commands)
│   └── classic/              # Classic API generator (manifest-driven)
├── specs/                    # OpenAPI spec files (synced from Jamf Pro Server)
│   └── classic/              # Classic API resource manifest (resources.yaml)
├── .golangci.yml             # Linter config (excludes generated code, enables gofumpt)
├── completions/              # Shell completion scripts
├── scripts/                  # Utility scripts (API response dumper)
├── docs/                     # Documentation assets (demo GIF)
└── Makefile                  # Build, test, lint, generate targets
```

## Architecture Overview

### Auth Providers (`internal/auth/`)

Three providers implement the `auth.Provider` interface:

- **`OAuth2Provider`** — Client credentials flow against the Jamf Pro instance (`POST /api/oauth/token`). Tokens are cached to disk (`~/Library/Caches/jamf-cli/token-<hash>` on macOS, `~/.cache/jamf-cli/` on Linux) and reused across invocations until expiry. Session-affinity cookies (e.g. `APBALANCEID` on Jamf Cloud) are persisted alongside the token so repeated CLI calls land on the same load balancer node. Both caches are keyed by a SHA-256 hash of the URL + client ID and cleared automatically on `pro setup --rotate-credentials`. Thread-safe.
- **`PlatformOAuth2Provider`** — Client credentials flow against the Jamf Platform Gateway (e.g., `https://{region}.apigw.jamf.com/auth/token`). Uses the same disk token and cookie caches as `OAuth2Provider`. Requires `--tenant-id` for URL path rewriting: Classic API paths are routed through `/api/proclassic/tenant/{id}/`, modern API paths through `/api/pro/tenant/{id}/`. When this provider is active, `PersistentPreRunE` also constructs a `jamfplatform.NewClient()` SDK client for Platform API commands (blueprints, compliance-benchmarks, devices, device-groups, DDM reports).
- **`TokenProvider`** — Wraps a static bearer token. No refresh or caching logic.

In addition to the `Provider` interface, auth providers may implement optional interfaces:

- **`Refresher`** — `Refresh(ctx) (string, error)` — clears cached state (in-memory and on-disk) and exchanges credentials for a brand-new token. Implemented by `OAuth2Provider` and `PlatformOAuth2Provider`. Used by the `auth token --refresh` command.
- **`Expirer`** — `ExpiresAt() time.Time` — returns the current token's expiry. Implemented by `OAuth2Provider` and `PlatformOAuth2Provider`. Used by `auth token` to include `expires_at` in its JSON output.

Provider selection is determined in `root.go`'s `PersistentPreRunE` based on which credentials are available (Platform OAuth2 > OAuth2 > Token). The `pro setup` wizard exchanges admin credentials for a temporary bearer token to bootstrap OAuth2 client credentials — the admin password is never stored. The `platform setup` wizard validates credentials against the gateway and stores them in the keychain.

### HTTP Client (`internal/client/`)

The `Client` wraps `http.Client` with:

- **Authentication** — Injects `Authorization: Bearer <token>` using the active auth provider
- **Retry logic** — 3 retries with exponential backoff (1s, 2s, 4s). Respects `Retry-After` header for 429 responses.
- **Error mapping** — HTTP 401→exit 3, 403→exit 5, 404→exit 4, 429→exit 6
- **Verbose logging** — `-->` / `<--` lines on **stderr** when `--verbose` is set. Count flag: `-v` request/response lines, `-vv` adds headers, `-vvv` adds bodies (v1.14.0+)
- **Path normalization** — Prepends `/api` to OpenAPI paths that don't have it

### Client Middleware Chain (`root.go`)

The HTTP client is wrapped in middleware layers:

```
cliClient (real HTTP) → dryRunClient (intercepts writes) → spinnerClient (shows animation)
```

- **`cliOutput`** — Wraps `output.Formatter` with `--field` extraction. When `--field` is set, `PrintRaw` parses JSON and extracts the named field from each object, printing one value per line. Otherwise delegates to the standard formatter.
- **`dryRunClient`** — Active when `--dry-run`. GET/HEAD pass through; POST/PUT/PATCH/DELETE print `[dry-run]` to stderr and return `{}`.
- **`spinnerClient`** — Active when not `--quiet` and not `--verbose`. Shows braille spinner animation on stderr during requests.

### Release Update Notifier (`internal/commands/update_check.go`, v1.26.0+)

Started in `PersistentPreRunE` (before the auth-skip return, so auth-free commands are covered) and printed in `PersistentPostRunE` on the success path only, so it can neither delay nor interleave with the command's own output. Worth knowing if you add another background probe:

- **Every suppression rule lives in one place** — `updateCheckGate` holds the policy as plain data (version shape, three opt-outs, `--quiet`, `--no-hints`, TTY on *both* stdout and stderr, CI markers, skipped commands), so it is testable without a terminal, a network, or a command tree. `mcp` must stay in the skip set: it speaks JSON-RPC over stdio.
- **The latest version comes from the Go module proxy**, with the GitHub `releases/latest` redirect as fallback. The GitHub **API** must not be added as a source — its 60-req/hour unauthenticated budget is per IP, so one corporate NAT exhausts it. Version comparison uses `golang.org/x/mod/semver`; `compareProVersions` in `root.go` is not reusable (it truncates to three ints and ignores prerelease ordering).
- **Notify, never self-update.** `detectInstallKind` classifies the install path and prints the upgrade command that actually works for it. Homebrew installs get a 24-hour grace period after a release because the tap is bumped afterwards.
- Probe runs in a goroutine with a 2s deadline; result cached in `.update-cache.json` beside the config file (0600, temp-file-then-rename, mirroring `writeVersionCache`) for 24h, or 1h after a failure so an offline machine stops paying the timeout.
- `main.resolveVersion` falls back to `debug.ReadBuildInfo` — without it every `go install` build reports `dev` and silently opts out of the check.

Design rationale is recorded in `docs/solutions/design-patterns/release-update-notifier-2026-07-29.md`. User-facing documentation: [[Configuration & Profiles#Release Update Notice (v1.26.0+)]].

### Output Formatter (`internal/output/`)

The `Formatter` handles five output formats:

- **Table** — Smart column selection, ANSI colors, status symbols (●/○/◐), relative timestamps, summary header
- **JSON** — Pretty-printed with 2-space indentation
- **CSV** — Standard RFC 4180 output with headers
- **YAML** — 2-space indented via `gopkg.in/yaml.v3`
- **Plain** — Tab-separated values, no headers

Table output features smart column selection: `id` and `name` are always shown first, followed by status-like columns and key identifiers. `--wide` shows all columns.

### Exit Codes (`internal/exitcode/`)

The `exitcode.Error` type wraps errors with a specific exit code. The `CodeFrom()` function extracts exit codes from error chains using `errors.As`. Codes 0-6 map to specific error categories.

### Keychain (`internal/keychain/`)

Uses `go-keyring` for cross-platform keychain access. The `Store` interface has `Get`, `Set`, `Delete` methods. Reference format: `keychain:service/profile/field`.

### Overview Command (`internal/commands/pro_overview.go`)

The `overview` command fetches data from ~39 API endpoints in parallel using a semaphore-bounded goroutine pool and mutex-protected results map. It integrates both the Modern API (`/api/v1/`, `/api/v2/`) and the Classic API (`/JSSResource/`) through dedicated helpers:

- **`fetchPaginatedCount()`** — Modern API paginated endpoints (reads `totalCount` from page 1)
- **`fetchArrayCount()`** — Modern API array endpoints (counts JSON array elements)
- **`fetchClassicCount()`** — Classic API list endpoints (parses wrapper key, e.g., `{"policies": [...]}`)
- **`fetchClassicNestedSize()`** — Classic API nested structures (reads `size` field from inner object)

Table output includes color-coded status indicators (green for healthy states, red for failures/alerts).

### Secret Resolution (`internal/config/`)

`ResolveSecret()` dispatches on prefix:
- `env:VAR` → `os.Getenv(VAR)`
- `file:/path` → `os.ReadFile(path)` + trim whitespace
- `keychain:ref` → keychain lookup via `ParseRef()`
- anything else → rejected with error (plaintext literals are not allowed)

## Jamf Protect Architecture

Jamf Protect commands differ significantly from Jamf Pro commands. They are entirely hand-written (no code generation) and use the Jamf Protect Go SDK (`jamfprotect-go-sdk`) instead of raw HTTP calls.

### SDK-Based Client

Protect commands use `registry.ProtectClient`, an interface backed by the `jamfprotect.Client` from the SDK. The SDK handles GraphQL query construction, token lifecycle (OAuth2 client credentials), and response parsing internally. There is no use of `internal/auth/` or `internal/client/` for Protect operations.

Auth resolution for Protect happens in `resolveProtectClient()` in `root.go`:

1. Protect-specific env vars (`JAMFPROTECT_URL`, `JAMFPROTECT_CLIENT_ID`, `JAMFPROTECT_CLIENT_SECRET`)
2. Config profile (when `product: protect` is set)
3. Generic env vars (`JAMF_URL`, `JAMF_CLIENT_ID`, `JAMF_CLIENT_SECRET`) as fallback

### Resolver Pattern

All Protect resources are referenced by name in the CLI. The `protect.NewResolver()` creates a `Resolver` that converts names to internal IDs/UUIDs by listing all resources of a type and matching by name. Each resource type has its own resolve method (e.g., `ResolvePlanID`, `ResolveAnalyticUUID`, `ResolveExceptionSetUUID`).

### Flatten/Export Pattern

Protect commands use two output patterns:

- **`flattenX()`** functions convert SDK response types into clean `map[string]any` for table/CSV/plain output, reducing nested objects to names or counts
- **`xToInput()`** functions convert SDK response types to input types, stripping server-generated fields (IDs, timestamps). Used by `export` commands to produce round-trippable output

The `printProtectResult()` helper dispatches between these: table/CSV/plain formats use the flattened map, while JSON/YAML output uses the full SDK struct.

### Helper Functions (`protect_helpers.go`)

Shared helpers for Protect and Platform commands (originally Protect-only, renamed to generic names):

- `readInput()` — reads JSON/YAML from `--from-file` or stdin
- `unmarshalInput()` — tries JSON first, then YAML
- `printResult()` — table-aware output (flatten for table/CSV/plain, full struct for JSON/YAML)
- `printExport()` — outputs JSON (default) or YAML based on output format
- `confirmDelete()` / `confirmReplace()` — confirmation prompts with `--yes`, `--no-input`, and `--dry-run` support

### Export/Import and Name Resolution

All `export` commands produce files that use **names** for cross-resource references instead of IDs/UUIDs. This makes exported files human-readable, portable across tenants, and suitable for version control.

When `apply` processes an exported file, it resolves names back to IDs/UUIDs via the Resolver before calling the SDK. For example, a plan export references its action config, exception sets, analytic sets, USB control set, and telemetry config all by name. Plans and analytic sets use custom export types (`planExport`, `analyticSetExport`) with dedicated conversion functions (`planExportToInput`, `analyticSetExportToInput`).

Analytics and unified logging filters additionally support a community YAML schema compatible with the [jamf/jamfprotect](https://github.com/jamf/jamfprotect) repository. The `import` command reads YAML files and upserts resources (matched by name). The `export` command produces YAML output in the community schema. Conversion functions (`analyticYAMLToInput`, `analyticToYAML`, `ulfYAMLToInput`, `ulfToYAML`) handle the schema translation.

### File Structure Convention

All Protect command files follow the `protect_` prefix convention:

| File | Purpose |
|------|---------|
| `protect.go` | Bridge: wires all Protect commands under `protect` namespace |
| `protect_plans.go` | Plans commands (list, get, apply, delete, export, config-profile) |
| `protect_analytics.go` | Analytics commands (list, get, apply, delete, import, export) |
| `protect_analytic_sets.go` | Analytic sets (list, get, apply, delete, add/remove-analytic, export) |
| `protect_exception_sets.go` | Exception sets (list, get, apply, delete, add/remove-exception, export) |
| `protect_rscs.go` | Removable storage control sets (list, get, apply, delete, add/remove-rule, export) |
| `protect_action_configs.go` | Action configs (list, get, apply, delete, export) |
| `protect_telemetry.go` | Telemetry configs (list, get, apply, delete, export) |
| `protect_prevent_lists.go` | Custom prevent lists (list, get, apply, delete, export) |
| `protect_ulf.go` | Unified logging filters (list, get, apply, delete, import, export) |
| `protect_computers.go` | Computers (list, get, delete, set-plan, update) |
| `protect_roles.go` | Roles (list, get, apply, delete, export) |
| `protect_users.go` | Users (list, get, apply, delete, export) |
| `protect_groups.go` | Groups (list, get, apply, delete, export) |
| `protect_api_clients.go` | API clients (list, get, apply, delete, export) |
| `protect_auth.go` | Auth utilities (`auth token` — prints a valid access token) |
| `protect_org.go` | Data forwarding, data retention, downloads, config freeze, connections |
| `protect_alerts.go` | Alerts (list, get, update-status, status-counts) |
| `protect_insights.go` | CIS benchmark insights (list, enable, disable, computers, compliance-score) |
| `protect_audit_logs.go` | Audit logs (list with `--start`/`--end` date range, 7-day max) |
| `protect_permissions.go` | API client RBAC permissions (read/write scopes for current client) |
| `protect_overview.go` | Protect instance overview (parallel API calls) |
| `protect_setup.go` | Interactive setup wizard |
| `protect_helpers.go` | Shared helper functions |

## Jamf Platform API Architecture

Platform commands use the `jamfplatform-go-sdk` (REST-based). Like Protect, the SDK handles its own OAuth2 auth, retry, and pagination. Platform commands live under the `pro` namespace (not a separate product) and appear in the "Platform:" help group.

> **Note:** The Platform API is currently in **beta**. See the [Platform API documentation](https://developer.jamf.com/platform-api/reference/getting-started-with-platform-api) for details.

### SDK-Based Client

Platform commands use `registry.PlatformClient`, an interface backed by the `jamfplatform.Client` from the SDK. The SDK handles OAuth2 token lifecycle internally. `PersistentPreRunE` detects `PlatformOAuth2Provider`, extracts credentials, and passes them to `jamfplatform.NewClient()`. The Platform SDK client coexists with the Pro HTTP client in `CLIContext` — a single `auth-method: platform` profile enables both.

### Runtime Gating

Platform commands are always registered (visible in `pro --help`) but check `requirePlatformClient(cliCtx)` at the top of `RunE`. When platform auth isn't configured, users get a clear error with setup instructions.

### Name Resolution

`internal/platform/Resolver` maps names to IDs via lazy-cached list calls:
- Blueprints → by name
- Benchmarks → by title
- Baselines → by title
- Device groups → by name
- Devices → serial number auto-detection (UUIDs contain hyphens, serials don't)

### Code Generation for Platform Commands

As of v1.15.0, Platform API CRUD and action operations are generated from OpenAPI specs using the same generator pipeline as Jamf Pro commands. Generated files live in `internal/commands/platform/generated/` and are created by `make generate`.

Hand-written files own business logic only: `apply` (upsert), `export`, `import-profile`, `clone`, scope management, and any operation that orchestrates multiple API calls.

```
specs/platform/          ──► generator/platform/    ──► internal/commands/platform/generated/
(OpenAPI specs)              template.go                 + registry.go
```

CI enforces `specs/platform/` and `internal/commands/platform/generated/` stay in sync — run `make sync-platform-specs && make generate` after any spec change.

### File Structure

| File | Purpose |
|------|---------|
| `platform.go` | Platform setup wizard |
| `pro_blueprints.go` | Blueprints business logic: apply, export, clone, scope, components, import-profile, report |
| `pro_compliance_benchmarks.go` | Benchmarks business logic: baselines, rules, stats, device-results, compliance, export, clone |
| `pro_platform_devices.go` | Platform device business logic: actions (erase, restart, etc.) |
| `pro_platform_device_groups.go` | Device groups business logic: member management, apply, export |
| `pro_ddm_reports.go` | DDM declaration status reports |
| `pro_report_platform.go` | Platform-specific reports (blueprint-status, compliance, DDM) |
| `pro_platform_helpers.go` | `requirePlatformClient()`, `printScaffold()` |
| `internal/commands/platform/generated/` | Auto-generated Platform API CRUD + action commands (DO NOT EDIT) |
| `internal/platform/resolve.go` | Name-to-ID resolver |

### Shared Helpers

Platform commands reuse the same helpers as Protect commands (`protect_helpers.go`):
- `readInput()`, `unmarshalInput()`, `printResult()`, `printExport()`
- `confirmDelete()`, `confirmReplace()`

Platform-specific helpers live in `pro_platform_helpers.go`:
- `requirePlatformClient()` — gate that returns an error when platform auth is not configured
- `printScaffold()` — marshals a struct to indented JSON for `--scaffold`

## Jamf School Architecture

Jamf School commands differ from both Pro and Protect. They are hand-written (no code generation) and use the `jamfschool-go-sdk` (REST-based, like Platform). School uses API key authentication (network ID + API key) rather than OAuth2.

### SDK-Based Client

School commands use `registry.SchoolClient`, an interface backed by the `jamfschool.Client` from the SDK. The SDK handles API key injection, retry logic, and HTTP request construction internally. There is no use of `internal/auth/` or `internal/client/` for School operations.

Auth resolution for School happens in `resolveSchoolClient()` in `root.go`:

1. School-specific env vars (`JAMFSCHOOL_URL`, `JAMFSCHOOL_NETWORK_ID`, `JAMFSCHOOL_API_KEY`)
2. Config profile (when `product: school` is set)
3. Generic env var (`JAMF_URL`) as URL fallback

When platform credentials are also present (`JAMFSCHOOL_PLATFORM_URL` or profile `platform-url` + `client-id` + `client-secret` + `tenant-id`), a `PlatformClient` is additionally constructed. This enables Platform API commands (blueprints, DDM reports) under the `school` namespace.

### Resolver Pattern

School uses the same lazy-cached resolver pattern as Protect. `school.NewResolver()` creates a `Resolver` that converts names to IDs/UUIDs by listing all resources of a type and matching by name. Devices have dual-key resolution (name or serial number maps to UDID). Users have dual-key resolution (username or email maps to ID).

### Key Differences from Pro and Protect

- **Auth:** API key + Network ID (not OAuth2). No token management, caching, or refresh.
- **Deletion semantics:** Devices and apps use `trash` (soft delete) instead of `delete`. Other resources use hard `delete`.
- **Read-only resources:** Profiles, locations, and DEP devices are read-only (list + get only).
- **Dual-URL model for Platform:** School profiles store a separate `platform-url` for the gateway, unlike Pro which uses a single URL for both.
- **No auth token command:** School uses API keys, not OAuth2 tokens.

### File Structure

| File | Purpose |
|------|---------|
| `school.go` | Bridge: wires all School commands under `school` namespace |
| `school_setup.go` | Interactive setup wizard + platform credential collection |
| `school_overview.go` | Instance overview (9-10 parallel calls) |
| `school_devices.go` | Device CRUD + actions (restart, refresh, unenroll, erase, trash, restore) |
| `school_device_groups.go` | Device group CRUD + membership management |
| `school_users.go` | User CRUD |
| `school_groups.go` | User group CRUD |
| `school_classes.go` | Class CRUD + assign-users + devices |
| `school_profiles.go` | Profile list + get (read-only) |
| `school_apps.go` | App list + get + create + trash |
| `school_locations.go` | Location list + get (read-only) |
| `school_ibeacons.go` | iBeacon CRUD |
| `school_dep_devices.go` | DEP device list + get by serial |
| `internal/school/resolve.go` | Name-to-ID/UUID resolver |

## Optimistic Locking (Prestages)

Prestage resources use a `versionLock` integer field for optimistic concurrency control. The generated code handles this transparently.

### Detection

`detectVersionLock()` in `parser.go` scans PUT and POST request body schemas at generation time for a `versionLock` property. `opHasVersionLock` (a template function) checks individual operations rather than the resource as a whole — this prevents unnecessary version lock injection on operations whose request body has no `versionLock` (e.g., `add-history-note`, attachment `delete-multiple`).

### Runtime Behavior

Helper functions in `registry.go`:
- **`fetchVersionLock()`** — GETs the current resource to read `versionLock` values
- **`injectVersionLocks()`** — deep-merges server-side `versionLock` fields into the user's request body
- **`mergeVersionLocks()`** — recursively walks nested objects to inject version locks at all levels (`locationInformation`, `purchasingInformation`, `accountSettings`)
- **`setVersionLockZero()`** / **`zeroVersionLocks()`** — sets all `versionLock` fields to `0` for new resource creation

The user never needs to manage `versionLock` values — the CLI fetches, injects, and sends the correct values automatically.

## Destructive Cooldown (`internal/cooldown/`)

The `cooldown` package enforces a minimum delay between destructive operations on a per-profile basis. This prevents runaway automation from cascading through destructive commands without a breather.

- **Default:** 10 seconds (`defaultCooldown`)
- **State file:** `~/.config/jamf-cli/cooldown.json` — JSON map of profile name → RFC3339Nano timestamp
- **`Enforce(profileName, noInput, configured)`** — checks elapsed time since last destructive op; sleeps if needed
- **`Record(profileName)`** — saves current time after a successful destructive operation

Bypass rules:
- `noInput=true` → always skips (CI/CD)
- `configured=0` → explicitly disabled for the profile
- Empty profile name → skips (env-var auth, typically CI/CD)

Generated commands call `cooldown.Enforce()` before the confirmation prompt and `cooldown.Record()` after successful execution for any operation marked as destructive.

## Code Generation

Commands for Jamf Pro API resources are auto-generated from OpenAPI specs (modern API) and a YAML manifest (classic API). **Never edit files in `internal/commands/pro/generated/`** — they are overwritten by `make generate`.

### Generator pipeline

```
specs/*.yaml ──────────────► generator/parser/   ──► internal/commands/pro/generated/*.go
                               ParseSpec()            + registry.go
                               Generator.Generate()

specs/classic/resources.yaml ► generator/classic/ ──► internal/commands/pro/generated/classic_*.go
                               ParseManifest()        + classic_registry.go
                               Generator.Generate()

Entrypoint: generator/main.go (runs both generators)
```

Templates are Go `const` strings embedded directly in the generator source — NOT separate `.tmpl` files:

| Template | File | Generates |
|----------|------|-----------|
| `resourceTemplate` | `generator/parser/generator.go` | Per-resource command file (modern API) |
| `registryTemplate` | `generator/parser/generator.go` | `registry.go` (wires all modern commands) |
| `classicResourceTemplate` | `generator/classic/generator.go` | Per-resource command file (classic API) |
| `classicRegistryTemplate` | `generator/classic/generator.go` | `classic_registry.go` (wires all classic commands) |

See `generator/README.md` in the repo for the full template function reference, key types, and testing workflow.

The generated commands include:
- Proper HTTP methods and paths
- Query parameter flags (pagination, sort)
- Auto-pagination support (`--all` flag)
- Request body reading from stdin
- `--scaffold` flag on create/update commands (generates JSON template from schema, skipping read-only fields, using example values where available)
- `Example:` help text for each operation showing common usage patterns (e.g., `--field`, `--scaffold`, `-o yaml`, `jq` piping)

**Singleton detection:** Resources with no `{id}` in any path and a non-paginated GET + PUT on the same path are detected as singletons (settings-style objects). Singletons get a `get` command instead of `list`, use a singular CLI name (no plural suffix), and skip `apply`/`--name` lookup. Examples: `cache`, `client-check-in`, `self-service-settings`, `reenrollment`.

**Multi-family specs:** Some spec files contain multiple independent CRUD families under the same parent path (e.g. `SelfServiceBranding.yaml` has both `/v1/self-service/branding/macos` and `/v1/self-service/branding/ios`, each with their own `/{id}` paths). The generator splits these into one resource per family: `self-service-branding-macos` and `self-service-branding-ios`.

### Where to make changes

| I want to... | Edit this file |
|---|---|
| Change behavior of all modern API commands | `generator/parser/generator.go` (`resourceTemplate`) |
| Change behavior of all classic API commands | `generator/classic/generator.go` (`classicResourceTemplate`) |
| Change how OpenAPI specs are parsed | `generator/parser/parser.go` |
| Change singleton detection logic | `generator/parser/parser.go` → `detectSingleton()` |
| Change multi-family spec splitting | `generator/parser/parser.go` → `splitByPathFamilies()` |
| Change how classic YAML manifest is parsed | `generator/classic/parser.go` |
| Add a new resource to the classic API | `specs/classic/resources.yaml` |

### Regenerating commands

```bash
# After updating specs or generator templates
make generate

# Verify generated code is up to date (same check CI runs)
make verify-generated

# Sync specs from jamf/jss repo (see docs/sync-specs.md for full process)
make sync-specs JAMF_SERVER_PATH=/path/to/jamf-pro-server

# OR sync from a consolidated /api/schema/ monolith (v1.14.0+)
make sync-spec JAMF_MONOLITH_SPEC=./monolith.json
```

Two sync pipelines:

- **Per-resource specs** (`make sync-specs`) — sourced from the `jamf/jss` repository, scattered across subdirectories under `**/swagger_docs/uapi/*.yaml`.
- **Monolith splitter** (`make sync-spec`, v1.14.0+) — accepts a single consolidated OpenAPI document (the `/api/schema/` endpoint on any Jamf Pro instance, or any local/URL-hosted bundle) and routes each path into the `specs/*.yaml` file that currently owns it. Components are classified as **exclusive** (inlined into owning file) or **shared** (emitted to `specs/_MonolithLibrary.yaml` and referenced via external `$ref`). Knobs live in `generator/monolith/overrides.go`: `TagFilenameOverrides` (tag → filename), `DroppedTags` (legacy/preview tags to strip), `PreservedSpecs` (files sourced outside the public monolith, left untouched).

The current spec version is tracked in `specs/VERSION`.

### Classic API generator

The Classic API (`/JSSResource/`) uses a separate manifest-driven generator since there are no OpenAPI specs for these endpoints.

```
specs/classic/resources.yaml → generator/classic/ → internal/commands/pro/generated/classic_*.go
```

The manifest (`specs/classic/resources.yaml`) defines each resource with:
- **`path`** — the JSSResource endpoint path
- **`cli_name`** — the CLI command name (e.g., `classic-policies`)
- **`operations`** — which CRUD operations to generate. Omitting this field uses the defaults (`list`, `get`, `create`, `update`, `delete`). Setting `operations: []` explicitly generates no CRUD commands (useful for resources with only extra lookups).
- **`id_path`** — overrides the URL path segment between the resource base path and the numeric ID (default: `"id"`). Used for resources where the API uses a different path structure (e.g., `accounts/groupid/{id}` instead of `accounts/id/{id}`).
- **`lookups`** — extra lookup paths (e.g., `--name` resolution via `/name/{name}`)
- **`wrapper_key`** — the JSON envelope key for list responses (e.g., `{"policies": [...]}`)

The Classic generator produces commands under the `classic-` prefix and handles the Classic API's JSON envelope format (response unwrapping). Commands are registered via `RegisterClassicCommands()` in `root.go`.

The client's path normalization skips the `/api` prefix for paths starting with `/JSSResource/`.

Since **v1.26.0** the classic registry template also owns the configuration-profile `<payloads>` wire format: `normalizeClassicProfilePayloadsForSend` is the final body transform on create/update/apply for the two profile resources, and `verifyClassicProfileStored` re-reads the stored payload afterwards and warns on any value the server changed. The behaviour and the server model behind it (Jamf PI-827, wire-verified per payload type) are recorded in `docs/solutions/conventions/classic-profile-payload-ampersand-escaping-2026-07-30.md` — read that before touching the escaping, and note that it must **not** extend to AppConfig fields, which are spec-compliant. User-facing detail: [[Jamf Pro Commands#Payload wire handling — v1.26.0+]].

Endpoints whose shape the manifest can't express are hand-written instead — e.g. `computerapplicationusage` carries a date range in its URL path, so `classic-computer-app-usage` lives in `internal/commands/pro_classic_app_usage.go` (v1.25.0+) with a comment in `resources.yaml` marking why it is absent from the manifest.

## Make Targets

| Target | Description |
|--------|-------------|
| `make build` | Build binary to `bin/jamf-cli` |
| `make install` | Install to `$GOPATH/bin` |
| `make test` | Run all tests with verbose output |
| `make test-cover` | Run tests with coverage report |
| `make lint` | Run `golangci-lint` (skips generated code via `.golangci.yml`) |
| `make fmt` | Format code with `go fmt` and `gofumpt` |
| `make generate` | Generate CLI commands from OpenAPI specs + Classic manifest (includes `go fmt`) |
| `make verify-generated` | Regenerate from scratch and verify no diff — same check CI runs |
| `make sync-specs` | Sync per-resource specs from `jamf/jss` checkout and regenerate |
| `make sync-spec` | Split a consolidated `/api/schema/` monolith into `specs/` and regenerate (v1.14.0+) |
| `make site` | Build binary, generate `commands.json`, and serve the GitHub Pages site locally at `:8080` |
| `make release` | Release with goreleaser |
| `make release-snapshot` | Test release build (no publish) |
| `make clean` | Remove build artifacts |
| `make deps` | Tidy and download Go modules |

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes (run `make fmt` and `make lint`)
4. Run tests (`make test`)
5. Submit a pull request

### Adding a feature to all generated commands

1. Edit the template `const` in `generator/parser/generator.go` (or `generator/classic/generator.go`)
2. If new template data is needed, update `parser.Resource` / `parser.Operation` in `generator/parser/types.go`
3. Run: `make generate && make test`
4. Verify: `make verify-generated`

### Syncing specs for a new Jamf Pro version

Two pipelines — pick whichever source is available.

**A. Monorepo checkout (per-resource specs):**

1. `make sync-specs JAMF_SERVER_PATH=/path/to/jamf-pro-server`
2. Review: `git diff --stat -- internal/commands/pro/generated/`
3. Run: `make test`

**B. Consolidated `/api/schema/` monolith (v1.14.0+):**

1. Fetch the monolith (needs auth):
   `curl -H "Authorization: Bearer $JAMF_TOKEN" https://<instance>/api/schema/ -o monolith.json`
2. `make sync-spec JAMF_MONOLITH_SPEC=./monolith.json`
3. Review: `git diff --stat -- specs/ internal/commands/pro/generated/`
4. Run: `make test`

After either ingest, any **new tag** will surface as a new resource command and trip `TestApplyProGroups_AllCommandsGrouped` — wire the command into the correct `proGroupMap` entry in `internal/commands/groups.go`.

### Adding a new Jamf Pro hand-written command

1. Create a new file in `internal/commands/` with `pro_` prefix
2. Wire it into the pro command in `pro.go`
3. Add to the appropriate group in `groups.go` (`proGroupMap`)
4. Optionally add a short alias in `aliases.go` (`commandAliases`)

### Adding a new Jamf Protect command

1. Create a new file in `internal/commands/` with `protect_` prefix
2. Wire it into the protect command in `protect.go`
3. Add to the appropriate group in `groups.go` (`protectGroupMap`)
4. Optionally add a short alias in `aliases.go` (`protectAliases`)

### Adding a new Jamf School command

1. Create a new file in `internal/commands/` with `school_` prefix
2. Wire it into the school command in `school.go`
3. Add to the appropriate group in `groups.go` (`schoolGroupMap`)
4. Optionally add a short alias in `aliases.go` (`schoolAliases`)
5. Add resolver method in `internal/school/resolve.go` if name-to-ID lookup needed

### Adding API resource coverage

1. Add/update the OpenAPI spec in `specs/`
2. Run `make generate`
3. Verify the generated commands with `jamf-cli commands -o table --wide`
