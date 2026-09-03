# Secrets & Keychain

## The Short Version

When you add a profile interactively, secrets are stored in your system keychain automatically. You'll be prompted for credentials with hidden input — this keeps secrets out of shell history and process listings.

```bash
jamf-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2
# You'll be prompted: Client ID: abc123
#                     Client Secret: ********
```

The config file stores a reference, not the secret:

```yaml
profiles:
  prod:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: keychain:jamf-cli/prod/client-id
    client-secret: keychain:jamf-cli/prod/client-secret
```

The actual values live in macOS Keychain (or Linux `secret-service`).

## Credential Input Policy

Where a credential may come from is a deliberate design rule, not an omission — it keeps secrets out of shell history, `ps` output and CI logs. The split is by *who* holds the credential:

| Credential | Accepted from |
|---|---|
| **Human** — a Jamf Pro admin username and password (`pro setup`) | Interactive prompts only, password read with hidden input. No flag, no environment variable, no stdin. |
| **Machine** — bearer token, client ID, client secret, Jamf School API key, Jamf Security Cloud application secrets | `JAMF_*` / `JAMFPROTECT_*` / `JAMFSCHOOL_*` / `JAMFSECURITY_*` environment variables for CI/CD; interactive prompts for manual use; `keychain:` / `env:` / `file:` profile references for persistent storage; `--token-file` for a file-based bearer token in CI. |

Consequences worth stating outright:

- **There is no `--password`, `--token`, `--client-secret`, `--token-stdin` or `--client-secret-stdin` flag on any command**, and none will be added. A credential in `argv` is visible in `ps` and recorded in shell history and CI logs.
- **Setup commands always prompt.** `pro setup`, `protect setup`, `school setup`, `security setup`, `platform setup` and `config add-profile` collect credentials interactively with hidden input, and all of them refuse `--no-input` rather than reading a secret from somewhere quieter. For unattended use, either set the environment variables and skip profiles entirely, or write the profile with `env:` / `file:` references (below).
- Where a command carries a secret in its *payload* rather than as a credential — `pro computers-inventory set-auto-admin-password`, for instance — it reads it from a file (`--password-file`) or prompts, for the same reason.

## Using Secrets in CI/CD and Containers

On headless systems without a keychain, there are two approaches:

**Environment variables** — the simplest path for CI/CD. No config file needed:

```bash
# Jamf Pro instance (oauth2)
export JAMF_URL="https://jamf.company.com"
export JAMF_CLIENT_ID="your-client-id"
export JAMF_CLIENT_SECRET="your-client-secret"

jamf-cli pro computers list --no-input
```

For the **platform gateway**, the same three variables plus the scope level the integration was created at. The gateway host is itself enough to select platform auth, which is what makes an organization-scoped credential — one that names no scope ID at all — usable this way:

```bash
export JAMF_URL="https://us.api.jamfcloud.com"
export JAMF_CLIENT_ID="your-client-id"
export JAMF_CLIENT_SECRET="your-client-secret"
export JAMF_ENVIRONMENT_ID="your-environment-id"   # or JAMF_TENANT_ID, never both

jamf-cli pro blueprints list --no-input
```

Neither scope ID is a secret — they are identifiers, and the part of a platform profile it is fine to commit. Never set both: an integration is created at one level and its credential only works with that level, so the pair is refused with a usage error. See [[Configuration & Profiles#Scope levels]] for what each level reaches, and [[Platform API GA Migration]] if you are coming from the public beta — those credentials were revoked at GA and a beta client cannot be migrated.

**Config file with secret references** — for persistent profiles on headless systems, write the config file directly with `env:` or `file:` prefixed values:

```yaml
# CI/CD: reference environment variables
profiles:
  ci:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: env:JAMF_CLIENT_ID
    client-secret: env:JAMF_CLIENT_SECRET

# Docker/Kubernetes: reference mounted secret files
  container:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: file:/run/secrets/jamf-client-id
    client-secret: file:/run/secrets/jamf-client-secret
```

When you use a prefix, the value is stored in config as-is — no keychain involved.

## Secret Format Reference

| Prefix | Syntax | Resolved at |
|--------|--------|-------------|
| `keychain:` | `keychain:jamf-cli/prod/client-secret` | Runtime — reads from system keychain |
| `env:` | `env:JAMF_CLIENT_SECRET` | Runtime — reads from environment variable |
| `file:` | `file:/run/secrets/jamf-token` | Runtime — reads and trims file contents |

All secrets are resolved at runtime, not at config load time. This means environment variables and files only need to exist when you run a command.

### Keychain reference format

The full format is `keychain:service/profile/field`. When the service is `jamf-cli` (the default), you can omit it:

```
keychain:jamf-cli/prod/client-secret   # explicit
keychain:prod/client-secret               # equivalent (default service)
```

## Profile Lifecycle

**Adding a profile:** Bare secret values → keychain. Prefixed values (`env:`, `file:`) → config as-is.

**Removing a profile:** Any `keychain:` references are detected and the corresponding keychain items are deleted automatically:

```
$ jamf-cli config remove-profile prod
Removed keychain item: jamf-cli/prod/client-secret
Profile "prod" removed.
```

**Setup wizard:** Every `setup` command stores its secrets in the keychain, under `<profile>/<field>`:

| Command | Keychain fields written |
|---|---|
| `pro setup` | `client-id`, `client-secret` |
| `platform setup` | `client-id`, `client-secret` |
| `protect setup` | `client-id`, `client-secret` |
| `school setup` | `network-id`, `api-key`, plus `client-id` / `client-secret` if platform access was configured |
| `security setup` | `risk-client-id`, `risk-client-secret`, `lifecycle-client-id`, `lifecycle-client-secret`, `sse-client-id`, `sse-client-secret` — only for the pairs entered |

`platform setup` and `security setup` **merge** into a profile of the same name rather than replacing it, so one profile can hold both the gateway credentials and the Radar pairs. Running one after the other in either order keeps both.

On headless systems, use `config add-profile` with `env:` or `file:` instead.

**Validating:** Run `config validate` to verify all secrets resolve correctly before deploying.

### When a keychain write fails

The system credential store can refuse a write — a locked login keychain on macOS surfaces as an opaque code like `exit status 154`. Since v1.19.0, setup and `config add-profile` wrap these failures with OS-specific guidance instead of just the raw code:

- **macOS** — unlock the login keychain: `security unlock-keychain ~/Library/Keychains/login.keychain-db`, then retry.
- **Linux** — ensure a Secret Service provider (e.g. GNOME Keyring / `gnome-keyring-daemon`) is running and unlocked.
- **Anywhere** — fall back to a config profile with `env:` or `file:` secret references (see above), which never touch the keychain.

## One-Off Commands Without a Profile

For quick one-off commands without a saved profile, use environment variables or `--token-file`. See [[CI/CD & Scripting#Authentication in CI]] for the full env var reference and CI pipeline examples.

```bash
# Quick one-off with env vars
export JAMF_URL=https://jamf.company.com
export JAMF_CLIENT_ID=abc123
export JAMF_CLIENT_SECRET=s3cret
jamf-cli pro computers list

# Token from a file
jamf-cli --url https://jamf.company.com \
  --token-file /run/secrets/jamf-token \
  pro computers list
```

## Security Notes

- **No plaintext secrets in config** — bare values are rejected unless auto-stored to keychain
- **Keychain failure is fatal** — the CLI won't silently fall back to plaintext storage
- **Config file permissions** — created with `0600` (owner read/write only) in a `0700` directory
- **Safe to share config output** — `config show` displays references like `keychain:jamf-cli/prod/client-secret`, not actual values
- **No credential flags or stdin** — the CLI does not accept credentials as flags or via stdin pipes, preventing accidental exposure in process listings and shell history. Use environment variables, config profiles, `--token-file`, or interactive prompts instead
