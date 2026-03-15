# Architecture & Development

## Project Structure

```
jamfpro-cli/
├── cmd/jamfpro-cli/          # Main entry point
├── internal/
│   ├── auth/                 # Auth providers (OAuth2, Token, Basic)
│   ├── client/               # HTTP client with retry logic
│   ├── commands/             # Hand-written commands (config, setup, completion)
│   │   └── generated/        # Auto-generated resource commands
│   ├── config/               # Config file loading, secret resolution
│   ├── exitcode/             # Exit code constants and error types
│   ├── keychain/             # macOS Keychain integration
│   ├── output/               # Output formatters (table, JSON, CSV, YAML, plain)
│   └── spinner/              # Terminal spinner animation
├── generator/                # Code generator for OpenAPI → CLI commands
│   └── classic/              # Classic API generator (manifest-driven)
├── specs/                    # OpenAPI spec files (synced from Jamf Pro Server)
│   └── classic/              # Classic API resource manifest (resources.yaml)
├── completions/              # Shell completion scripts
├── scripts/                  # Utility scripts (API response dumper)
├── docs/                     # Documentation assets (demo GIF)
└── Makefile                  # Build, test, lint, generate targets
```

## Architecture Overview

### Auth Providers (`internal/auth/`)

Three providers implement the `auth.Provider` interface:

- **`OAuth2Provider`** — Client credentials flow (`POST /api/oauth/token`). Caches tokens in memory and proactively refreshes 10 seconds before expiry. Thread-safe.
- **`TokenProvider`** — Wraps a static bearer token. No refresh logic.
- **`BasicProvider`** — Exchanges username/password for a bearer token (`POST /api/v1/auth/token`). Caches the resulting token for the command duration.

Provider selection is determined in `root.go`'s `PersistentPreRunE` based on which credentials are available (OAuth2 > Token > Basic).

### HTTP Client (`internal/client/`)

The `Client` wraps `http.Client` with:

- **Authentication** — Injects `Authorization: Bearer <token>` using the active auth provider
- **Retry logic** — 3 retries with exponential backoff (1s, 2s, 4s). Respects `Retry-After` header for 429 responses.
- **Error mapping** — HTTP 401→exit 3, 403→exit 5, 404→exit 4, 429→exit 6
- **Verbose logging** — `-->` / `<--` lines on **stderr** when `--verbose` is set
- **Path normalization** — Prepends `/api` to OpenAPI paths that don't have it

### Client Middleware Chain (`root.go`)

The HTTP client is wrapped in middleware layers:

```
cliClient (real HTTP) → dryRunClient (intercepts writes) → spinnerClient (shows animation)
```

- **`cliOutput`** — Wraps `output.Formatter` with `--field` extraction. When `--field` is set, `PrintRaw` parses JSON and extracts the named field from each object, printing one value per line. Otherwise delegates to the standard formatter.
- **`dryRunClient`** — Active when `--dry-run`. GET/HEAD pass through; POST/PUT/PATCH/DELETE print `[dry-run]` to stderr and return `{}`.
- **`spinnerClient`** — Active when not `--quiet` and not `--verbose`. Shows braille spinner animation on stderr during requests.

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

### Overview Command (`internal/commands/overview.go`)

The `overview` command fetches data from 30+ API endpoints in parallel using goroutines with a `sync.WaitGroup` and mutex-protected results map. It integrates both the Modern API (`/api/v1/`, `/api/v2/`) and the Classic API (`/JSSResource/`) through dedicated helpers:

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

## Code Generation

Commands for Jamf Pro API resources are auto-generated from OpenAPI specs.

### Generator workflow

```
specs/*.yaml → generator/main.go → internal/commands/generated/*.go
```

The generator reads OpenAPI specs, identifies CRUD endpoints, and produces cobra commands with:
- Proper HTTP methods and paths
- Query parameter flags (pagination, sort)
- Auto-pagination support (`--all` flag)
- Request body reading from stdin
- `--scaffold` flag on create/update commands (generates JSON template from schema, skipping read-only fields, using example values where available)
- `Example:` help text for each operation showing common usage patterns (e.g., `--field`, `--scaffold`, `-o yaml`, `jq` piping)

### Regenerating commands

```bash
# After updating specs
make generate

# Sync specs from jamf-pro-server repo and regenerate
make sync-specs JAMF_SERVER_PATH=/path/to/jamf-pro-server
```

The `sync-specs` target copies OpenAPI YAML files from the Jamf Pro Server repo's `swagger_docs/uapi` directory and regenerates all command files.

### Classic API generator

The Classic API (`/JSSResource/`) uses a separate manifest-driven generator since there are no OpenAPI specs for these endpoints.

```
specs/classic/resources.yaml → generator/classic/ → internal/commands/generated/classic_*.go
```

The manifest (`specs/classic/resources.yaml`) defines each resource with:
- **path** — the JSSResource endpoint path
- **actions** — which CRUD operations to generate (defaults: list, get, get-by-name, create, update, delete)
- **wrapper key** — the JSON envelope key for Classic API responses (e.g., `{"policies": [...]}`)

The Classic generator produces commands under the `classic-` prefix and handles the Classic API's JSON envelope format (response unwrapping). Commands are registered via `RegisterClassicCommands()` in `root.go`.

The client's path normalization skips the `/api` prefix for paths starting with `/JSSResource/`.

## Make Targets

| Target | Description |
|--------|-------------|
| `make build` | Build binary to `bin/jamfpro-cli` |
| `make install` | Install to `$GOPATH/bin` |
| `make test` | Run all tests with verbose output |
| `make test-cover` | Run tests with coverage report |
| `make lint` | Run `golangci-lint` |
| `make fmt` | Format code with `go fmt` and `gofumpt` |
| `make generate` | Generate CLI commands from OpenAPI specs |
| `make sync-specs` | Sync specs from Jamf Pro Server and regenerate |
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

### Adding a new hand-written command

1. Create a new file in `internal/commands/`
2. Register it in `root.go`'s `NewRootCmd`
3. Add an alias in `aliases.go` if appropriate

### Adding API resource coverage

1. Add/update the OpenAPI spec in `specs/`
2. Run `make generate`
3. Verify the generated commands with `jamfpro-cli commands -o table --wide`
