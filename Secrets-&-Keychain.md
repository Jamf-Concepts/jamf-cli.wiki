# Secrets & Keychain

Secret fields (`token`, `password`, `client-id`, `client-secret`) support three formats for flexible secret management across different environments.

## Secret Formats

| Format | Syntax | Example | Best for |
|--------|--------|---------|----------|
| **Environment variable** | `env:VAR_NAME` | `env:JAMF_CLIENT_SECRET` | CI/CD pipelines |
| **File** | `file:/path/to/secret` | `file:/run/secrets/jamf-token` | Docker, Kubernetes |
| **Keychain** | `keychain:service/profile/field` | `keychain:jamfpro-cli/prod/client-secret` | Developer workstations |

All secret values must use one of the above prefixes. Bare (plaintext) values are rejected with an error directing you to use `env:`, `file:`, or `keychain:`.

### Environment variable (`env:`)

Reads the secret from the named environment variable at runtime.

```yaml
client-secret: env:JAMF_CLIENT_SECRET
```

Fails with an error if the variable is not set or empty.

### File (`file:`)

Reads the secret from a file at runtime. Whitespace is trimmed.

```yaml
client-secret: file:/run/secrets/jamf-client-secret
```

Useful with Docker secrets, Kubernetes secret volumes, or any external secret manager that writes to files.

### Keychain (`keychain:`)

Reads the secret from the macOS Keychain (or Linux equivalent via `go-keyring`) at runtime.

```yaml
client-secret: keychain:jamfpro-cli/prod/client-secret
```

The reference format is `keychain:service/account` where:
- **service** — defaults to `jamfpro-cli` if omitted
- **account** — typically `profile-name/field-name`

These are equivalent:
```
keychain:jamfpro-cli/prod/client-secret
keychain:prod/client-secret
```

## Keychain Lifecycle

### Storing secrets on add

When adding a profile, bare secret values are stored in the system keychain automatically. The config file gets `keychain:` references instead of the actual secret:

```bash
jamfpro-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id abc123 \
  --client-secret "s3cret"
```

The config file will contain:
```yaml
profiles:
  prod:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: keychain:jamfpro-cli/prod/client-id
    client-secret: keychain:jamfpro-cli/prod/client-secret
```

The actual secret value is stored in the keychain under service `jamfpro-cli`, account `prod/client-secret`.

If you pass a value with an `env:` or `file:` prefix, it is written directly to the config file (keychain is skipped):

```bash
jamfpro-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id abc123 \
  --client-secret "env:JAMF_CLIENT_SECRET"
```

If keychain storage fails (e.g., on a headless server without a keychain), the command returns an error. Use `env:` or `file:` references on systems without keychain access.

### Storing secrets on setup

The `config setup` wizard always stores the client secret in the system keychain. On systems without keychain access, use `config add-profile` with `env:` or `file:` references instead.

### Automatic cleanup on remove

When you remove a profile, any `keychain:` references in its fields are automatically detected and the corresponding keychain items are deleted:

```bash
$ jamfpro-cli config remove-profile prod
Removed keychain item: jamfpro-cli/prod/client-secret
Profile "prod" removed.
```

If a keychain deletion fails, a warning is printed but the profile is still removed.

## Touch ID

The `--touch-id` flag on `config add-profile` stores the preference in the config file:

```yaml
profiles:
  secure:
    touch-id: true
```

> **Phase 2:** Touch ID is stored but not yet enforced at runtime. A future version will require biometric authentication before accessing keychain items for profiles with `touch-id: true`.

## Security Recommendations

| Environment | Recommended format | Why |
|-------------|-------------------|-----|
| **Developer workstation** | `keychain:` | Encrypted at rest, protected by login password |
| **CI/CD pipeline** | `env:` | Secrets injected by CI system (GitHub Actions, Jenkins) |
| **Docker / Kubernetes** | `file:` | Mount secrets as files, no env leak risk |

## Security Model

The CLI enforces secure secret storage by design:

- **No plaintext secrets:** All secret values must use a recognized prefix (`env:`, `file:`, `keychain:`). Bare values passed to `add-profile` or `setup` are automatically stored in the system keychain.
- **Keychain failure is fatal:** If keychain storage fails, the command returns an error instead of falling back to plaintext. Use `env:` or `file:` references on systems without keychain access.
- **Safe config display:** `config show` displays secret references (e.g., `keychain:jamfpro-cli/prod/client-secret`) which are safe to share since they don't contain the actual secret value.

### Best practices

- Use `config validate` to verify all secrets are resolvable before deployment
- Prefer keychain storage on developer workstations (the default)
- Use `env:` or `file:` references in CI/CD and headless environments
- The config file is created with `0600` permissions (owner read/write only)
- The config directory is created with `0700` permissions
