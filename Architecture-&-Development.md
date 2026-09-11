# Architecture & Development

## Project Structure

```
jamf-cli/
├── cmd/jamf-cli/          # Main entry point
├── internal/
│   ├── auth/                 # Auth providers (OAuth2, Platform OAuth2, Token), Expirer/Refresher,
│   │                         #   and Scope (organization / platform environment / tenant)
│   ├── bodyinput/            # Shared JSON-or-YAML request-body decoding (Platform + Security Cloud --from-file)
│   ├── blueprintcomponents/  # DDM component scaffolds
│   ├── client/               # HTTP client with retry, gateway path rewriting, 403 hints — Jamf Pro only
│   ├── commands/             # Hand-written commands (config, setup, completion)
│   │   ├── platform.go       # Platform gateway setup + region/scope handling
│   │   ├── platform_account.go, platform_audit.go
│   │   │                     # `platform` namespace: Jamf Account (US-only) and platform audit
│   │   ├── pro_*.go          # Hand-written Jamf Pro commands
│   │   ├── pro_blueprints.go, pro_compliance_benchmarks.go, pro_platform_*.go, pro_ddm_reports.go
│   │   │                     # Platform API business logic (under the pro namespace)
│   │   ├── protect_*.go      # Hand-written Jamf Protect commands
│   │   ├── school.go, school_*.go     # Jamf School
│   │   ├── security.go, security_setup.go
│   │   │                     # Jamf Security Cloud bridge (wires BOTH generated trees) + credential setup
│   │   ├── gateway_coverage.go, privilege_error.go
│   │   │                     # Pre-flight API-match refusal (exit 8) and the 403 vocabulary split
│   │   ├── pro/generated/       # Auto-generated Jamf Pro + Classic commands (DO NOT EDIT)
│   │   ├── platform/generated/  # Auto-generated Platform API + gateway-served Security Cloud commands (DO NOT EDIT)
│   │   └── security/generated/  # Auto-generated Radar-API Security Cloud commands (DO NOT EDIT)
│   ├── config/               # Config file loading, secret resolution
│   ├── cooldown/             # Destructive operation cooldown (per-profile delay)
│   ├── exitcode/             # Exit code constants and error types
│   ├── gateway/              # Runtime gateway-coverage table + refusal/note wording
│   ├── httptransport/        # Shared transport plumbing
│   ├── keychain/             # macOS Keychain integration
│   ├── output/               # Output formatters (table, JSON, CSV, YAML, XML, plain, ndjson, raw)
│   ├── platform/             # Platform helpers (Resolver, PrintOne, PrintList, ReportDryRun)
│   ├── privileges/           # Capability slug → Jamf Account section + permission name
│   ├── profileconvert/       # Mobileconfig/plist → DDM conversion
│   ├── progress/             # Pagination progress reporting
│   ├── protect/              # Protect helpers (Resolver, PrintOne, PrintList)
│   ├── registry/             # Shared interfaces (CLIContext, HTTPClient, ProtectClient, PlatformClient, SchoolClient)
│   ├── resolve/              # Device name-to-ID resolution (shared by device actions + flush)
│   ├── school/               # School helpers (Resolver — name-to-ID/UUID mapping)
│   ├── scope/                # Classic API scope XML types
│   ├── security/             # Security Cloud client: three independent scoped-credential token caches
│   ├── spinner/              # Terminal spinner animation
│   └── xmlconv/              # XML ↔ map conversion
├── generator/                # Code generators (see generator/README.md)
│   ├── parser/               # Modern Pro API generator (OpenAPI → commands); also parses Security Cloud specs
│   ├── classic/              # Classic API generator (manifest-driven)
│   ├── classicschema/        # Derives specs/classic/schemas.json (Classic request-body shapes)
│   ├── gateway/              # Derives specs/gateway/coverage.json and the runtime coverage table
│   ├── monolith/             # Consolidated-OpenAPI splitter and subtree extractor
│   ├── platform/             # Platform API + gateway-served Security Cloud generator
│   ├── security/             # Radar-API Security Cloud generator
│   └── site/                 # Site data generator (introspects the binary → commands.json)
├── specs/                    # OpenAPI specs and manifests
│   ├── JamfProAPI.yaml       # the whole modern Jamf Pro API, one normalised document
│   ├── AppInstallers.yaml    # /v1/app-installers, derived from the gateway's pro_api.json
│   ├── classic/              # Classic resource manifest (resources.yaml) + schemas.json
│   ├── gateway/              # coverage.json — which Pro/Classic endpoints the gateway publishes
│   ├── platform/             # Platform + Security Cloud gateway specs (from jamfplatform-go-sdk)
│   └── security/             # Radar-API Security Cloud specs
├── .golangci.yml             # Linter config (excludes generated code, enables gofumpt)
├── docs/                     # Guides, solution postmortems, and the GitHub Pages site (docs/site/)
├── skills/                   # Claude Code skills plugin
├── scripts/                  # Utility scripts (spec fetching, audit-coverage simulation)
└── Makefile                  # Build, test, lint, generate, sync, verify targets
```

## Architecture Overview

### Auth Providers (`internal/auth/`)

Three providers implement the `auth.Provider` interface:

- **`OAuth2Provider`**: Client credentials flow against the Jamf Pro instance (`POST /api/oauth/token`). Tokens are cached to disk (`~/Library/Caches/jamf-cli/token-<hash>` on macOS, `~/.cache/jamf-cli/` on Linux) and reused across invocations until expiry. Session-affinity cookies (e.g. `APBALANCEID` on Jamf Cloud) are persisted alongside the token so repeated CLI calls land on the same load balancer node. Both caches are keyed by a SHA-256 hash of the URL + client ID and cleared automatically on `pro setup --rotate-credentials`. Thread-safe.
- **`PlatformOAuth2Provider`**: Client credentials flow against the Jamf Platform gateway (`https://{region}.api.jamfcloud.com/auth/token`, at the root on both the GA and the retired host). Uses the same disk token and cookie caches as `OAuth2Provider`. It carries an `auth.Scope` at **one of three levels**: organization (no ID at all, resolved from the access token), platform environment (`--environment-id` / `JAMF_ENVIRONMENT_ID`), or the legacy tenant (`--tenant-id` / `JAMF_TENANT_ID`). The three are mutually exclusive, since an integration is created at one level in Jamf Account and its credential only works with that level.

  The scope travels in a **header**, not the URL: `setScopeHeader` (`internal/client/client.go`) stamps `X-Environment-Id` or `X-Tenant-Id` on the request (and on the multipart-upload path), and answers nothing at all for organization scope. `rewritePathForGateway` in the same file maps instance paths onto their gateway namespace (`/JSSResource/x` → `/proclassic/x`, `/api/v1/x` → `/pro/v1/x`), with **no `/api` prefix** and **no `/tenant/{id}` segment**; both were dropped at GA and the pre-GA forms 404. When this provider is active, `PersistentPreRunE` also constructs a `jamfplatform.NewClient()` SDK client for the Platform API commands.

  Selection is not limited to a profile's `auth-method: platform` key. The gateway **host alone** requests platform auth (`isPlatformGatewayURL`, matching the `.api.jamfcloud.com` suffix), which is what makes organization scope reachable from `JAMF_URL` + `JAMF_CLIENT_ID` + `JAMF_CLIENT_SECRET` in CI, where there is no ID to key off. A profile still naming the retired `{region}.apigw.jamf.com` is refused inside `newPlatformSDKClient`, so every caller hits the same guard.
- **`TokenProvider`**: Wraps a static bearer token. No refresh or caching logic.

In addition to the `Provider` interface, auth providers may implement optional interfaces:

- **`Refresher`**: `Refresh(ctx) (string, error)` clears cached state (in-memory and on-disk) and exchanges credentials for a brand-new token. Implemented by `OAuth2Provider` and `PlatformOAuth2Provider`. Used by the `auth token --refresh` command.
- **`Expirer`**: `ExpiresAt() time.Time` returns the current token's expiry. Implemented by `OAuth2Provider` and `PlatformOAuth2Provider`. Used by `auth token` to include `expires_at` in its JSON output.

`root.go`'s `PersistentPreRunE` picks the provider from whichever credentials are available (Platform OAuth2 > OAuth2 > Token). The `pro setup` wizard exchanges admin credentials for a temporary bearer token to bootstrap OAuth2 client credentials; the admin password is never stored. The `platform setup` wizard validates credentials against the gateway and stores them in the keychain.

### HTTP Client (`internal/client/`)

The `Client` wraps `http.Client` with:

- **Authentication**: Injects `Authorization: Bearer <token>` using the active auth provider
- **Retry logic**: 3 retries with exponential backoff (1s, 2s, 4s). Respects `Retry-After` header for 429 responses.
- **Error mapping**: HTTP 401→exit 3, 403→exit 5, 404→exit 4, 429→exit 6
- **Verbose logging**: `-->` / `<--` lines on **stderr** when `--verbose` is set. Count flag: `-v` request/response lines, `-vv` adds headers, `-vvv` adds bodies (v1.14.0+)
- **Path normalization**: Prepends `/api` to OpenAPI paths that don't have it

### Client Middleware Chain (`root.go`)

`root.go` wraps the HTTP client in middleware layers:

```
cliClient (real HTTP) → dryRunClient (intercepts writes) → spinnerClient (shows animation)
```

- **`cliOutput`**: Wraps `output.Formatter` with `--field` extraction. When `--field` is set, `PrintRaw` parses JSON and extracts the named field from each object, printing one value per line. Otherwise delegates to the standard formatter.
- **`dryRunClient`**: Active when `--dry-run`. GET/HEAD pass through; POST/PUT/PATCH/DELETE print `[dry-run]` to stderr and return `{}`.
- **`spinnerClient`**: Active when not `--quiet` and not `--verbose`. Shows braille spinner animation on stderr during requests.

### Release Update Notifier (`internal/commands/update_check.go`, v1.26.0+)

Started in `PersistentPreRunE` (before the auth-skip return, so auth-free commands are covered) and printed in `PersistentPostRunE` on the success path only, so it can neither delay nor interleave with the command's own output. Constraints to respect if you add another background probe:

- **Every suppression rule lives in one place**: `updateCheckGate` holds the policy as plain data (version shape, three opt-outs, `--quiet`, `--no-hints`, TTY on *both* stdout and stderr, CI markers, skipped commands), so it is testable without a terminal, a network, or a command tree. `mcp` must stay in the skip set: it speaks JSON-RPC over stdio.
- **The latest version comes from the Go module proxy**, with the GitHub `releases/latest` redirect as fallback. The GitHub **API** must not be added as a source: its 60-req/hour unauthenticated budget is per IP, so one corporate NAT exhausts it. Version comparison uses `golang.org/x/mod/semver`; `compareProVersions` in `root.go` is not reusable (it truncates to three ints and ignores prerelease ordering).
- **Notify, never self-update.** `detectInstallKind` classifies the install path and prints the upgrade command for that install kind. Homebrew installs get a 24-hour grace period after a release because the tap is bumped afterwards.
- Probe runs in a goroutine with a 2s deadline; result cached in `.update-cache.json` beside the config file (0600, temp-file-then-rename, mirroring `writeVersionCache`) for 24h, or 1h after a failure so an offline machine stops paying the timeout.
- `main.resolveVersion` falls back to `debug.ReadBuildInfo`. Without it, every `go install` build reports `dev` and opts out of the check.

Design rationale is recorded in `docs/solutions/design-patterns/release-update-notifier-2026-07-29.md`. User-facing documentation: [[Configuration & Profiles#Release Update Notice (v1.26.0+)]].

### Output Formatter (`internal/output/`)

The `Formatter` handles eight output formats:

- **Table**: Smart column selection, ANSI colors, status symbols (●/○/◐), relative timestamps, summary header
- **JSON**: Pretty-printed with 2-space indentation
- **CSV**: Standard RFC 4180 output with headers
- **YAML**: 2-space indented via `gopkg.in/yaml.v3`
- **Plain**: Tab-separated values, no headers
- **NDJSON**: one compact object per line, never buffered into an array
- **XML** and **raw**: the Classic API's native shapes; `Print` has no case for either, so both fall through to the table renderer

Table output shows `id` and `name` first, then status-like columns and key identifiers. `--wide` shows all columns.

**Build one formatter, in one place.** `output.New(format, noColor, wide)` sets the format, the color switch and `--wide`, and nothing else; every other setting — `--out-file` (the writer), `--select` and `--compact` (the projector), `--quiet`, `--no-hints` — is applied afterwards to the single instance `PersistentPreRunE` builds and stores as `cliCtx.Output`. A command that constructs its own therefore parses all six global output flags and discards them, with no symptom — `--out-file` exits 0 and leaves the file at 0 bytes while the bytes go to stdout. 27 call sites across 21 command files did this, every one a copy of its neighbour. The sanctioned routes are `printRows` (rows) and `formatterFor` (a command whose own argument names the format, such as `multi` and `pro group-tools export`) in `internal/commands/output_route.go`, plus `writerFor` in `doctor.go` for a bespoke text renderer that takes a writer.

`TestNoFileBuildsItsOwnOutputFormatter` refuses a formatter built outside a small allowlist of enclosing functions and names the reason at each site. It resolves the **import** rather than matching construction syntax, so a file that cannot name `internal/output` cannot trip it in any form. The two live exemptions are the `--yes` preview tables (`bulkPreviewTable`, `deviceActionPreviewTable`), which stay a table whatever `-o` says and must not follow `--out-file` into the data file. If you add one, record why in that map.

### Exit Codes (`internal/exitcode/`)

The `exitcode.Error` type wraps errors with a specific exit code. The `CodeFrom()` function extracts exit codes from error chains using `errors.As`. Codes 0-8 map to specific error categories; `Error` also carries an optional `Hint` (surfaced as the JSON envelope's `hint`) and `Details` (extra keys flattened into the envelope).

`classifyArgsErrors` codes every argument error at cobra's own call site as `Usage` (2), which is what moved four classes off the generic 1: a missing required flag, a flag group with no member set, a flag group with mutually exclusive members set together, and a wrong argument count. `guardStrayPositionals` walks the assembled tree and gives every leaf that documents no placeholder a validator that refuses one — **and it has to run before `classifyArgsErrors` in `NewRootCmd`**, since the guard installs the validator and the classifier wraps only what it finds. Reversing the two leaves 731 of the 736 refusals unwrapped, which nothing about the CLI's behaviour reveals, because each refusal carries its own code anyway.

### Keychain (`internal/keychain/`)

The package uses `go-keyring` for cross-platform keychain access. The `Store` interface has `Get`, `Set`, `Delete` methods. Reference format: `keychain:service/profile/field`.

### Overview Command (`internal/commands/pro_overview.go`)

The `overview` command fetches data from ~39 API endpoints in parallel using a semaphore-bounded goroutine pool and a mutex-protected results map. It covers both the Modern API (`/api/v1/`, `/api/v2/`) and the Classic API (`/JSSResource/`) through dedicated helpers:

- **`fetchPaginatedCount()`**: Modern API paginated endpoints (reads `totalCount` from page 1)
- **`fetchArrayCount()`**: Modern API array endpoints (counts JSON array elements)
- **`fetchClassicCount()`**: Classic API list endpoints (parses wrapper key, e.g., `{"policies": [...]}`)
- **`fetchClassicNestedSize()`**: Classic API nested structures (reads `size` field from inner object)

Table output includes color-coded status indicators (green for healthy states, red for failures/alerts).

### Secret Resolution (`internal/config/`)

`ResolveSecret()` dispatches on prefix:
- `env:VAR` → `os.Getenv(VAR)`
- `file:/path` → `os.ReadFile(path)` + trim whitespace
- `keychain:ref` → keychain lookup via `ParseRef()`
- anything else → rejected with error (plaintext literals are not allowed)

## Jamf Protect Architecture

Jamf Protect commands differ from Jamf Pro commands. They are hand-written (no code generation) and use the Jamf Protect Go SDK (`jamfprotect-go-sdk`) instead of raw HTTP calls.

### SDK-Based Client

Protect commands use `registry.ProtectClient`, an interface backed by the `jamfprotect.Client` from the SDK. The SDK handles GraphQL query construction, token lifecycle (OAuth2 client credentials), and response parsing internally. There is no use of `internal/auth/` or `internal/client/` for Protect operations.

Auth resolution for Protect happens in `resolveProtectClient()` in `root.go`:

1. Protect-specific env vars (`JAMFPROTECT_URL`, `JAMFPROTECT_CLIENT_ID`, `JAMFPROTECT_CLIENT_SECRET`)
2. Config profile (when `product: protect` is set)
3. Generic env vars (`JAMF_URL`, `JAMF_CLIENT_ID`, `JAMF_CLIENT_SECRET`) as fallback

### Resolver Pattern

You reference every Protect resource by name. `protect.NewResolver()` returns a `Resolver` that converts names to internal IDs/UUIDs by listing the resources of a type and matching by name. Each resource type has its own resolve method (e.g., `ResolvePlanID`, `ResolveAnalyticUUID`, `ResolveExceptionSetUUID`).

### Flatten/Export Pattern

Protect commands use two output patterns:

- **`flattenX()`** functions convert SDK response types into clean `map[string]any` for table/CSV/plain output, reducing nested objects to names or counts
- **`xToInput()`** functions convert SDK response types to input types, stripping server-generated fields (IDs, timestamps). Used by `export` commands to produce round-trippable output

The `printProtectResult()` helper dispatches between these: table/CSV/plain formats use the flattened map, while JSON/YAML output uses the full SDK struct.

### Helper Functions (`protect_helpers.go`)

Shared helpers for Protect and Platform commands (originally Protect-only, renamed to generic names):

- `readInput()`: reads JSON/YAML from `--from-file` or stdin
- `unmarshalInput()`: tries JSON first, then YAML
- `printResult()`: table-aware output (flatten for table/CSV/plain, full struct for JSON/YAML)
- `printExport()`: outputs JSON (default) or YAML based on output format
- `confirmDelete()` / `confirmReplace()`: confirmation prompts with `--yes`, `--no-input`, and `--dry-run` support

### Export/Import and Name Resolution

All `export` commands produce files that use **names** for cross-resource references instead of IDs/UUIDs. Exported files stay readable, portable across tenants, and diffable in version control.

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
| `protect_auth.go` | Auth utilities (`auth token`, prints a valid access token) |
| `protect_org.go` | Data forwarding, data retention, downloads, config freeze, connections |
| `protect_alerts.go` | Alerts (list, get, update-status, status-counts) |
| `protect_insights.go` | CIS benchmark insights (list, enable, disable, computers, compliance-score) |
| `protect_audit_logs.go` | Audit logs (list with `--start`/`--end` date range, 7-day max) |
| `protect_permissions.go` | API client RBAC permissions (read/write scopes for current client) |
| `protect_overview.go` | Protect instance overview (parallel API calls) |
| `protect_setup.go` | Interactive setup wizard |
| `protect_helpers.go` | Shared helper functions |

## Jamf Platform API Architecture

Platform commands use the `jamfplatform-go-sdk` (REST-based). Like Protect, the SDK handles its own OAuth2 auth, retry, and pagination. Most Platform commands live under the `pro` namespace (not a separate product) and appear in the "Platform:" help group.

> The Jamf Platform API reached **GA on 2026-09-03**. The gateway base URL is `https://{region}.api.jamfcloud.com` with no `/api` segment, the scope travels in an `X-Environment-Id` / `X-Tenant-Id` header rather than a URL segment, and the pre-GA host is retired. See [[Platform API GA Migration]].

### The `platform` top-level namespace

Three surfaces are wired under a **`platform`** namespace of their own rather than under `pro`, because they are not Jamf Pro surfaces at all: they are scoped at the organization or platform-environment level and name no Jamf Pro tenant:

| File | Surface |
|---|---|
| `internal/commands/platform.go` | Gateway setup (`platform setup`), region table, the retired-host refusal, scope resolution |
| `internal/commands/platform_account.go` | Jamf Account: licensing, partners/distributor, SSO, plus the US-only guard |
| `internal/commands/platform_audit.go` | The platform audit event log (environment scope only) |

Jamf AI Governance (`platform ai-policies`, `platform ai-tools`) is generated into `internal/commands/platform/generated/` and wired under the same namespace. Aliases for it live in a `platformAliases` map in `aliases.go`, groups under `platformGroups` in `groups.go`.

> `platform audit` reads the platform's audit *event log*. It is unrelated to `pro audit`, which runs cross-resource health checks on a Jamf Pro instance (`internal/commands/pro_audit.go`).

User-facing reference: [[Jamf Platform Commands]].

### Jamf Security Cloud: two generators, one namespace

Jamf Security Cloud is served by two different APIs taking **different credentials**, and both live under `security`:

| Half | Generator | Output | Credentials |
|---|---|---|---|
| Radar API (`risk`, `device-lifecycle`, `stream`, `status`, `verification`, `jwks`, `well-known`) | `generator/security/` | `internal/commands/security/generated/` | Per-API Basic-login application pairs (`security setup`) |
| Platform gateway (DNS, ZTNA, content categories, device groups, UEM Connect, enrollment activation profiles) | `generator/platform/` | `internal/commands/platform/generated/` | Platform client credentials + a Security Cloud tenant ID (`platform setup`) |

`security.go` wires both trees (user-facing reference: [[Jamf Security Cloud Commands]]). Because the two halves take different credentials, every command declares which API serves it: in words in its `Short` (which is what shell completion shows) and, for machines, as the `jamf:api` annotation (`radar` / `platform-gateway`), surfaced as `api` in the `commands` catalog. Both come from the generators, so a new resource gets them without a CLI edit.

### SDK-Based Client

Platform commands use `registry.PlatformClient`, an interface backed by the `jamfplatform.Client` from the SDK. The SDK handles OAuth2 token lifecycle internally. `PersistentPreRunE` detects `PlatformOAuth2Provider`, extracts credentials, and passes them to `jamfplatform.NewClient()`. The Platform SDK client coexists with the Pro HTTP client in `CLIContext`, so a single `auth-method: platform` profile enables both.

### Runtime Gating

The CLI always registers Platform commands (they show in `pro --help`), but each one checks `requirePlatformClient(cliCtx)` at the top of `RunE`. When platform auth is not configured, the command errors with setup instructions.

### Name Resolution

`internal/platform/Resolver` maps names to IDs through lazy-cached list calls:
- Blueprints → by name
- Benchmarks → by title
- Baselines → by title
- Device groups → by name
- Devices → serial number auto-detection (UUIDs contain hyphens, serials don't)

### Code Generation for Platform Commands

As of v1.15.0, the pipeline that builds Jamf Pro commands also builds Platform API CRUD and action operations from OpenAPI specs. `make generate` writes them to `internal/commands/platform/generated/`.

Hand-written files own business logic only: `apply` (upsert), `export`, `import-profile`, `clone`, scope management, and any operation that orchestrates multiple API calls.

```
specs/platform/          ──► generator/platform/    ──► internal/commands/platform/generated/
(OpenAPI specs)              template.go                 + registry.go
```

CI enforces `specs/platform/` and `internal/commands/platform/generated/` stay in sync. Run `make sync-platform-specs && make generate` after any spec change.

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
- `requirePlatformClient()`: gate that returns an error when platform auth is not configured
- `printScaffold()`: marshals a struct to indented JSON for `--scaffold`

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

Prestage resources use a `versionLock` integer field for optimistic concurrency control. The generated code handles it for you.

### Detection

`detectVersionLock()` in `parser.go` scans PUT and POST request body schemas at generation time for a `versionLock` property. `opHasVersionLock` (a template function) checks individual operations rather than the resource as a whole, which prevents version lock injection on operations whose request body has no `versionLock` (e.g., `add-history-note`, attachment `delete-multiple`).

### Runtime Behavior

Helper functions in `registry.go`:
- **`fetchVersionLock()`**: GETs the current resource to read `versionLock` values
- **`injectVersionLocks()`**: deep-merges server-side `versionLock` fields into the user's request body
- **`mergeVersionLocks()`**: recursively walks nested objects to inject version locks at all levels (`locationInformation`, `purchasingInformation`, `accountSettings`)
- **`setVersionLockZero()`** / **`zeroVersionLocks()`**: sets all `versionLock` fields to `0` for new resource creation

You never manage `versionLock` values yourself: the CLI fetches, injects, and sends the correct ones.

## Destructive Cooldown (`internal/cooldown/`)

The `cooldown` package enforces a minimum delay between destructive operations, per profile, so runaway automation cannot cascade through destructive commands.

- **Default:** 10 seconds (`defaultCooldown`)
- **State file:** `~/.config/jamf-cli/cooldown.json`, a JSON map of profile name → RFC3339Nano timestamp
- **`Enforce(profileName, noInput, configured)`**: checks elapsed time since last destructive op; sleeps if needed
- **`Record(profileName)`**: saves current time after a successful destructive operation

Bypass rules:
- `noInput=true` → always skips (CI/CD)
- `configured=0` → explicitly disabled for the profile
- Empty profile name → skips (env-var auth, typically CI/CD)

Generated commands call `cooldown.Enforce()` before the confirmation prompt and `cooldown.Record()` after successful execution for any operation marked as destructive.

## Code Generation

The generator produces most of the command tree. **Three directories must never be hand-edited**, because `make generate` overwrites them:

- `internal/commands/pro/generated/`: Jamf Pro modern API + Classic API
- `internal/commands/platform/generated/`: Platform API **and** the gateway-served Jamf Security Cloud commands
- `internal/commands/security/generated/`: the Radar-API Jamf Security Cloud commands

To change generated behaviour, edit the generator template.

### The generator's input is one document, and a resource's identity comes from it

**`specs/` holds one normalised OpenAPI document, `JamfProAPI.yaml`, not 165 carved-up per-resource files.** `AppInstallers.yaml` sits beside it because App Installers lives under `hiddenapi/` in `jamf/jss` and no consolidated `/api/schema/` document carries it, so the gateway's published Pro API spec is the only thing that describes it. Both are loaded through one entry point — `parser.LoadDocuments` → `MergeDocuments` → `ParseMonolith` — which merges them before any resource is derived, so *"how many files was the spec split into"* is not a question the rest of the generator can ask.

Before v1.29.0 a resource's name came from the **filename** its paths had been split into: upstream's jss module names, which appear in no published spec and in no API reference. Four things followed from that filename with nothing stating them — the command name, the endpoint-version family, whether a `-preview` tag reached a command at all, and whether the ingest could delete the file. Two consequences:

- **The ingest was not reproducible.** Wiping `specs/` and re-ingesting the same document gave 132 resources instead of 169, dropped 73 operations and published 18 `-preview` endpoints as commands, at exit 0.
- **Version consolidation keyed on a `-vN` filename suffix**, which is how the CLI came to send `/v3/computers-inventory` while `/v4` was the version the gateway served.

Both are now facts about the paths. Resource identity is the OpenAPI **tag** (which bounds what may be grouped) plus the **URL paths** (which decide the name, the root, and the version family), so every version of an endpoint lands in one resource by construction and `deduplicateVersionedOps` keeps the highest per version-stripped path shape. There is no cross-resource version pass and no filename for one to key on. The current document yields **135 modern Jamf Pro resources and 9 nested sub-resources**; `make generate` prints both.

The naming knobs, all in `generator/parser/`:

| Knob | File | Decides |
|---|---|---|
| `resourceNameOverrides` | `parser.go` | a derived resource name that reads wrongly |
| `groupTag` | `taggroup.go` | which tag names a resource whose root carries two — its own root collection's, then the most frequent |
| `soleBaseTagOf` | `monolithparse.go` | refuses a path whose methods declare different tags, naming the path and both |
| `boundKey` | `taggroup.go` | how an untagged path is bounded (by its own root, not by the empty tag it shares) |
| `subResourceRoots` / `subResourceWriteMethods` | `subresource.go` | what makes a sub-path a nested command of its own |
| `droppedPaths` / `droppedTags` | `pathgroup.go` | a path or tag that must never become a command |

`generator/parser/testdata/dropped-operations.tsv` pins the operations the shipped surface loses to a name collision. A new one fails the build, and a *root* operation losing its name to a sub-path's fails it outright.

163 resources became 135 in v1.29.0 — 38 renamed, 24 merged, 13 split — and every former name resolves with a warning until 2027-03-09, from `deprecatedNames` in `internal/commands/deprecated_names.go`. After that date the build fails until the aliases are deleted, and 60 days ahead of it a weekly scheduled build starts failing instead, so the removal PR gets written rather than discovered. Where an alias cannot cover the change — a split resource, or an operation name derived from a path segment that now sits under a different resource — `movedInvocations` (`internal/commands/moved_invocations.go`) answers at runtime with the new invocation named. User-facing table: [[Pro Command Renames]].

### Nested sub-resources

An independently-writable sub-path is emitted as a `Resource` of its own, held on the parent's `SubResources`, so a generated command can be three tokens deep under `pro` (`pro sso-settings cert get`). The same pass pipeline is re-run against the sub-path as its own root, which is what makes `GET /v2/sso/cert` come out as `get` rather than `list`, and the generator emits one file per sub-resource through the unchanged `resourceTemplate` — so a nested command keeps every flag, scaffold, confirmation and gateway annotation the flat one had. The parent's constructor adds it.

The rule is derived, not a table: a sub-path carrying `PUT`, `PATCH` or `DELETE` **on the sub-path itself** is a separately-writable object; a `POST`-only sub-path is an append or a command submission and stays flat. Nine sub-paths qualify in the committed document, and all 18 GET+POST `/history` pairs are refused by the rule rather than by a `history` special case. A sub-path holding *every* operation in its group does not split, there being no sibling verb for the plain one to be confused with.

Two consumer rules follow, and both matter:

- **Anything keyed on an endpoint must use `Resource.AllOperations()`.** An operation the gateway pass does not see is an operation `checkAPIMatch` cannot refuse.
- **Anything keyed on a resource name must use `Resource.QualifiedName()`** (`sso-settings cert`).

It exists because flattening a sub-path into its parent produced a plain CRUD verb that silently belonged to the sub-path, and because a lone verb collides with nothing, no naming pass reached it: `pro sso-settings delete` sent `DELETE /v2/sso/cert`, and `pro managed-software-updates-plans update` sent `PUT …/plans/feature-toggle` on a resource whose `list`, `get` and `create` are real plan CRUD.

### Generator pipeline

```
specs/JamfProAPI.yaml ─────► generator/parser/   ──► internal/commands/pro/generated/*.go
specs/AppInstallers.yaml       LoadDocuments()        + registry.go (one file per resource
                               MergeDocuments()          and per nested sub-resource)
                               ParseMonolith()
                               Generator.Generate()

specs/classic/resources.yaml ► generator/classic/ ──► internal/commands/pro/generated/classic_*.go
specs/classic/schemas.json ──►  ParseManifest()        + classic_registry.go
                                AttachSchemas()        (schemas.json supplies --scaffold, --set
                                                        and the required/enum help)

specs/platform/*.json ─────► generator/platform/  ──► internal/commands/platform/generated/*.go
                                                        + registry.go

specs/security/*.json ─────► generator/security/  ──► internal/commands/security/generated/*.go
                               (op map lives in         + registry.go
                                generator/parser/security.go)

specs/gateway/coverage.json ► generator/gateway/  ──► internal/gateway/coverage_gen.go
                                                        (+ the jamf:gateway annotations
                                                         stamped onto Pro/Classic commands)

Entrypoint: generator/main.go (runs every generator)
```

Templates are Go `const` strings embedded in the generator source, NOT separate `.tmpl` files:

| Template | File | Generates |
|----------|------|-----------|
| `resourceTemplate` | `generator/parser/generator.go` | Per-resource command file (modern Pro API) |
| `registryTemplate` | `generator/parser/generator.go` | `registry.go` (wires all modern commands) |
| `classicResourceTemplate` | `generator/classic/generator.go` | Per-resource command file (Classic API) |
| `classicRegistryTemplate` | `generator/classic/generator.go` | `classic_registry.go` (wires all classic commands) |
| `resourceTemplate` | `generator/platform/template.go` | Per-resource Platform / gateway-served Security Cloud command file |
| `resourceTemplate` | `generator/security/template.go` | Per-resource Radar-API Security Cloud command file |

### Platform specs come from the SDK, not from a spec drop you assemble

`specs/platform/` is copied from **`jamfplatform-go-sdk`'s published `api/` directory**, which is the only place those specs are normalised and wire-verified against a live tenant. Any other source drifts, and the SDK is always updated before this repo ingests, so its `main` is the source of truth, rather than whatever a local clone last pulled.

```bash
make sync-platform-specs-from-sdk                              # the SDK's main (default)
make sync-platform-specs-from-sdk JAMFPLATFORM_SDK_REF=v0.20.1 # a tag or full SHA
make sync-platform-specs-from-sdk JAMFPLATFORM_SDK_PATH=/path/to/jamfplatform-go-sdk
```

The remote fetch (`scripts/fetch-sdk-specs.sh`) is the default; a local checkout stays supported for the cases the repository cannot serve: an unpublished branch, a worktree pinned to one revision, an offline machine. Both routes end in the same files in `specs/.platform-source/` plus one recorded SDK revision, so only the fetch differs. `PLATFORM_SDK_SPECS` in the Makefile is the authoritative list of which files are copied; adding a platform resource means adding its spec to that list. `make verify-platform-specs` is the CI guard that `specs/platform/` and `internal/commands/platform/generated/` have not drifted apart.

A stale spec copy breaks commands without reporting anything. One left `pro rules list` sending `baselineId` after the API renamed the parameter to `baseline-id`; the server ignored the unknown key and answered **0 rules for every baseline**, with a required flag and no error.

### Gateway coverage is a committed manifest

`specs/gateway/coverage.json` records which Jamf Pro and Classic endpoints the Jamf Platform gateway **publishes**, plus the capability scope each one requires. It is derived from the same SDK source (the SDK's published `pro_api.json` and `classic_api_resource_documentation.json`) and is committed, because CI has no SDK checkout and the manifest itself is the contract.

`generator/gateway` reads it, stamps a `jamf:gateway` annotation (plus `-basis`, `-detail`, `-privileges`) onto every Pro and Classic command, and emits the runtime table `internal/gateway/coverage_gen.go`. Those are what drive the pre-flight refusal (exit 8), the `--help` caveat, the response-side note in `internal/client`, and the `gateway*` fields in the `commands` catalog.

```bash
make sync-gateway-coverage-from-sdk   # re-derive the manifest + Classic body schemas alone
make verify-gateway-coverage          # CI guard: manifest and table are current
make verify-classic-schemas           # CI guard: specs/classic/schemas.json matches the SDK
```

Both coverage specs are deliberately kept out of `PLATFORM_SDK_SPECS`: they describe Jamf Pro APIs this repo already generates from `specs/*.yaml`, so handing them to the platform generator would emit a second set of Pro commands built from gateway paths.

See `generator/README.md` in the repo for the full template function reference, key types, and testing workflow.

The generated commands include:
- One file per resource, plus one per nested sub-resource
- Proper HTTP methods and paths
- Query parameter flags (pagination, sort)
- Auto-pagination support (`--all` flag)
- Request body reading from stdin
- `--scaffold` flag on create/update commands (generates JSON template from schema, skipping read-only fields, using example values where available)
- `Example:` help text for each operation showing common usage patterns (e.g., `--field`, `--scaffold`, `-o yaml`, `jq` piping)

**Singleton detection:** The generator treats a resource with no `{id}` in any path and a non-paginated GET + PUT on the same path as a singleton (a settings-style object). Singletons get a `get` command instead of `list`, use a singular CLI name (no plural suffix), and skip `apply`/`--name` lookup. Examples: `cache-settings`, `client-check-in`, `re-enrollment`, and the nested `self-service settings`. `readOnlySingletonPaths` (`generator/parser/parser.go`) marks a GET-only, no-`{id}` path as one, which is how `pro app-installers get` — the feature probe the rest of that surface depends on — gets `get` rather than `list`.

**Multi-family splitting:** where one tag covers several independent CRUD families under the same parent path — `/v1/self-service/branding/macos` and `/v1/self-service/branding/ios`, each with their own `/{id}` paths — the grouping emits one resource per family: `self-service-branding-macos` and `self-service-branding-ios`. The families are read off the paths, so this is not a property of any file; `splitByPathFamilies` is the pass.

### Where to make changes

| I want to... | Edit this file |
|---|---|
| Change behavior of all modern API commands | `generator/parser/generator.go` (`resourceTemplate`) |
| Change behavior of all classic API commands | `generator/classic/generator.go` (`classicResourceTemplate`) |
| Change how OpenAPI specs are parsed | `generator/parser/parser.go`; the load path is `generator/parser/monolithparse.go` (`LoadDocuments`, `MergeDocuments`, `ParseMonolith`) |
| Rename a derived resource | `generator/parser/parser.go` → `resourceNameOverrides` |
| Change which tag names a resource whose root carries two | `generator/parser/taggroup.go` → `groupTag()` |
| Change what makes a sub-path a nested command of its own | `generator/parser/subresource.go` → `subResourceWriteMethods` / `subResourceRoots()` |
| Refuse to ingest a path or a tag at all | `generator/parser/pathgroup.go` → `droppedPaths` / `droppedTags` |
| Record, or refuse, an operation the shipped surface loses to a name collision | `generator/parser/testdata/dropped-operations.tsv` |
| Change singleton detection logic | `generator/parser/parser.go` → `detectSingleton()`, or `readOnlySingletonPaths` for a GET-only one |
| Change multi-family splitting | `generator/parser/parser.go` → `splitByPathFamilies()` |
| Point a retired `pro` invocation at where the operation went | `internal/commands/moved_invocations.go`; resource aliases are `internal/commands/deprecated_names.go` |
| Change how classic YAML manifest is parsed | `generator/classic/parser.go` |
| Add a new resource to the classic API | `specs/classic/resources.yaml` |
| Change behavior of all generated Platform / gateway-served Security Cloud commands | `generator/platform/template.go` (`resourceTemplate`) |
| Change behavior of all generated Radar-API Security Cloud commands | `generator/security/template.go` (`resourceTemplate`) |
| Change Platform spec parsing (service namespace, tag grouping, path normalisation) | `generator/parser/platform.go` |
| Change which operations a Security Cloud spec maps to | `generator/parser/security.go` (`securityOpsByFile`) |
| Change how a gateway refusal or note is worded | `internal/gateway/note.go`; the `--help` caveat is in `internal/commands/gateway_coverage.go` |
| Change what a 403 says a permission is *called* | `internal/privileges/catalogue.go` (rendering in `privileges.go`) |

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

- **A consolidated document** (`make sync-spec`, the route to use): accepts a single OpenAPI document — the `/api/schema/` endpoint on any Jamf Pro instance, or any local or URL-hosted bundle. `monolith.Normalise` writes it to `specs/JamfProAPI.yaml` as one normalised document, `ExtractSubtree` derives `specs/AppInstallers.yaml` from the SDK's `pro_api.json` (`AppInstallerSubtree` / `AppInstallerSpecs` in `generator/monolith/overrides.go`), and `PruneStaleSpecs` removes anything a previous per-resource split left behind. The normalisation is deterministic, so re-ingesting the same document is a no-op; a document with no paths is refused rather than emptying the command tree.
- **Per-resource specs** (`make sync-specs`): copies `**/swagger_docs/uapi/*.yaml` from a `jamf/jss` checkout. **This route has not been updated for the one-document layout and will not work as written** — it starts with `rm -f specs/*.yaml`, which deletes the normalised document and `AppInstallers.yaml` and replaces them with 165 per-file specs, and its `DeviceExtensionAttribute.yaml` rename is there "so the parser derives the correct resource name from the filename", a mechanism that no longer exists. Use `make sync-spec`.

`TagFilenameOverrides`, `DroppedTags`, `PreservedSpecs` and `monolith.Split` are gone with the split layout; what replaced each of them is in the naming-knob table above.

The current Jamf Pro spec version is tracked in `specs/.spec-version` (the Makefile bakes it into the binary), and both sync targets require `JAMF_PRO_VERSION` so it stays in step.

### Classic API generator

The Classic API (`/JSSResource/`) uses a separate manifest-driven generator since there are no OpenAPI specs for these endpoints.

```
specs/classic/resources.yaml → generator/classic/ → internal/commands/pro/generated/classic_*.go
```

The manifest (`specs/classic/resources.yaml`) defines each resource with:
- **`path`**: the JSSResource endpoint path
- **`cli_name`**: the CLI command name (e.g., `classic-policies`)
- **`operations`**: which CRUD operations to generate. Omitting this field uses the defaults (`list`, `get`, `create`, `update`, `delete`). Setting `operations: []` explicitly generates no CRUD commands (useful for resources with only extra lookups).
- **`id_path`**: overrides the URL path segment between the resource base path and the numeric ID (default: `"id"`). Used for resources where the API uses a different path structure (e.g., `accounts/groupid/{id}` instead of `accounts/id/{id}`).
- **`lookups`**: extra lookup paths (e.g., `--name` resolution via `/name/{name}`)
- **`wrapper_key`**: the JSON envelope key for list responses (e.g., `{"policies": [...]}`)

The Classic generator produces commands under the `classic-` prefix and handles the Classic API's JSON envelope format (response unwrapping). `root.go` registers them via `RegisterClassicCommands()`.

The client's path normalization skips the `/api` prefix for paths starting with `/JSSResource/`.

Since **v1.26.0** the classic registry template also owns the configuration-profile `<payloads>` wire format: `normalizeClassicProfilePayloadsForSend` is the final body transform on create/update/apply for the two profile resources, and `verifyClassicProfileStored` re-reads the stored payload afterwards and warns on any value the server changed. The behaviour and the server model behind it (Jamf PI-827, wire-verified per payload type) are recorded in `docs/solutions/conventions/classic-profile-payload-ampersand-escaping-2026-07-30.md`. Read that before touching the escaping, and it must **not** extend to AppConfig fields, which are spec-compliant. User-facing detail: [[Jamf Pro Commands#Payload wire handling (v1.26.0+)]].

Endpoints whose shape the manifest can't express are hand-written instead. For example, `computerapplicationusage` carries a date range in its URL path, so `classic-computer-app-usage` lives in `internal/commands/pro_classic_app_usage.go` (v1.25.0+) with a comment in `resources.yaml` marking why it is absent from the manifest.

## Make Targets

### Build, test, format

| Target | Description |
|--------|-------------|
| `make build` | Build binary to `bin/jamf-cli` |
| `make install` | Install to `$GOPATH/bin` |
| `make dev` | Build, then run `bin/jamf-cli` with no arguments |
| `make test` | Run all tests with verbose output |
| `make test-cover` | Run tests with coverage report |
| `make lint` | Run `golangci-lint` (skips generated code via `.golangci.yml`) |
| `make lint-dead` | Dead-code scan (`scripts/lint-dead-code`) |
| `make fmt` | `go fmt` + `gofumpt`, **skipping the generated trees** (see the toolchain note below) |
| `make deps` | Tidy and download Go modules |
| `make clean` | Remove build artifacts |
| `make release-check` | Pre-release verification: `test` + `smoke` |

### Generate and verify

| Target | Description |
|--------|-------------|
| `make generate` | Regenerate every command tree from the specs, manifests and coverage manifest |
| `make verify-generated` | Regenerate from scratch and verify no diff (the same check CI runs) |
| `make verify-platform-specs` | `specs/platform/` and `internal/commands/platform/generated/` are in sync |
| `make verify-security-specs` | Same, for the Radar-API Security Cloud specs |
| `make verify-gateway-coverage` | The gateway coverage manifest and runtime table are current |
| `make verify-classic-schemas` | `specs/classic/schemas.json` matches the SDK's Classic spec |
| `make verify-site` | The GitHub Pages site supports every product namespace |
| `make verify-site-output` | The generated `commands.json` is well-formed |

### Sync specs

| Target | Description |
|--------|-------------|
| `make sync-specs JAMF_SERVER_PATH=… JAMF_PRO_VERSION=…` | Per-resource Jamf Pro specs from a `jamf/jss` checkout, then regenerate |
| `make sync-spec JAMF_MONOLITH_SPEC=… JAMF_PRO_VERSION=…` | Split a consolidated `/api/schema/` monolith into `specs/`, then regenerate |
| `make sync-platform-specs-from-sdk` | Fetch the SDK's `api/` specs (its `main` by default) and regenerate; also refreshes gateway coverage |
| `make sync-platform-specs` | Copy from an existing `specs/.platform-source/` drop and regenerate |
| `make sync-gateway-coverage-from-sdk` | Re-derive `specs/gateway/coverage.json` + Classic body schemas alone |
| `make sync-gateway-coverage` | Same, from an existing drop |
| `make sync-security-specs` | Copy a Radar-API spec drop into the committed `specs/security/` |
| `make sync-permissions-map` | Refresh the committed copy of the Jamf Pro permissions map (drives the 403 picker names) |

### Smoke tests and the site

| Target | Description |
|--------|-------------|
| `make smoke` | Run the read-only GET sweep against a live tenant (`-run TestSmoke_Tier`) |
| `make smoke-seed` | Create the objects the smoke sweep needs. **Writes to the tenant**, so it is explicit |
| `make smoke-cleanup` | Remove seeded objects |
| `make site` | Build the binary, generate `commands.json`, serve the GitHub Pages site at `:8080` |
| `make audit-coverage` | Simulate the gateway's audit-rule matcher against the deployed rules (`scripts/audit-coverage.py`) |

## Building from Source: Go 1.27

`go.mod` declares `go 1.27.0`. The default `GOTOOLCHAIN=auto` fetches it automatically, so a normal `go build` or `go install` works; a **pinned older toolchain fails**. Binary releases are unaffected: this concerns building from source.

The toolchain is pinned in three places on purpose:

1. `go.mod`, at `go 1.27.0`
2. CI, via `actions/setup-go` with `go-version-file: go.mod`
3. `make generate` and `make fmt`, which both export `GOTOOLCHAIN=$(GO_PINNED_TOOLCHAIN)`, derived from that same `go.mod` line

`GOTOOLCHAIN=auto` treats `go.mod`'s version as a **minimum**, so Go picks up a newer local toolchain silently, and gofmt's alignment rules move between releases. Go 1.26 breaks a map literal's alignment group at a long key where 1.27 keeps one group, so a tree regenerated on one differs from the same tree on the other in a handful of files, and `make verify-generated` failed in CI on a pure-whitespace diff in a file nobody had touched.

Two consequences: `make fmt` deliberately **skips the generated trees** (`FMT_GO` excludes them), because gofumpt's stricter style disagrees with the plain `go fmt` the generator runs and the two rewrote each other in turn; and the repo was moved wholesale to 1.27.0 rather than left straddling two releases.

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

Two pipelines. Pick whichever source is available.

**A. Monorepo checkout (per-resource specs):**

1. `make sync-specs JAMF_SERVER_PATH=/path/to/jamf-pro-server JAMF_PRO_VERSION=11.31.0`
2. Review: `git diff --stat -- internal/commands/pro/generated/`
3. Run: `make test`

**B. Consolidated `/api/schema/` monolith (v1.14.0+):**

1. Fetch the monolith (needs auth):
   `curl -H "Authorization: Bearer $JAMF_TOKEN" https://<instance>/api/schema/ -o monolith.json`
2. `make sync-spec JAMF_MONOLITH_SPEC=./monolith.json JAMF_PRO_VERSION=11.31.0`
3. Review: `git diff --stat -- specs/ internal/commands/pro/generated/`
4. Run: `make test`

`JAMF_PRO_VERSION` is required by both routes. It is written to `specs/.spec-version`, which the Makefile bakes into the binary.

After either ingest, any **new tag** will surface as a new resource command and trip `TestApplyProGroups_AllCommandsGrouped`. Wire the command into the correct `proGroupMap` entry in `internal/commands/groups.go`.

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

### Adding a new Jamf Security Cloud command

Both halves are generator-owned; there is exactly one hand-written command (`security setup`).

**Radar API**: the known operations are hand-mapped, so a genuinely new endpoint needs an entry as well as a spec:

1. Drop/update the spec in `specs/.security-source/`, then `make sync-security-specs`
2. Add an entry to `securityOpsByFile` in `generator/parser/security.go` (and to `SecurityScopeForFile` if it is a new spec file)
3. `make generate && make test`
4. Wire the new resource's `New<Resource>Cmd` into `security.go` and add it to `securityGroupMap` in `groups.go`

**Gateway-served**: publish the spec from `jamfplatform-go-sdk`'s `api/`, drop it in `specs/.platform-source/`, `make sync-platform-specs`, then wire the constructor in `security.go`.

### Adding a Platform API endpoint or business operation

CRUD and actions are the generator's; hand-written files own business logic only (upsert, portable export, profile conversion, clone, anything orchestrating several calls).

1. **A single HTTP call:** drop/update the spec, `make sync-platform-specs && make generate`. Do not hand-write it.
2. **A business operation:** hand-write it in the relevant `pro_<resource>.go`, but take the CRUD primitives from `internal/commands/platform/generated/`.
3. Wire generated subcommands under a hand-written parent by iterating `Commands()` on the generated constructor and skipping any the hand-written version replaces.

### Adding API resource coverage

1. Add/update the OpenAPI spec in `specs/`
2. Run `make generate`
3. Verify the generated commands with `jamf-cli commands -o table --wide`
