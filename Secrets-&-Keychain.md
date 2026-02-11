# Secrets & Keychain

Secret fields (`token`, `password`, `client-id`, `client-secret`) support four formats for flexible secret management across different environments.

## Secret Formats

| Format | Syntax | Example | Best for |
|--------|--------|---------|----------|
| **Literal** | `my-secret-value` | `abc123` | Quick testing only |
| **Environment variable** | `env:VAR_NAME` | `env:JAMF_CLIENT_SECRET` | CI/CD pipelines |
| **File** | `file:/path/to/secret` | `file:/run/secrets/jamf-token` | Docker, Kubernetes |
| **Keychain** | `keychain:service/profile/field` | `keychain:jamfpro-cli/prod/client-secret` | Developer workstations |

### Literal

The value is used as-is. Stored in plaintext in the config file.

```yaml
client-secret: my-secret-value
```

> **Warning:** Avoid literals for production secrets. The config file is `0600` but still plaintext on disk.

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

Use `--store-in-keychain` when adding a profile to automatically store secrets in the keychain and write `keychain:` references to the config file:

```bash
jamfpro-cli config add-profile prod \
  --url https://jamf.company.com \
  --auth-method oauth2 \
  --client-id abc123 \
  --client-secret "s3cret" \
  --store-in-keychain
```

The config file will contain:
```yaml
profiles:
  prod:
    url: https://jamf.company.com
    auth-method: oauth2
    client-id: abc123
    client-secret: keychain:jamfpro-cli/prod/client-secret
```

The literal secret value is stored in the keychain under service `jamfpro-cli`, account `prod/client-secret`.

### Storing secrets on setup

The `config setup` wizard prompts:

```
Store client secret in system keychain? [Y/n]:
```

Or pass `--store-in-keychain` for non-interactive mode.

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
| **Quick testing** | Literal | Acceptable only for throwaway/dev instances |

### Best practices

- Never commit literal secrets to version control
- Use `config validate` to verify all secrets are resolvable before deployment
- The config file is created with `0600` permissions (owner read/write only)
- The config directory is created with `0700` permissions
