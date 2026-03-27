# jamf-cli

`jamf-cli` is a unified command-line interface for the Jamf platform. It currently supports Jamf Pro, giving admins direct access to 130+ API endpoints from the terminal — no scripting against raw REST calls, no Postman, no guesswork.

## See It in Action

The `overview` command gives you an instant snapshot of your entire Jamf Pro instance:

```bash
$ jamf-cli pro overview
```

One command shows instance health, inventory counts, enrollment status, alerts, and more.

A few more examples of what day-to-day usage looks like:

```bash
# List all computers
jamf-cli pro comp list

# Export your fleet to CSV
jamf-cli pro comp list -o csv --out-file fleet.csv

# Get a specific computer by ID
jamf-cli pro comp get 42
```

## Getting Started

New to jamf-cli? Start with the **[[Setup Guide]]** to go from zero to your first command.

For installation and releases, see the [GitHub repository](https://github.com/Jamf-Concepts/jamf-cli).

## Contents

### Getting Started
- **[[Setup Guide]]** — Installation, interactive setup wizard, shell completion

### Usage
- **[[Output Formats]]** — Table, JSON, CSV, YAML, plain; status indicators, relative timestamps
- **[[Command Reference]]** — Full command catalog, aliases, pagination, dry-run mode
- **[[Common Workflows]]** — Daily fleet checks, inventory exports, bulk operations, scripting patterns

### Configuration
- **[[Configuration & Profiles]]** — Config file, auth methods, profile management, global flags, environment variables
- **[[Secrets & Keychain]]** — Secret formats (`env:`, `file:`, `keychain:`), macOS Keychain integration

### Reference
- **[[Error Handling & Exit Codes]]** — Exit codes, HTTP error mapping, structured JSON errors, retry logic
- **[[CI/CD & Scripting]]** — Non-interactive mode, GitHub Actions examples, Docker usage
- **[[Architecture & Development]]** — Project structure, code generation, contributing
