# Configuration & Profiles

## Config File

The config file is YAML and lives at an XDG-compliant path (see [[Setup Guide#Config File Location]]). Full annotated example:

```yaml
# The profile to use when --profile / JAMF_PROFILE is not set
default-profile: prod

# Default output format when --output is not set (table, json, csv, yaml, plain)
default-output: table

profiles:
  prod:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: abc123
    client-secret: env:JAMF_PROD_SECRET           # resolved from environment

  staging:
    url: https://jamf-staging.company.com
    auth-method: token
    token: env:JAMF_STAGING_TOKEN

  dev:
    url: https://jamf-dev.company.com
    auth-method: basic
    username: admin
    password: file:/run/secrets/jamf-dev-password   # resolved from file

  secure:
    url: https://jamf-secure.company.com
    auth-method: oauth2
    client-id: def456
    client-secret: keychain:jamfpro-cli/secure/client-secret  # resolved from macOS Keychain
    touch-id: true                                  # Phase 2: require Touch ID
```

## Authentication Methods

### `oauth2` — Client Credentials (recommended)

Uses the OAuth2 client credentials flow (`POST /api/oauth/token`). Tokens are cached in memory and proactively refreshed 10 seconds before expiry.

Required fields: `client-id`, `client-secret`

```bash
jamfpro-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id abc123 \
  --client-secret "env:JAMF_CLIENT_SECRET"
```

Use `config setup` to create credentials automatically from an admin account.

### `token` — Static Bearer Token

Uses a pre-existing bearer token directly. No refresh or caching — when the token expires, commands will fail with exit code 3.

Required fields: `token`

```bash
jamfpro-cli config add-profile ci \
  --url https://jamf.company.com \
  --auth-method token \
  --token "env:JAMF_TOKEN"
```

### `basic` — Username/Password Exchange

Exchanges username/password for a bearer token via `POST /api/v1/auth/token`. The token is cached for the duration of the command. Useful for development or when OAuth2 isn't available.

Required fields: `username`, `password` (password supports secret resolution)

```bash
jamfpro-cli config add-profile dev \
  --url https://jamf-dev.company.com \
  --auth-method basic \
  --username admin \
  --password "env:JAMF_DEV_PASSWORD"
```

## Profile Management

### List profiles

```bash
jamfpro-cli config list
```

```
  * prod                 https://jamf.company.com                 oauth2
    staging              https://jamf-staging.company.com         token
    dev                  https://jamf-dev.company.com             basic
```

The `*` marks the active profile.

### List with health status

```bash
jamfpro-cli config list --status
```

```
  * prod                 https://jamf.company.com                 oauth2   ● ok
    staging              https://jamf-staging.company.com         token    ● ok
    dev                  https://jamf-dev.company.com             basic    ● offline
```

Health checks probe `/healthCheck.html` concurrently for all profiles. Status indicators:

- `●` green — healthy (endpoint returned empty JSON array)
- `●` red — offline or HTTP error
- `●` yellow — unhealthy (endpoint returned health check failures)

### Show resolved config

```bash
jamfpro-cli config show
```

Secret references (e.g., `keychain:jamfpro-cli/prod/client-secret`) are displayed as-is since they don't contain the actual secret value.

### Print config file path

```bash
jamfpro-cli config path
```

### Set default profile

```bash
jamfpro-cli config set-default staging
```

### Remove a profile

```bash
jamfpro-cli config remove-profile dev
```

Automatically cleans up any associated keychain items (see [[Secrets & Keychain]]).

### Validate

```bash
jamfpro-cli config validate              # structure + secret resolution
jamfpro-cli config validate --connectivity  # also test server reachability
```

## Active Profile Resolution

The active profile is determined by (highest priority first):

| Priority | Source |
|----------|--------|
| 1 | `--profile` / `-p` flag |
| 2 | `JAMF_PROFILE` environment variable |
| 3 | `default-profile` in config file |

## Global Flags

These flags are available on every command.

### Output & behavior flags

| Flag | Short | Description |
|------|-------|-------------|
| `--profile` | `-p` | Config profile to use |
| `--output` | `-o` | Output format: `table`, `json`, `csv`, `yaml`, `plain` |
| `--wide` | `-w` | Show all columns in table output |
| `--field` | | Extract a single field from JSON response (e.g., `--field id`) |
| `--out-file` | | Write output to file instead of stdout |
| `--quiet` | `-q` | Suppress non-error output |
| `--verbose` | `-v` | Show debug info (`-->` request, `<--` response lines) |
| `--no-input` | | Never prompt; fail if input required |
| `--no-color` | | Disable colored output |
| `--dry-run` | `-n` | Preview changes without executing |

### Connection flags

Override profile settings for one-off use. Each has an environment variable fallback.

| Flag | Env Variable | Description |
|------|-------------|-------------|
| `--url` | `JAMF_URL` | Jamf Pro server URL |
| `--token` | `JAMF_TOKEN` | API bearer token |
| `--token-file` | | Path to file containing API token |
| `--token-stdin` | | Read API token from stdin |
| `--client-id` | `JAMF_CLIENT_ID` | OAuth2 client ID |
| `--client-secret` | `JAMF_CLIENT_SECRET` | OAuth2 client secret |
| `--username` | `JAMF_USERNAME` | Basic auth username |
| `--password` | `JAMF_PASSWORD` | Basic auth password |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `JAMF_PROFILE` | Active profile name (overrides `default-profile`) |
| `JAMF_URL` | Server URL (overrides profile URL) |
| `JAMF_TOKEN` | Bearer token |
| `JAMF_CLIENT_ID` | OAuth2 client ID |
| `JAMF_CLIENT_SECRET` | OAuth2 client secret |
| `JAMF_USERNAME` | Basic auth username |
| `JAMF_PASSWORD` | Basic auth password |
| `NO_COLOR` | Disable colored output (any value; see [no-color.org](https://no-color.org)) |
| `XDG_CONFIG_HOME` | Override XDG config directory |

Flag values take priority over environment variables, which take priority over profile values.
