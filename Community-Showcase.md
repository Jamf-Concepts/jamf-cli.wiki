# Community Showcase

Community members are building on jamf-cli and publishing what they make. This page collects those projects, integrations and write-ups.

If you've built something with jamf-cli and would like it featured here, open an issue or pull request on the [jamf-cli repository](https://github.com/Jamf-Concepts/jamf-cli).

## Projects

| Project | Author | Description | Links |
|---------|--------|-------------|-------|
| [**JamfCLI-Runner**](#jamfcli-runner) | Graham Pugh | AutoPkg processor that drives jamf-cli from AutoPkg recipes: create, update and manage Jamf Pro and Jamf Protect objects as part of automated packaging workflows. Supports file-based templates with variable substitution and multi-step recipes with output variable mapping. | [Blog post](https://grahamrpugh.com/2026/04/12/jamf-cli-runner.html), [GitHub](https://github.com/autopkg/grahampugh-recipes/tree/main/JamfCLI-Runner) |
| [**jamf-reports-community**](#jamf-reports-community) | Tony Young | Configuration-driven reporting tool that generates multi-sheet Excel workbooks from Jamf Pro inventory data. Uses jamf-cli for live API access to fleet overview, security posture, EA coverage, patch compliance and software distribution, with offline snapshot caching for report generation without live auth. | [GitHub](https://github.com/tonyyo11/jamf-reports-community) |
| [**JamfReport**](#jamfreport) | Marco Devliegere | Bash script that generates a self-contained, single-file HTML snapshot of a Jamf Pro instance: security posture gauges, macOS version distribution, flagged devices, MDM/app failure tables, managed software update plan states, check-in compliance, cleanup analysis, and an optional adoption timeline tracked across runs. | [GitHub](https://github.com/DevliegereM/JamfReport) |
| [**JamfDash**](#jamfdash) | Marco Devliegere | Native macOS app (Swift) that provides a GUI dashboard across Jamf Pro, Jamf Protect, and Jamf School. Downloads and manages the jamf-cli binary itself, so there is no manual CLI setup. Covers 15+ Pro sections (fleet, security posture, blueprints, compliance, bulk actions), the full Protect surface (events, plans, alerts, telemetry), and School device/user management. | [GitHub](https://github.com/DevliegereM/JamfDash) |
| [**Command-Line-User-Bridge**](#command-line-user-bridge) | Matt Jerome | SwiftDialog-based interactive launcher that wraps jamf-cli in a point-and-click UI. Presents menus and forms driven by swiftDialog so users can run jamf-cli commands without touching the terminal. | [GitHub](https://github.com/mattdjerome/Command-Line-User-Bridge) |
| [**Blueprint Conversion Utility**](#blueprint-conversion-utility) | Jarred Wheeler | Native macOS app (Swift) that converts Jamf Pro configuration profiles into Jamf Blueprints over the Platform API. Plans payload compatibility before it creates anything, carries the profile's scope across to matching Platform device groups, deploys the Blueprint, and can unscope the source profile, confirming the result by reading it back. | [GitHub](https://github.com/jawheelr/Blueprint-Conversion-Utility) |

## JamfCLI-Runner

Graham Pugh's [JamfCLI-Runner](https://github.com/autopkg/grahampugh-recipes/tree/main/JamfCLI-Runner) bridges AutoPkg and jamf-cli, bringing the CLI's API coverage into AutoPkg's recipe-driven automation model.

The processor wraps jamf-cli commands by accepting parameters like `type`, `endpoint`, and `action`, then constructs and executes the corresponding CLI invocation. It supports two input modes: file-based templates via `from-file` (with AutoPkg variable substitution) or inline YAML data converted to JSON on stdin.

`output_vars` maps returned object properties (like `id` and `name`) to custom AutoPkg variable names, which prevents conflicts when a recipe calls the processor multiple times across different endpoints.

```
jamf-cli --no-color --no-input pro <endpoint> <action> [<identifier>] [flags]
```

AutoPkg recipes reach every jamf-cli command (Pro, Protect and Platform API) without a dedicated processor for each Jamf API endpoint.

Read Graham's [full write-up](https://grahamrpugh.com/2026/04/12/jamf-cli-runner.html) for the design rationale and usage examples.

## jamf-reports-community

Tony Young's [jamf-reports-community](https://github.com/tonyyo11/jamf-reports-community) is a Python-based reporting tool that generates Excel workbooks from Jamf Pro data, with no Power BI or custom infrastructure behind it.

Configured with jamf-cli, it pulls live data for fleet overview, device summaries, extension attribute coverage, software installs, patch compliance, policy/profile deployment health, and mobile device inventory. It also supports Jamf Protect overview sheets and Platform API blueprint/DDM status (preview).

Features:

- **CSV-driven baseline**: works from exported CSVs even without live API access
- **Security agent tracking**: CrowdStrike, SentinelOne, Splunk installation status
- **Custom EA analysis**: dedicated sheets driven by extension attribute data
- **Embedded trend charts**: PNG charts embedded in workbook sheets
- **Multi-tenant workspaces**: manage reports across multiple Jamf instances
- **Offline snapshots**: cache API data for report generation without live auth
- **Scheduled automation**: macOS LaunchAgent support for recurring report generation

## JamfReport

Marco Devliegere's [JamfReport](https://github.com/DevliegereM/JamfReport) produces a self-contained HTML snapshot of a Jamf Pro instance using jamf-cli: one `.html` file with no external dependencies, dark-mode toggle included.

The script pulls all data through jamf-cli, so it inherits your active profile and credentials and stores none of its own. A single `./report.sh` run produces the default report; opt-in flags add further sections.

Default sections:

- **Instance overview**: server URL, version, health, active alerts, managed/unmanaged counts, DEP token expiry, built-in CA expiry
- **Security posture gauges**: animated charts for FileVault, Gatekeeper, SIP, and Firewall compliance
- **macOS version distribution**: donut chart with `.0` patch-variant normalisation
- **Flagged devices**: searchable table of devices failing at least one security check
- **Deployment hierarchy**: expandable tree grouped by category for policies, profiles, and scripts
- **Organisational structure**: smart groups, sites, buildings, departments, categories
- **Self Service icon**: extracted from the local Self Service app and embedded

Opt-in sections:

- `--track-history`: macOS adoption timeline across runs (needs ≥ 2 snapshots before it renders)
- `--cleanup`: disabled policies, unscoped policies/profiles, unused packages, unused scripts
- `--patch-status`: per-title patch compliance
- `--profile-status [--profile-days N]`: MDM profile install failures over a configurable window
- `--app-status [--app-days N]`: MDM app deployment failures
- `--update-status`: managed software update plan-state pill grid
- `--device-compliance [--checkin-days N]`: check-in compliance with a configurable stale threshold

Requires jamf-cli ≥ 1.9.0, `jq`, `bash`, and `sips`. `report-ui.zsh` also uses swiftDialog for an interactive wrapper.

## JamfDash

Marco Devliegere's [JamfDash](https://github.com/DevliegereM/JamfDash) is a native macOS app (Swift, macOS 14+) that puts a GUI in front of jamf-cli. On first launch it downloads and manages the jamf-cli binary, then walks you through product selection and authentication, so you install no CLI and create no profile by hand.

Supported products and sections:

| Product | Sections |
| ------- | ------- |
| Jamf Pro | Overview · Security Posture · Fleet & Config · Devices · Mobile Devices · Device Lookup · Reports · Bulk Actions · Org Browser · Extension Attributes · Patch Management · Enrollment · Webhooks · Blueprints · Compliance Benchmarks |
| Jamf Protect | Overview · Events · Computers · Plans · Alerts · Insights · Audit Logs · Removable Storage · Unified Logging · Action Configs · Telemetry · Prevent Lists · Roles · Users · Groups · API Clients |
| Jamf School | Overview · Devices · Device Groups · Users · User Groups · Classes · Apps |

Auth options cover local admin credentials (the app creates a dedicated API client for you), manual OAuth2 client credentials (for SSO/no-local-accounts instances), and the Platform API gateway (enables Blueprints and Compliance Benchmarks; requires jamf-cli ≥ 1.17). A Demo Mode lets you explore the UI without any credentials.

## Command-Line-User-Bridge

Matt Jerome's [Command-Line-User-Bridge](https://github.com/mattdjerome/Command-Line-User-Bridge) is a bash script that wraps jamf-cli in a swiftDialog-driven UI. It presents menus and forms so users can trigger jamf-cli commands through point-and-click dialogs, with no terminal involved. Useful for teams who want the CLI's reach without learning the command line.

Requires jamf-cli and swiftDialog (auto-installed if missing).

## Blueprint Conversion Utility

Jarred Wheeler's [Blueprint Conversion Utility](https://github.com/jawheelr/Blueprint-Conversion-Utility) is a native macOS app (Swift) for moving Jamf Pro configuration profiles to Jamf Blueprints. It talks to the Jamf Platform API alone: one set of Platform OAuth client credentials, kept in the macOS Keychain, reaches both the Classic configuration-profile resources through the gateway (`/proclassic/osxconfigurationprofiles`, `/proclassic/mobiledeviceconfigurationprofiles`) and the Blueprint endpoints.

For each profile, the app:

- **Plans the conversion first**: it sorts each payload into legacy-compatible, needing a native Blueprint component, or unverified, and holds back the last two instead of sending them blind
- **Filters disabled payloads** with a bundled helper built from jamf-cli's `internal/profileconvert` package, which strips payload types Blueprints refuses and lists what it removed
- **Carries scope across**: reads targets, limitations, exclusions and direct device assignments, and preselects Platform device groups whose names match
- **Deploys and unscopes in order**: creates and deploys the Blueprint, then clears the source profile's scope and reads the profile back to confirm the scope is empty before it reports success

It can download and manage its own jamf-cli binary, and it passes credentials to a jamf-cli subprocess through the environment rather than its arguments. Operational events go to Apple Unified Logging under `com.jawheelr.blueprintcreator`. MIT licensed; builds an `.app`, `.pkg` and `.dmg` from source.
