# Secrets & Keychain

## The Short Version

When you add a profile, secrets are stored in your system keychain automatically. You don't need to think about secret formats unless you're deploying to CI/CD or containers.

```bash
jamfpro-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id abc123 \
  --client-secret "s3cret"
```

The config file stores a reference, not the secret:

```yaml
profiles:
  prod:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: keychain:jamfpro-cli/prod/client-id
    client-secret: keychain:jamfpro-cli/prod/client-secret
```

The actual values live in macOS Keychain (or Linux `secret-service`).

## Using Secrets in CI/CD and Containers

On headless systems without a keychain, use `env:` or `file:` prefixes when adding profiles:

**CI/CD pipelines** — read from environment variables injected by your CI system:

```bash
jamfpro-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id "env:JAMF_CLIENT_ID" \
  --client-secret "env:JAMF_CLIENT_SECRET"
```

**Docker / Kubernetes** — read from mounted secret files:

```bash
jamfpro-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id "file:/run/secrets/jamf-client-id" \
  --client-secret "file:/run/secrets/jamf-client-secret"
```

When you use a prefix, the value is stored in config as-is — no keychain involved.

## Secret Format Reference

| Prefix | Syntax | Resolved at |
|--------|--------|-------------|
| `keychain:` | `keychain:jamfpro-cli/prod/client-secret` | Runtime — reads from system keychain |
| `env:` | `env:JAMF_CLIENT_SECRET` | Runtime — reads from environment variable |
| `file:` | `file:/run/secrets/jamf-token` | Runtime — reads and trims file contents |

All secrets are resolved at runtime, not at config load time. This means environment variables and files only need to exist when you run a command.

### Keychain reference format

The full format is `keychain:service/profile/field`. When the service is `jamfpro-cli` (the default), you can omit it:

```
keychain:jamfpro-cli/prod/client-secret   # explicit
keychain:prod/client-secret               # equivalent (default service)
```

## Profile Lifecycle

**Adding a profile:** Bare secret values → keychain. Prefixed values (`env:`, `file:`) → config as-is.

**Removing a profile:** Any `keychain:` references are detected and the corresponding keychain items are deleted automatically:

```
$ jamfpro-cli config remove-profile prod
Removed keychain item: jamfpro-cli/prod/client-secret
Profile "prod" removed.
```

**Setup wizard:** The `setup` command always stores secrets in the keychain. On headless systems, use `config add-profile` with `env:` or `file:` instead.

**Validating:** Run `config validate` to verify all secrets resolve correctly before deploying.

## One-Off Commands Without a Profile

For quick one-off commands, you can pass credentials directly. But be aware that **flags are visible in process listings** (`ps aux`) to any user on the system.

**Avoid this on shared machines or CI runners:**

```bash
# Secret visible in process table
jamfpro-cli --url https://jamf.company.com \
  --client-id abc123 \
  --client-secret "s3cret" \
  computers list
```

**Use stdin or environment variables instead:**

```bash
# Pipe secret via stdin — invisible to ps
echo "$CLIENT_SECRET" | jamfpro-cli --url https://jamf.company.com \
  --client-id abc123 \
  --client-secret-stdin \
  computers list

# Token from stdin
echo "$TOKEN" | jamfpro-cli --url https://jamf.company.com \
  --token-stdin \
  computers list

# Token from a file
jamfpro-cli --url https://jamf.company.com \
  --token-file /run/secrets/jamf-token \
  computers list

# Environment variables (no flags needed)
export JAMF_URL=https://jamf.company.com
export JAMF_CLIENT_ID=abc123
export JAMF_CLIENT_SECRET=s3cret
jamfpro-cli computers list
```

| Flag | Reads from | Process-safe? |
|------|-----------|---------------|
| `--token <value>` | CLI argument | No — visible in `ps` |
| `--token-stdin` | stdin pipe | Yes |
| `--token-file <path>` | File on disk | Yes |
| `--client-secret <value>` | CLI argument | No — visible in `ps` |
| `--client-secret-stdin` | stdin pipe | Yes |

`--token-stdin` and `--client-secret-stdin` are mutually exclusive since both read from the same stdin stream.

## Security Notes

- **No plaintext secrets in config** — bare values are rejected unless auto-stored to keychain
- **Keychain failure is fatal** — the CLI won't silently fall back to plaintext storage
- **Config file permissions** — created with `0600` (owner read/write only) in a `0700` directory
- **Safe to share config output** — `config show` displays references like `keychain:jamfpro-cli/prod/client-secret`, not actual values
- **Process table exposure** — secrets passed via `--token` or `--client-secret` flags are visible in `ps` output; use `--token-stdin`, `--client-secret-stdin`, or environment variables on shared systems
