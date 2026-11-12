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
│   ├── client/               # Jamf Pro HTTP client: retry, gateway path rewriting, 403 hints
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
│   ├── privileges/           # Capability slug -> Jamf Account section + permission name
│   ├── profileconvert/       # Mobileconfig/plist -> DDM conversion
│   ├── progress/             # Pagination progress reporting
│   ├── protect/              # Protect helpers (Resolver, PrintOne, PrintList)
│   ├── registry/             # Shared interfaces (CLIContext, HTTPClient, ProtectClient, PlatformClient, SchoolClient)
│   ├── resolve/              # Device name-to-ID resolution (shared by device actions + flush)
│   ├── school/               # School helpers (Resolver: name-to-ID/UUID mapping)
│   ├── scope/                # Classic API scope XML types
│   ├── security/             # Security Cloud client: three independent scoped-credential token caches
│   ├── spinner/              # Terminal spinner animation
│   └── xmlconv/              # XML <-> map conversion
├── generator/                # Code generators (see generator/README.md)
│   ├── parser/               # Modern Pro API generator (OpenAPI -> commands); also parses Security Cloud specs
│   ├── classic/              # Classic API generator (manifest-driven)
│   ├── classicschema/        # Derives specs/classic/schemas.json (Classic request-body shapes)
│   ├── gateway/              # Derives specs/gateway/coverage.json and the runtime coverage table
│   ├── monolith/             # Consolidated-OpenAPI splitter and subtree extractor
│   ├── platform/             # Platform API + gateway-served Security Cloud generator
│   ├── security/             # Radar-API Security Cloud generator
│   └── site/                 # Site data generator (introspects the binary -> commands.json)
├── specs/                    # OpenAPI specs and manifests
│   ├── JamfProAPI.yaml       # the whole modern Jamf Pro API, one normalised document
│   ├── AppInstallers.yaml    # /v1/app-installers, derived from the gateway's pro_api.json
│   ├── classic/              # Classic resource manifest (resources.yaml) + schemas.json
│   ├── gateway/              # coverage.json: which Pro/Classic endpoints the gateway publishes
│   ├── platform/             # Platform + Security Cloud gateway specs (from jamfplatform-go-sdk)
│   └── security/             # Radar-API Security Cloud specs
├── .golangci.yml             # Linter config (excludes generated code, enables gofumpt)
├── docs/                     # Guides, solution postmortems, and the GitHub Pages site (docs/site/)
├── skills/                   # Claude Code skills plugin
├── scripts/                  # Utility scripts (spec fetching, audit-coverage simulation)
└── Makefile                  # Build, test, lint, generate, sync, verify targets
```

The repo's own `CLAUDE.md` carries the long-form reasoning behind most rules on this page, and `docs/solutions/` holds the postmortems. Grep `docs/solutions/` for a matching `module:` or `tags:` frontmatter before starting work in a package.

## Architecture Overview

### Auth Providers (`internal/auth/`)

Three providers implement the `auth.Provider` interface:

- **`OAuth2Provider`**: client credentials against the Jamf Pro instance (`POST /api/oauth/token`). Tokens cache to disk (`~/Library/Caches/jamf-cli/token-<hash>` on macOS, `~/.cache/jamf-cli/` on Linux) and survive across invocations until expiry. Session-affinity cookies (`APBALANCEID` on Jamf Cloud) persist alongside the token, keeping repeated calls on the same load balancer node. Both caches key on a SHA-256 hash of the URL plus client ID; `pro setup --rotate-credentials` clears them. Thread-safe.
- **`PlatformOAuth2Provider`**: client credentials against the Jamf Platform gateway (`https://{region}.api.jamfcloud.com/auth/token`, at the root on the GA host and the retired one alike). Shares the disk token and cookie caches with `OAuth2Provider`. It carries an `auth.Scope` at **one of three levels**: organization (no ID, resolved from the access token), platform environment (`--environment-id` / `JAMF_ENVIRONMENT_ID`) or the legacy tenant (`--tenant-id` / `JAMF_TENANT_ID`). An integration is created at one level in Jamf Account and its credential works with that level alone, so the three exclude each other.

  The scope travels in a **header**. `setScopeHeader` (`internal/client/client.go`) stamps `X-Environment-Id` or `X-Tenant-Id` on the request and on the multipart-upload path, and stamps nothing for organization scope. `rewritePathForGateway` in the same file maps instance paths onto their gateway namespace (`/JSSResource/x` to `/proclassic/x`, `/api/v1/x` to `/pro/v1/x`), with **no `/api` prefix** and **no `/tenant/{id}` segment**; GA dropped both and the pre-GA forms 404. While this provider is active, `PersistentPreRunE` also constructs a `jamfplatform.NewClient()` SDK client for the Platform API commands.

  Two selectors reach this provider: a profile's `auth-method: platform` key, and the gateway **host alone** (`isPlatformGatewayURL`, matching the `.api.jamfcloud.com` suffix). The second is what makes organization scope reachable from `JAMF_URL` + `JAMF_CLIENT_ID` + `JAMF_CLIENT_SECRET` in CI, where there is no ID to key off. `newPlatformSDKClient` refuses a profile still naming the retired `{region}.apigw.jamf.com`, so every caller meets the same guard.
- **`TokenProvider`**: wraps a static bearer token. No refresh, no caching.

Two optional interfaces, both implemented by `OAuth2Provider` and `PlatformOAuth2Provider`:

- **`Refresher`**: `Refresh(ctx) (string, error)` clears cached state in memory and on disk, then exchanges credentials for a new token. Used by `auth token --refresh`.
- **`Expirer`**: `ExpiresAt() time.Time` returns the current token's expiry. Used by `auth token` for the `expires_at` field.

`root.go`'s `PersistentPreRunE` picks the provider from whichever credentials resolve, preferring Platform OAuth2, then OAuth2, then Token. The `pro setup` wizard exchanges admin credentials for a temporary bearer token to bootstrap OAuth2 client credentials, and stores no admin password. The `platform setup` wizard validates credentials against the gateway and stores them in the keychain.

### HTTP Client (`internal/client/`)

`Client` wraps `http.Client` with:

- **Authentication**: injects `Authorization: Bearer <token>` from the active provider
- **Retry**: 3 retries with exponential backoff (1s, 2s, 4s). Respects `Retry-After` on a 429, capped at 60 seconds (`client.RateLimitWaitMax`, v1.35.0). Protect and School clients come from one constructor, `newSDKRetryClient`, whose `sdkRetryPolicy` follows the same rule: a write that reached the server is not re-sent.
- **User-Agent (v1.37.0)**: every request to every product sends `jamf-cli/<version> (+https://github.com/Jamf-Concepts/jamf-cli)`, built in `internal/useragent`. The Jamf Pro client used to send `jamf-cli/1.0` for every release and its token exchanges sent Go's default, so a server log could not name the build. A `go install` build drops the leading `v` from the module version.
- **Gateway pacing (v1.34.0)**: requests on a gateway profile pace themselves in `internal/client/ratelimit.go`, copied from the Platform SDK. The gateway limits per client ID and answers an exhausted budget with a 429 that carries **no** `Retry-After`; its only timing signal is `x-ratelimit-reset`. The client spreads the budget the headers say is left across the time to reset, never waits more than 60 seconds on a header, and on a 429 holds every goroutine until the window ends. A ceiling read from `x-ratelimit-limit` sits on top, because the budget gate alone let a 60-worker burst put 149 requests into one second. Until a response has carried the headers it does nothing, so an instance profile is unaffected.
- **Error mapping**: HTTP 401 to exit 3, 403 to exit 5, 404 to exit 4, 429 to exit 6
- **Verbose logging**: `-->` / `<--` lines on **stderr** under `--verbose`. Count flag: `-v` request/response lines, `-vv` adds headers (traced from the wire since v1.33.0), `-vvv` adds bodies (v1.14.0+). Protect, School and Security Cloud log under it too since v1.33.0, through the shared `verboseTransport`
- **Path normalization**: prepends `/api` to OpenAPI paths that lack it

### Client Middleware Chain (`root.go`)

`root.go` wraps the HTTP client in middleware layers:

```
cliClient (real HTTP) → dryRunClient (intercepts writes) → spinnerClient (shows animation)
```

- **`cliOutput`**: wraps `output.Formatter` with `--field` extraction. Under `--field`, `PrintRaw` parses JSON and extracts the named field from each object, one value per line. Otherwise it delegates to the standard formatter.
- **`dryRunClient`**: active under `--dry-run`. GET and HEAD pass through; POST, PUT, PATCH and DELETE print `[dry-run]` to stderr and return `{}`. Protect and School clients are guarded by `sendTracker` in `internal/commands/sdk_retry_client.go` (v1.35.0), which answers a write with the 412 `DRY_RUN` response; Pro uploads bypass `dryRunClient`, so the multipart branch and `dryRunUploader` guard them.
- **`spinnerClient`**: active when neither `--quiet` nor `--verbose` is set. Braille spinner on stderr during requests.

### Release Update Notifier (`internal/commands/update_check.go`, v1.26.0+)

`PersistentPreRunE` starts the probe before the auth-skip return, so auth-free commands are covered, and `PersistentPostRunE` prints the result on the success path alone, which keeps it clear of the command's own output. Constraints to respect when adding another background probe:

- **The suppression policy lives in `updateCheckGate`** as plain data: version shape, three opt-outs, `--quiet`, `--no-hints`, a TTY on *both* stdout and stderr, CI markers, skipped commands. Keep `mcp` in the skip set: it speaks JSON-RPC over stdio.
- **The latest version comes from the Go module proxy**, with the GitHub `releases/latest` redirect as fallback. Do not add the GitHub **API** as a source: its 60-requests-per-hour unauthenticated budget is per IP, so one corporate NAT exhausts it. Comparison uses `golang.org/x/mod/semver`; `compareProVersions` in `root.go` truncates to three ints and ignores prerelease ordering.
- **Notify, never self-update.** `detectInstallKind` prints the upgrade command for the install path it finds. Homebrew installs get a 24-hour grace period after a release, the tap being bumped afterwards.
- The probe runs in a goroutine with a 2s deadline, caching to `.update-cache.json` beside the config file (0600, temp-file-then-rename) for 24h, or 1h after a failure.
- `main.resolveVersion` falls back to `debug.ReadBuildInfo`. Without it every `go install` build reports `dev` and opts out.

Rationale: `docs/solutions/design-patterns/release-update-notifier-2026-07-29.md`. User-facing: [[Configuration & Profiles#Release Update Notice (v1.26.0+)]].

### Output Formatter (`internal/output/`)

`Formatter` handles eight output formats:

- **Table**: smart column selection, ANSI colors, status symbols (●/○/◐), relative timestamps, summary header
- **JSON**: pretty-printed, 2-space indent
- **CSV**: RFC 4180 with headers
- **YAML**: 2-space indent via `gopkg.in/yaml.v3`
- **Plain**: tab-separated, no headers
- **NDJSON**: one compact object per line, never buffered into an array
- **XML** and **raw**: the Classic API's native shapes. `Print` has no case for either, so both fall through to the table renderer.

Table output shows `id` and `name` first, then status-like columns and key identifiers. `--wide` shows all columns.

**Build one formatter, in one place.** `output.New(format, noColor, wide)` sets three things: the format, the color switch and `--wide`. The other five, `--out-file` (the writer), `--select` and `--compact` (the projector), `--quiet` and `--no-hints`, are applied afterwards to the single instance `PersistentPreRunE` stores as `cliCtx.Output`. A command building its own therefore parses all six global output flags and discards them, and the failure shows nothing: `--out-file` exits 0 and leaves the file at 0 bytes while the bytes go to stdout. Three sanctioned routes:

| Route | File | For |
|---|---|---|
| `printRows` | `internal/commands/output_route.go` | rows |
| `formatterFor` | `internal/commands/output_route.go` | a command whose own argument names the format (`multi`, `pro group-tools export`) |
| `writerFor` | `internal/commands/doctor.go` | a bespoke text renderer that takes a writer |

`TestNoFileBuildsItsOwnOutputFormatter` fails on a formatter built outside a small allowlist of enclosing functions. It resolves the **import**, so a file that cannot name `internal/output` cannot trip it. Two exemptions are live: the `--yes` preview tables (`bulkPreviewTable`, `deviceActionPreviewTable`) stay a table whatever `-o` says and must not follow `--out-file` into the data file. Record the reason in that map when adding one.

### Exit Codes (`internal/exitcode/`)

`exitcode.Error` wraps an error with a specific exit code, and `CodeFrom()` extracts one from an error chain using `errors.As`. Codes 0 to 8 map to error categories; `Error` also carries an optional `Hint` (the JSON envelope's `hint`) and `Details` (extra keys flattened into the envelope).

`classifyArgsErrors` codes every argument error at cobra's own call site as `Usage` (2), which moved four classes off the generic 1: a missing required flag, a flag group with no member set, a flag group with mutually exclusive members set together, and a wrong argument count. `guardStrayPositionals` walks the assembled tree and gives every leaf that documents no placeholder a validator refusing one. **It has to run before `classifyArgsErrors` in `NewRootCmd`**: the guard installs the validator, and the classifier wraps only what it finds.

### Keychain (`internal/keychain/`)

The `Store` interface has `Get`, `Set` and `Delete`. Reference format: `keychain:service/profile/field`. Linux and Windows use `go-keyring` (`zalandoStore`). **On macOS since v1.34.0 an item is written in-process through Security.framework, never through `/usr/bin/security`**, so its access rule trusts the signed jamf-cli binary instead of Apple's tool.

- `securityFramework` (`security_darwin.go`) calls the framework through **purego, not cgo**. The release pipeline builds with `CGO_ENABLED=0` and cross-compiles amd64 on an arm64 runner, and cgo would break both.
- Each new item carries the description `jamf-cli credential`. That marker tells an in-process item from a legacy one **without decrypting anything**, so the check never shows a prompt.
- `migratingStore` (`migrate.go`) re-creates a legacy `jamf-cli`-service item the first time it is read. It reads and deletes the legacy item through `/usr/bin/security`, the program that item trusts, and then adds it in-process. Migration, `Set` and `Delete` run under `lockItem`, an in-process mutex plus an `flock` on `<user cache dir>/jamf-cli/keychain.lock`. If the add fails, the legacy item is restored and a warning prints. A kill between the delete and the add loses the item, because `SecItemAdd` refuses a second item while the legacy one exists.
- An item under any other service name is the user's own and is never rewritten.

See [[Secrets & Keychain#Keychain items trust jamf-cli]] for what this means for users.

### Overview Command (`internal/commands/pro_overview.go`)

`overview` fetches data from ~39 API endpoints in parallel through a semaphore-bounded goroutine pool and a mutex-protected results map. It covers the Modern API (`/api/v1/`, `/api/v2/`) and the Classic API (`/JSSResource/`) through four helpers:

- **`fetchPaginatedCount()`**: Modern API paginated endpoints (reads `totalCount` from page 1)
- **`fetchArrayCount()`**: Modern API array endpoints (counts JSON array elements)
- **`fetchClassicCount()`**: Classic API list endpoints (parses the wrapper key, `{"policies": [...]}`)
- **`fetchClassicNestedSize()`**: Classic API nested structures (reads `size` from the inner object)

Table output carries color-coded status indicators, green for healthy states and red for failures or alerts.

### Secret Resolution (`internal/config/`)

`ResolveSecret()` dispatches on prefix:
- `env:VAR` to `os.Getenv(VAR)`
- `file:/path` to `os.ReadFile(path)` plus a whitespace trim
- `keychain:ref` to a keychain lookup via `ParseRef()`
- anything else is rejected with an error (plaintext literals are disallowed)

## Jamf Protect Architecture

Protect commands are hand-written and drive the Jamf Protect Go SDK (`jamfprotect-go-sdk`).

### SDK-Based Client

Protect commands use `registry.ProtectClient`, an interface backed by the SDK's `jamfprotect.Client`. The SDK handles GraphQL query construction, OAuth2 token lifecycle and response parsing. Protect operations touch neither `internal/auth/` nor `internal/client/`.

`resolveProtectClient()` in `root.go` resolves auth in this order:

1. Protect-specific env vars (`JAMFPROTECT_URL`, `JAMFPROTECT_CLIENT_ID`, `JAMFPROTECT_CLIENT_SECRET`)
2. Config profile (when `product: protect` is set)
3. Generic env vars (`JAMF_URL`, `JAMF_CLIENT_ID`, `JAMF_CLIENT_SECRET`) as fallback

### Resolver Pattern

You reference every Protect resource by name. `protect.NewResolver()` returns a `Resolver` that converts names to internal IDs and UUIDs by listing the resources of a type and matching on name. Each resource type has its own method (`ResolvePlanID`, `ResolveAnalyticUUID`, `ResolveExceptionSetUUID`).

### Flatten/Export Pattern

Protect commands use two output patterns:

- **`flattenX()`** converts an SDK response type into a `map[string]any` for table, CSV and plain output, reducing nested objects to names or counts
- **`xToInput()`** converts an SDK response type to an input type, stripping server-generated fields (IDs, timestamps). `export` commands use it to produce round-trippable output.

`printProtectResult()` dispatches between them: table, CSV and plain use the flattened map, JSON and YAML use the full SDK struct.

### Helper Functions (`protect_helpers.go`)

Shared by Protect and Platform commands:

- `readInput()`: reads JSON or YAML from `--from-file` or stdin
- `unmarshalInput()`: tries JSON first, then YAML
- `printResult()`: table-aware output (flatten for table/CSV/plain, full struct for JSON/YAML)
- `printExport()`: JSON by default, YAML on request
- `confirmDelete()` / `confirmReplace()`: confirmation prompts honouring `--yes`, `--no-input` and `--dry-run`

### Export/Import and Name Resolution

Every `export` command writes cross-resource references as **names**, which keeps exported files readable, portable across tenants, and diffable in version control.

`apply` resolves those names back to IDs and UUIDs through the Resolver before calling the SDK. A plan export references its action config, exception sets, analytic sets, USB control set and telemetry config all by name. Plans and analytic sets use custom export types (`planExport`, `analyticSetExport`) with their own conversion functions (`planExportToInput`, `analyticSetExportToInput`).

Analytics and unified logging filters also support a community YAML schema compatible with the [jamf/jamfprotect](https://github.com/jamf/jamfprotect) repository. `import` reads YAML files and upserts by name; `export` writes the community schema. `analyticYAMLToInput`, `analyticToYAML`, `ulfYAMLToInput` and `ulfToYAML` handle the translation.

### File Structure Convention

Every Protect command file carries the `protect_` prefix:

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

Platform commands drive `jamfplatform-go-sdk` (REST). As with Protect, the SDK owns its OAuth2 auth, retry and pagination. Most Platform commands live under the `pro` namespace and appear in the "Platform:" help group.

> The Jamf Platform API reached **GA on 2026-09-03**. The gateway base URL is `https://{region}.api.jamfcloud.com` with no `/api` segment, the scope travels in an `X-Environment-Id` / `X-Tenant-Id` header in place of a URL segment, and the pre-GA host is retired. See [[Platform API GA Migration]].

### The `platform` top-level namespace

Three surfaces sit under a **`platform`** namespace of their own. They are scoped at the organization or platform-environment level and name no Jamf Pro tenant, so `pro` would imply an instance that need not exist:

| File | Surface |
|---|---|
| `internal/commands/platform.go` | Gateway setup (`platform setup`), region table, the retired-host refusal, scope resolution |
| `internal/commands/platform_account.go` | Jamf Account: licensing, partners/distributor, SSO, plus the US-only guard |
| `internal/commands/platform_audit.go` | The platform audit event log (environment scope only) |

Jamf AI Governance (`platform ai-policies`, `platform ai-tools`) is generated into `internal/commands/platform/generated/` and wired under the same namespace. Its aliases live in a `platformAliases` map in `aliases.go`, its groups under `platformGroups` in `groups.go`.

> `platform audit` reads the platform's audit *event log*. `pro audit` runs cross-resource health checks on a Jamf Pro instance (`internal/commands/pro_audit.go`). The two are unrelated, and `newAuditCmd` was taken, hence `newPlatformAuditCmd`.

User-facing reference: [[Jamf Platform Commands]].

### Jamf Security Cloud: two generators, one namespace

Two APIs serve Jamf Security Cloud, they take **different credentials**, and both live under `security`:

| Half | Generator | Output | Credentials |
|---|---|---|---|
| Radar API (`risk`, `device-lifecycle`, `stream`, `status`, `verification`, `jwks`, `well-known`) | `generator/security/` | `internal/commands/security/generated/` | Per-API Basic-login application pairs (`security setup`) |
| Platform gateway (DNS, ZTNA, content categories, device groups, UEM Connect, enrollment activation profiles) | `generator/platform/` | `internal/commands/platform/generated/` | Platform client credentials + a Security Cloud tenant ID (`platform setup`) |

`security.go` wires both trees (user-facing reference: [[Jamf Security Cloud Commands]]). Because the two halves take different credentials, every command declares which API serves it: in words in its `Short`, which is what shell completion shows, and for machines as the `jamf:api` annotation (`radar` / `platform-gateway`), surfaced as `api` in the `commands` catalog. Both come from the generators, so a new resource gets them without a CLI edit. `TestSecurityCommandsDeclareTheirAPI` fails on a command emitted with one and not the other.

### SDK-Based Client

Platform commands use `registry.PlatformClient`, an interface backed by the SDK's `jamfplatform.Client`. `PersistentPreRunE` detects `PlatformOAuth2Provider`, extracts credentials and passes them to `jamfplatform.NewClient()`. The Platform SDK client coexists with the Pro HTTP client in `CLIContext`, so one `auth-method: platform` profile enables both.

Pass the SDK a plain `*http.Client` carrying only the timeout, jar and the verbose/spinner transports. `jamfplatform.WithHTTPClient` assigns whatever it gets to the SDK's `retry.HTTPClient`, so an injected retryablehttp client becomes an inner retry loop whose policy wins: it retries any method, and its default `ErrorHandler` discards the final response that carries the `traceId`.

### Runtime Gating

The CLI registers Platform commands whether or not platform auth is configured, so they show in `pro --help`, and each one checks `requirePlatformClient(cliCtx)` at the top of `RunE`. Without platform auth configured, the command errors with setup instructions.

### Name Resolution

`internal/platform/Resolver` maps names to IDs through lazy-cached list calls:
- Blueprints by name
- Benchmarks by title
- Baselines by title
- Device groups by name
- Devices by serial-number auto-detection (UUIDs contain hyphens, serials do not)

### Code Generation for Platform Commands

Since v1.15.0 the pipeline that builds Jamf Pro commands also builds Platform API CRUD and action operations from OpenAPI specs. `make generate` writes them to `internal/commands/platform/generated/`.

Hand-written files own business logic alone: `apply` (upsert), `export`, `import-profile`, `clone`, scope management, and any operation orchestrating several API calls.

```
specs/platform/          ──► generator/platform/    ──► internal/commands/platform/generated/
(OpenAPI specs)              template.go                 + registry.go
```

CI enforces that `specs/platform/` and `internal/commands/platform/generated/` stay in sync. Run `make sync-platform-specs && make generate` after any spec change.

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

Platform commands reuse the Protect helpers in `protect_helpers.go`: `readInput()`, `unmarshalInput()`, `printResult()`, `printExport()`, `confirmDelete()`, `confirmReplace()`.

Platform-specific helpers live in `pro_platform_helpers.go`:
- `requirePlatformClient()`: gate returning an error when platform auth is unconfigured
- `printScaffold()`: marshals a struct to indented JSON for `--scaffold`

## Jamf School Architecture

School commands are hand-written and drive `jamfschool-go-sdk` (REST, as Platform does). School authenticates with a network ID and API key.

### SDK-Based Client

School commands use `registry.SchoolClient`, an interface backed by the SDK's `jamfschool.Client`. The SDK handles API key injection, retry and HTTP request construction. School operations touch neither `internal/auth/` nor `internal/client/`.

`resolveSchoolClient()` in `root.go` resolves auth in this order:

1. School-specific env vars (`JAMFSCHOOL_URL`, `JAMFSCHOOL_NETWORK_ID`, `JAMFSCHOOL_API_KEY`)
2. Config profile (when `product: school` is set)
3. Generic env var (`JAMF_URL`) as URL fallback

With platform credentials also present (`JAMFSCHOOL_PLATFORM_URL`, or profile `platform-url` + `client-id` + `client-secret` + `tenant-id`), it constructs a `PlatformClient` as well, which enables the Platform API commands (blueprints, DDM reports) under `school`.

### Resolver Pattern

School uses the same lazy-cached resolver pattern as Protect. `school.NewResolver()` converts names to IDs and UUIDs by listing all resources of a type and matching on name. Devices resolve from a name or serial number to a UDID; users resolve from a username or email to an ID.

### Key Differences from Pro and Protect

- **Auth:** API key plus network ID. No token management, caching or refresh.
- **Deletion semantics:** devices and apps use `trash` (soft delete); other resources use a hard `delete`.
- **Read-only resources:** profiles, locations and DEP devices offer list and get alone.
- **Dual-URL model for Platform:** School profiles store a separate `platform-url` for the gateway, where Pro uses one URL for both.
- **No auth token command:** School uses API keys.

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

Prestage resources carry a `versionLock` integer for optimistic concurrency control. The generated code handles it.

### Detection

`detectVersionLock()` in `parser.go` scans PUT and POST request body schemas at generation time for a `versionLock` property. The template function `opHasVersionLock` checks each operation on its own, which keeps version-lock injection off operations whose request body has none (`add-history-note`, attachment `delete-multiple`).

### Runtime Behavior

Helper functions in `registry.go`:
- **`fetchVersionLock()`**: GETs the current resource to read its `versionLock` values
- **`injectVersionLocks()`**: deep-merges the server-side `versionLock` fields into the request body
- **`mergeVersionLocks()`**: walks nested objects to inject version locks at all levels (`locationInformation`, `purchasingInformation`, `accountSettings`)
- **`setVersionLockZero()`** / **`zeroVersionLocks()`**: sets every `versionLock` to `0` for a create

You never manage `versionLock` values yourself: the CLI fetches, injects and sends them.

## Destructive Cooldown (`internal/cooldown/`)

`cooldown` enforces a minimum delay between destructive operations, per profile, so runaway automation cannot cascade through destructive commands.

- **Default:** 10 seconds (`defaultCooldown`)
- **State file:** `~/.config/jamf-cli/cooldown.json`, a JSON map of profile name to RFC3339Nano timestamp
- **`Enforce(profileName, noInput, configured)`**: checks elapsed time since the last destructive op and sleeps if needed
- **`Record(profileName)`**: saves the current time after a successful destructive operation

Bypass rules:
- `noInput=true` skips (CI/CD)
- `configured=0` disables it for the profile
- An empty profile name skips (env-var auth, the CI/CD case)

Generated commands call `cooldown.Enforce()` before the confirmation prompt and `cooldown.Record()` after a successful run, for any operation marked destructive.

## Code Generation

The generator produces most of the command tree. **Three directories must never be hand-edited**, `make generate` overwriting them:

- `internal/commands/pro/generated/`: Jamf Pro modern API + Classic API
- `internal/commands/platform/generated/`: Platform API **and** the gateway-served Jamf Security Cloud commands
- `internal/commands/security/generated/`: the Radar-API Jamf Security Cloud commands

Edit the generator template to change generated behaviour.

### The generator's input is one document, and a resource's identity comes from it

**`specs/` holds one normalised OpenAPI document, `JamfProAPI.yaml`.** `AppInstallers.yaml` sits beside it: App Installers lives under `hiddenapi/` in `jamf/jss`, no consolidated `/api/schema/` document carries it, and the gateway's published Pro API spec is the only description of it. One entry point loads both, `parser.LoadDocuments` to `MergeDocuments` to `ParseMonolith`, merging them before any resource is derived.

Resource identity is the OpenAPI **tag**, which bounds what may be grouped, plus the **URL paths**, which decide the name, the root and the version family. Every version of an endpoint therefore lands in one resource by construction, and `deduplicateVersionedOps` keeps the highest per version-stripped path shape. That is the only version pass, and it reads paths. The current document yields **135 modern Jamf Pro resources and 10 nested sub-resources**; `make generate` prints both counts.

The naming knobs, all in `generator/parser/`:

| Knob | File | Decides |
|---|---|---|
| `resourceNameOverrides` | `parser.go` | a derived resource name the paths get wrong |
| `groupTag` | `taggroup.go` | which tag names a resource whose root carries two: its own root collection's, then the most frequent |
| `soleBaseTagOf` | `monolithparse.go` | refuses a path whose methods declare different tags, naming the path and both |
| `boundKey` | `taggroup.go` | how an untagged path is bounded (by its own root) |
| `subResourceRoots` / `subResourceWriteMethods` | `subresource.go` | what makes a sub-path a nested command of its own |
| `droppedPaths` / `droppedTags` | `pathgroup.go` | a path or tag that must never become a command |

`generator/parser/testdata/dropped-operations.tsv` pins the operations the shipped surface loses to a name collision. `TestTheDroppedOperationSetIsPinned` fails on a new one, and fails outright when a *root* operation loses its name to a sub-path's.

163 resources became 135 in v1.29.0 (38 renamed, 24 merged, 13 split), and every former name resolves with a warning until 2027-03-09, from `deprecatedNames` in `internal/commands/deprecated_names.go`. After that date the build fails until the aliases are deleted, and 60 days ahead of it a scheduled build starts failing each week, which gets the removal PR written. Some changes an alias cannot cover: a split resource, or an operation name derived from a path segment that now sits under a different resource. `movedInvocations` (`internal/commands/moved_invocations.go`) answers those at runtime, naming the new invocation. User-facing table: [[Pro Command Renames]].

### Two resources may not derive one identity

`CheckRegistryCollisions` refuses a parse whose resources derive one Go constructor name or one output file name, rather than emitting the collision. `registry.go` had registered `NewComputerGroupsCmd` twice for every release that carried the resource: it showed up twice in `pro --help`, cobra's `Find` resolved every path beneath it to the first copy, and the second whole subtree was built at every process start and unreachable. `make verify-generated` could not see any of that, because the generator reproduced the duplicate faithfully, so the tree read as up to date.

The file-name half is worse on its own. `Generate` writes one file per resource, so the second write overwrites the first and a whole resource's operations leave the binary with nothing reporting it. That is why the check runs **ahead of `main.go`'s per-resource write loop** as well as inside `GenerateRegistry`: by the time the registry is emitted, the resource is already gone.

Classic gets the same guard in `generator/classic/generator.go`, keyed on `cli_name` and `GoName`; there a repeat is a hand edit to `specs/classic/resources.yaml` rather than a derivation. Both refuse rather than deduplicating: two resources deriving one identity means the grouping upstream is wrong, and collapsing the repeat would hide that. Path-derived resource naming (v1.29.0) had already removed the live symptom, so the guard is what keeps it from coming back (#362).

### Nested sub-resources

A sub-path with its own write methods is emitted as a `Resource` of its own, held on the parent's `SubResources`, so a generated command can sit three tokens deep under `pro` (`pro sso-settings cert get`). The same pass pipeline re-runs against the sub-path as its own root, which is what brings `GET /v2/sso/cert` out as `get` in place of `list`. The generator emits one file per sub-resource through the unchanged `resourceTemplate`, so a nested command keeps every flag, scaffold, confirmation and gateway annotation a flat one has, and the parent's constructor adds it.

The rule is derived, with no override table: a sub-path carrying `PUT`, `PATCH` or `DELETE` **on the sub-path itself** is a writable object in its own right, while a `POST`-only sub-path is an append or a command submission and stays flat. Ten sub-paths qualify in the committed document. `sso-settings oidc-broker-config` is the tenth, new in Jamf Pro 11.32 and admitted because the sub-path arrived carrying its own `PUT`. The rule also refuses all 18 GET+POST `/history` pairs without a `history` special case. A sub-path holding *every* operation in its group does not split, there being no sibling verb for the plain one to be confused with. `TestSubResourcePartitionIsPinned` pins the ten it admits and the composition of what it refuses.

Without the split, a sub-path's write verb lands on the parent: `delete` on `pro sso-settings` would send `DELETE /v2/sso/cert`, and `update` on `pro managed-software-updates-plans` would send `PUT …/plans/feature-toggle` on a resource whose `list`, `get` and `create` are plan CRUD.

Two consumer rules follow, and both matter:

- **Anything keyed on an endpoint must use `Resource.AllOperations()`.** An operation the gateway pass does not see is an operation `checkAPIMatch` cannot refuse.
- **Anything keyed on a resource name must use `Resource.QualifiedName()`** (`sso-settings cert`).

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

### Platform specs come from the SDK

`specs/platform/` is copied from **`jamfplatform-go-sdk`'s published `api/` directory**, the one place those specs are normalised and wire-verified against a live tenant. Any other source drifts, and the SDK is updated ahead of this repo's ingest, so its `main` is the source of truth over whatever a local clone last pulled.

```bash
make sync-platform-specs-from-sdk                              # the SDK's main (default)
make sync-platform-specs-from-sdk JAMFPLATFORM_SDK_REF=v0.20.1 # a tag or full SHA
make sync-platform-specs-from-sdk JAMFPLATFORM_SDK_PATH=/path/to/jamfplatform-go-sdk
```

The remote fetch (`scripts/fetch-sdk-specs.sh`) is the default. A local checkout stays supported for the cases the repository cannot serve: an unpublished branch, a worktree pinned to one revision, an offline machine. Both routes end in the same files in `specs/.platform-source/` plus one recorded SDK revision, so the fetch is the only difference.

`PLATFORM_SDK_SPECS` in the Makefile is the authoritative list of files copied, so adding a platform resource means adding its spec to that list. `make verify-platform-specs` is the CI guard that `specs/platform/` and `internal/commands/platform/generated/` have not drifted apart.

The ingest leaves `go.mod` alone, and the SDK is a Go dependency as well as a spec source. Follow a sync with `go get github.com/jamf/jamfplatform-go-sdk@<tag> && go mod tidy` at the same tag, so the recorded `sdkCommit` and the linked library agree.

**The platform SDK moved GitHub org in v1.30.0.** `github.com/Jamf-Concepts/jamfplatform-go-sdk` is now `github.com/jamf/jamfplatform-go-sdk`, an import-path change across 29 files, and `JAMFPLATFORM_SDK_REPO` in the Makefile moved with it so `make sync-platform-specs-from-sdk` fetches from the new location. v1.0.0 under the old path keeps working and will get no further releases, so there is no compatibility shim: change the import path and take the next tag. **`jamfprotect-go-sdk` has not moved.** It and `jamfschool-go-sdk` stay under `Jamf-Concepts`. Only the platform SDK went.

The committed ingest is SDK **v1.1.0 (`sdkCommit` `9f9835d`)**, carrying GitOps builds v2154, v2176 and v2192.

A stale spec copy breaks a command without reporting anything: the server ignores an unknown query key and answers an empty result, which reads as "no rows" and not as an error. Re-sync before trusting a command that returns nothing.

### Gateway coverage is a committed manifest

`specs/gateway/coverage.json` records which Jamf Pro and Classic endpoints the Jamf Platform gateway **publishes**, plus the capability scope each one requires. It derives from the same SDK source (the SDK's published `pro_api.json` and `classic_api_resource_documentation.json`) and is committed: CI has no SDK checkout, and the manifest is the contract.

`generator/gateway` reads it, stamps a `jamf:gateway` annotation (plus `-basis`, `-detail`, `-privileges`) onto every Pro and Classic command, and emits the runtime table `internal/gateway/coverage_gen.go`. Those drive the pre-flight refusal (exit 8), the `--help` caveat, the response-side note in `internal/client`, and the `gateway*` fields in the `commands` catalog.

```bash
make sync-gateway-coverage-from-sdk   # re-derive the manifest + Classic body schemas alone
make verify-gateway-coverage          # CI guard: manifest and table are current
make verify-classic-schemas           # CI guard: specs/classic/schemas.json matches the SDK
```

Keep both coverage specs out of `PLATFORM_SDK_SPECS`. They describe Jamf Pro APIs this repo already generates from `specs/*.yaml`, so handing them to the platform generator emits a second set of Pro commands built from gateway paths.

See `generator/README.md` in the repo for the full template function reference, key types and testing workflow.

The generated commands include:
- One file per resource, plus one per nested sub-resource
- Proper HTTP methods and paths
- Query parameter flags (pagination, sort)
- Auto-pagination support (`--all` flag)
- Request body reading from stdin
- `--scaffold` on create/update commands (a JSON template from the schema, skipping read-only fields and preferring a spec example over a placeholder)
- `Example:` help text per operation showing common usage (`--field`, `--scaffold`, `-o yaml`, `jq` piping)

**Singleton detection:** the generator treats a resource with no `{id}` in any path and a non-paginated GET + PUT on the same path as a singleton, a settings-style object. Singletons get `get` in place of `list`, take a singular CLI name with no plural suffix, and skip `apply` and `--name` lookup. Examples: `cache-settings`, `client-check-in`, `re-enrollment`, and the nested `self-service settings`. `readOnlySingletonPaths` (`generator/parser/parser.go`) marks a GET-only, no-`{id}` path as one, which gives `pro app-installers get` its `get`.

**Multi-family splitting:** where one tag covers several CRUD families under the same parent path, as `/v1/self-service/branding/macos` and `/v1/self-service/branding/ios` do with their own `/{id}` paths, the grouping emits one resource per family: `self-service-branding-macos` and `self-service-branding-ios`. The families come off the paths; `splitByPathFamilies` is the pass.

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
| Make a duplicate command registration fail instead of shipping a resource twice | `CheckRegistryCollisions`, in `generator/parser/generator.go` for the modern generator and `generator/classic/generator.go` for Classic |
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

# Sync from a consolidated /api/schema/ monolith (v1.14.0+), the only route
make sync-spec JAMF_MONOLITH_SPEC=./monolith.json JAMF_PRO_VERSION=11.32.0
```

One sync pipeline:

- **A consolidated document** (`make sync-spec`, the route to use): takes a single OpenAPI document, the `/api/schema/` endpoint on any Jamf Pro instance or any local or URL-hosted bundle. `monolith.Normalise` writes it to `specs/JamfProAPI.yaml`, `ExtractSubtree` derives `specs/AppInstallers.yaml` from the SDK's `pro_api.json` (`AppInstallerSubtree` / `AppInstallerSpecs` in `generator/monolith/overrides.go`), and `PruneStaleSpecs` removes anything a previous per-resource split left behind. The normalisation is deterministic, so re-ingesting the same document is a no-op, and a document with no paths is refused instead of emptying the command tree.
**`make sync-specs` is retired (v1.33.0).** It copied specs out of a `jamf/jss` checkout and opened with `rm -f specs/*.yaml`, so a run deleted `specs/JamfProAPI.yaml` and `specs/AppInstallers.yaml`, and with them every `pro app-installers*` command. It carried no endpoint that an instance's `/api/schema/` lacks, by method and path, at build `11.32.0-t1787580540993`. The target now refuses and names `make sync-spec`, and `.github/workflows/sync-specs.yaml` is deleted.

**`PruneStaleSpecs` exempts the App Installer specs.** `ExtractSubtree` only runs when the coverage sync is pointed at an SDK drop, so a plain `make sync-spec` derives `specs/AppInstallers.yaml` from nothing and it never enters the keep list. It was pruned as stale, taking all four App Installer commands with it, reported as a routine prune, on a route that drops private endpoints by design. The exemption is now every filename in `AppInstallerSpecs` (`generator/monolith/overrides.go`), derived from the route table rather than a second list, so a family added there is protected without a matching edit in `PruneStaleSpecs`. The keep list no longer decides the fate of a spec the run could not have produced.

`TagFilenameOverrides`, `DroppedTags`, `PreservedSpecs` and `monolith.Split` went with the split layout; the naming-knob table above names their replacements.

`specs/.spec-version` tracks the current Jamf Pro spec version and the Makefile bakes it into the binary, so `make sync-spec` requires `JAMF_PRO_VERSION`.

### Classic API generator

The Classic API (`/JSSResource/`) has a separate manifest-driven generator, there being no OpenAPI specs for those endpoints.

```
specs/classic/resources.yaml → generator/classic/ → internal/commands/pro/generated/classic_*.go
```

The manifest (`specs/classic/resources.yaml`) defines each resource with:
- **`path`**: the JSSResource endpoint path
- **`cli_name`**: the CLI command name (`classic-policies`)
- **`operations`**: which CRUD operations to generate. Omitting the field uses the defaults (`list`, `get`, `create`, `update`, `delete`). `operations: []` generates no CRUD commands, which suits a resource with extra lookups alone.
- **`id_path`**: overrides the URL path segment between the resource base path and the numeric ID (default `"id"`), for an API that uses a different path structure (`accounts/groupid/{id}` instead of `accounts/id/{id}`)
- **`lookups`**: extra lookup paths (`--name` resolution via `/name/{name}`)
- **`wrapper_key`**: the JSON envelope key for list responses (`{"policies": [...]}`)

The Classic generator produces commands under the `classic-` prefix and handles the Classic API's JSON envelope (response unwrapping). `root.go` registers them through `RegisterClassicCommands()`. The client's path normalization skips the `/api` prefix for a path starting `/JSSResource/`.

Since **v1.26.0** the classic registry template also owns the configuration-profile `<payloads>` wire format. `normalizeClassicProfilePayloadsForSend` is the final body transform on create, update and apply for the two profile resources, and `verifyClassicProfileStored` re-reads the stored payload afterwards and warns on any value the server changed. Read `docs/solutions/conventions/classic-profile-payload-ampersand-escaping-2026-07-30.md` before touching the escaping, and keep it off AppConfig fields, which are spec-compliant. User-facing detail: [[Jamf Pro Commands#Payload wire handling (v1.26.0+)]].

Endpoints whose shape the manifest cannot express are hand-written. `computerapplicationusage` carries a date range in its URL path, so `classic-computer-app-usage` lives in `internal/commands/pro_classic_app_usage.go` (v1.25.0+), with a comment in `resources.yaml` marking why it is absent from the manifest.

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

`go.mod` declares `go 1.27.2` (v1.33.0 moved it from 1.27.0, because the Platform SDK v1.3.0 requires 1.27.2). The default `GOTOOLCHAIN=auto` fetches it, so a normal `go build` or `go install` works; a **pinned older toolchain fails**. Binary releases are unaffected, this concerning a build from source alone.

The toolchain is pinned in three places:

1. `go.mod`, at `go 1.27.2`
2. CI, via `actions/setup-go` with `go-version-file: go.mod`
3. `make generate` and `make fmt`, which both export `GOTOOLCHAIN=$(GO_PINNED_TOOLCHAIN)`, derived from that same `go.mod` line

`GOTOOLCHAIN=auto` treats `go.mod`'s version as a **minimum**, so Go picks up a newer local toolchain, and gofmt's alignment rules move between releases: Go 1.26 breaks a map literal's alignment group at a long key where 1.27 keeps one group, so the same tree regenerated on each differs in a handful of files and `make verify-generated` fails on pure whitespace.

`make fmt` skips the generated trees (`FMT_GO` excludes them), gofumpt's stricter style disagreeing with the plain `go fmt` the generator runs.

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

One pipeline, from a consolidated `/api/schema/` document. The per-resource route from a `jamf/jss` checkout (`make sync-specs`) is retired.

1. Fetch the monolith (needs auth):
   `curl -H "Authorization: Bearer $JAMF_TOKEN" https://<instance>/api/schema/ -o monolith.json`
2. `make sync-spec JAMF_MONOLITH_SPEC=./monolith.json JAMF_PRO_VERSION=11.32.0`
3. Review: `git diff --stat -- specs/ internal/commands/pro/generated/`
4. Run: `make test`

The target requires `JAMF_PRO_VERSION`. It is written to `specs/.spec-version`, which the Makefile bakes into the binary.

The 11.32.0 ingest used it against a live instance's `/api/schema/` reporting `11.32.0-t1787580540993`: **551 paths, 823 operations**. That is wider than the gateway's published view of the same API (478 paths, 704 operations) and is meant to be: the instance's own document carries its complete surface, where the gateway's copy is version-filtered down to what it publishes.

After an ingest, a **new tag** surfaces as a new resource command and trips `TestApplyProGroups_AllCommandsGrouped`. Wire the command into the correct `proGroupMap` entry in `internal/commands/groups.go`.

### Adding a new Jamf Pro hand-written command

1. Create a new file in `internal/commands/` with the `pro_` prefix
2. Wire it into the pro command in `pro.go`
3. Add it to the appropriate group in `groups.go` (`proGroupMap`)
4. Optional: add a short alias in `aliases.go` (`commandAliases`)

A leaf that reads `args` must document the placeholder in its `Use` string, or `guardStrayPositionals` clamps it and the positional stops working.

### Adding a new Jamf Protect command

1. Create a new file in `internal/commands/` with the `protect_` prefix
2. Wire it into the protect command in `protect.go`
3. Add it to the appropriate group in `groups.go` (`protectGroupMap`)
4. Optional: add a short alias in `aliases.go` (`protectAliases`)

### Adding a new Jamf School command

1. Create a new file in `internal/commands/` with the `school_` prefix
2. Wire it into the school command in `school.go`
3. Add it to the appropriate group in `groups.go` (`schoolGroupMap`)
4. Optional: add a short alias in `aliases.go` (`schoolAliases`)
5. Add a resolver method in `internal/school/resolve.go` for a name-to-ID lookup

### Adding a new Jamf Security Cloud command

Both halves are generator-owned; one command is hand-written, `security setup`.

**Radar API**: the known operations are hand-mapped, so a new endpoint needs an entry as well as a spec:

1. Drop or update the spec in `specs/.security-source/`, then `make sync-security-specs`
2. Add an entry to `securityOpsByFile` in `generator/parser/security.go`, and to `SecurityScopeForFile` for a new spec file
3. `make generate && make test`
4. Wire the new resource's `New<Resource>Cmd` into `security.go` and add it to `securityGroupMap` in `groups.go`

**Gateway-served**: publish the spec from `jamfplatform-go-sdk`'s `api/`, drop it in `specs/.platform-source/`, run `make sync-platform-specs`, then wire the constructor in `security.go`.

### Adding a Platform API endpoint or business operation

CRUD and actions belong to the generator. Hand-written files own business logic alone: upsert, portable export, profile conversion, clone, anything orchestrating several calls.

1. **A single HTTP call:** drop or update the spec, then `make sync-platform-specs && make generate`. Do not hand-write it.
2. **A business operation:** hand-write it in the relevant `pro_<resource>.go`, taking the CRUD primitives from `internal/commands/platform/generated/`.
3. Wire generated subcommands under a hand-written parent by iterating `Commands()` on the generated constructor and skipping any the hand-written version replaces.

A hand-written platform command either honours `-n, --dry-run` itself or is refused by `dryRunGuardTransport`, which answers a write with a 412 carrying a `DRY_RUN` code.

### Adding API resource coverage

1. Add or update the OpenAPI spec in `specs/`
2. Run `make generate`
3. Verify the generated commands with `jamf-cli commands -o table --wide`
