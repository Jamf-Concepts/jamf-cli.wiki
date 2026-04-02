# Secrets & Keychain

## The Short Version

When you add a profile interactively, secrets are stored in your system keychain automatically. Omit `--client-secret` (or `--token`) to be prompted with hidden input — this keeps secrets out of shell history and process listings.

```bash
jamf-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id abc123
# You'll be prompted: Client Secret: ********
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

## Using Secrets in CI/CD and Containers

On headless systems without a keychain, use `env:` or `file:` prefixes when adding profiles:

**CI/CD pipelines** — read from environment variables injected by your CI system:

```bash
jamf-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id "env:JAMF_CLIENT_ID" \
  --client-secret "env:JAMF_CLIENT_SECRET"
```

**Docker / Kubernetes** — read from mounted secret files:

```bash
jamf-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id "file:/run/secrets/jamf-client-id" \
  --client-secret "file:/run/secrets/jamf-client-secret"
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

**Setup wizard:** The `setup` command always stores secrets in the keychain. On headless systems, use `config add-profile` with `env:` or `file:` instead.

**Validating:** Run `config validate` to verify all secrets resolve correctly before deploying.

## One-Off Commands Without a Profile

For quick one-off commands without a saved profile, use environment variables:

```bash
export JAMF_URL=https://jamf.company.com
export JAMF_CLIENT_ID=abc123
export JAMF_CLIENT_SECRET=s3cret
jamf-cli pro computers list
```

For automation pipelines, you can also pipe secrets via stdin:

```bash
# Token from stdin — invisible to ps
echo "$TOKEN" | jamf-cli --url https://jamf.company.com \
  --token-stdin \
  pro computers list

# Token from a file
jamf-cli --url https://jamf.company.com \
  --token-file /run/secrets/jamf-token \
  pro computers list

# Client secret from stdin
echo "$CLIENT_SECRET" | jamf-cli --url https://jamf.company.com \
  --client-secret-stdin \
  pro computers list
```

| Method | Reads from | Process-safe? |
|--------|-----------|---------------|
| `JAMF_TOKEN` env var | Environment | Yes |
| `JAMF_CLIENT_SECRET` env var | Environment | Yes |
| `--token-stdin` | stdin pipe | Yes |
| `--token-file <path>` | File on disk | Yes |
| `--client-secret-stdin` | stdin pipe | Yes |

`--token-stdin` and `--client-secret-stdin` are mutually exclusive since both read from the same stdin stream.

## Security Notes

- **No plaintext secrets in config** — bare values are rejected unless auto-stored to keychain
- **Keychain failure is fatal** — the CLI won't silently fall back to plaintext storage
- **Config file permissions** — created with `0600` (owner read/write only) in a `0700` directory
- **Safe to share config output** — `config show` displays references like `keychain:jamf-cli/prod/client-secret`, not actual values
- **No secret flags** — the CLI does not accept `--token` or `--client-secret` as flags to prevent accidental exposure in process listings and shell history; use environment variables, config profiles, or stdin alternatives instead
