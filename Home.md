# jamf-cli

`jamf-cli` is a unified command-line interface for the Jamf platform. It supports Jamf Pro and Jamf Protect, giving admins direct access to 130+ Jamf Pro API endpoints and full Jamf Protect configuration management from the terminal — no scripting against raw REST calls, no Postman, no guesswork.

## See It in Action

The `overview` command gives you an instant snapshot of your entire Jamf Pro or Jamf Protect instance:

```bash
$ jamf-cli pro overview
$ jamf-cli protect overview
```

One command shows instance health, inventory counts, enrollment status, alerts, and more.

A few more examples of what day-to-day usage looks like:

```bash
# List all computers in Jamf Pro
jamf-cli pro comp list

# Export your fleet to CSV
jamf-cli pro comp list -o csv --out-file fleet.csv

# Get a specific computer by ID
jamf-cli pro comp get 42

# List Jamf Protect plans
jamf-cli protect plans list

# Export an analytic to YAML
jamf-cli protect analytics export "My Analytic"

# Download the Jamf Protect installer
jamf-cli protect downloads installer
```

## Getting Started

New to jamf-cli? Start with the **[[Setup Guide]]** to go from zero to your first command.

For installation and releases, see the [GitHub repository](https://github.com/Jamf-Concepts/jamf-cli).

## Contents

### Getting Started
- **[[Setup Guide]]** — Installation, interactive setup wizard, shell completion

### Usage
- **[[Output Formats]]** — Table, JSON, CSV, YAML, plain; status indicators, relative timestamps
- **[[Command Reference]]** — Full command catalog for Jamf Pro and Jamf Protect, aliases, pagination, dry-run mode
- **[[Common Workflows]]** — Daily fleet checks, inventory exports, analytics management, bulk operations, scripting patterns

### Configuration
- **[[Configuration & Profiles]]** — Config file, auth methods, profile management, global flags, environment variables
- **[[Secrets & Keychain]]** — Secret formats (`env:`, `file:`, `keychain:`), macOS Keychain integration

### Reference
- **[[Error Handling & Exit Codes]]** — Exit codes, HTTP error mapping, structured JSON errors, retry logic
- **[[CI/CD & Scripting]]** — Non-interactive mode, GitHub Actions examples, Docker usage
- **[[Architecture & Development]]** — Project structure, code generation, Protect SDK architecture, contributing
