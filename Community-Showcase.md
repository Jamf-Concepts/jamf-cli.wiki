# Community Showcase

We're grateful to the Jamf community members who are building on jamf-cli and sharing their work. This page highlights community projects, integrations, and write-ups that extend jamf-cli in creative ways.

If you've built something with jamf-cli and would like it featured here, open an issue or pull request on the [jamf-cli repository](https://github.com/Jamf-Concepts/jamf-cli).

## Projects

| Project | Author | Description | Links |
|---------|--------|-------------|-------|
| [**JamfCLI-Runner**](#jamfcli-runner) | Graham Pugh | AutoPkg processor that drives jamf-cli from AutoPkg recipes — create, update, and manage Jamf Pro and Jamf Protect objects as part of automated packaging workflows. Supports file-based templates with variable substitution and multi-step recipes with output variable mapping. | [Blog post](https://grahamrpugh.com/2026/04/12/jamf-cli-runner.html), [GitHub](https://github.com/autopkg/grahampugh-recipes/tree/main/JamfCLI-Runner) |
| [**jamf-reports-community**](#jamf-reports-community) | Tony Young | Configuration-driven reporting tool that generates multi-sheet Excel workbooks from Jamf Pro inventory data. Uses jamf-cli for live API access — fleet overview, security posture, EA coverage, patch compliance, software distribution, and more — with offline snapshot caching for report generation without live auth. | [GitHub](https://github.com/tonyyo11/jamf-reports-community) |
| [**JamfReport**](#jamfreport) | Marco Devliegere | Bash script that generates a self-contained, single-file HTML snapshot of a Jamf Pro instance — security posture gauges, macOS version distribution, flagged devices, MDM/app failure tables, managed software update plan states, check-in compliance, cleanup analysis, and an optional adoption timeline tracked across runs. | [GitHub](https://github.com/DevliegereM/JamfReport) |
| [**JamfDash**](#jamfdash) | Marco Devliegere | Native macOS app (Swift) that provides a full GUI dashboard across Jamf Pro, Jamf Protect, and Jamf School. Downloads and manages jamf-cli automatically — no manual CLI setup required. Covers 15+ Pro sections (fleet, security posture, blueprints, compliance, bulk actions), the full Protect surface (events, plans, alerts, telemetry), and School device/user management. | [GitHub](https://github.com/DevliegereM/JamfDash) |
| [**Command-Line-User-Bridge**](#command-line-user-bridge) | Matt Jerome | SwiftDialog-based interactive launcher that wraps jamf-cli in a point-and-click UI. Presents menus and forms driven by swiftDialog so users can run jamf-cli commands without touching the terminal. | [GitHub](https://github.com/mattdjerome/Command-Line-User-Bridge) |

## JamfCLI-Runner

Graham Pugh's [JamfCLI-Runner](https://github.com/autopkg/grahampugh-recipes/tree/main/JamfCLI-Runner) bridges AutoPkg and jamf-cli, bringing the CLI's full API coverage into AutoPkg's recipe-driven automation model.

The processor wraps jamf-cli commands by accepting parameters like `type`, `endpoint`, and `action`, then constructs and executes the corresponding CLI invocation. It supports two input modes: file-based templates via `from-file` (with AutoPkg variable substitution) or inline YAML data converted to JSON on stdin.

A standout feature is `output_vars` — it maps returned object properties (like `id` and `name`) to custom AutoPkg variable names, preventing conflicts when a recipe calls the processor multiple times across different endpoints.

```
jamf-cli --no-color --no-input pro <endpoint> <action> [<identifier>] [flags]
```

This approach gives AutoPkg recipes access to every jamf-cli command — Pro, Protect, and Platform API — without needing dedicated processors for each Jamf API endpoint.

Read Graham's [full write-up](https://grahamrpugh.com/2026/04/12/jamf-cli-runner.html) for the design rationale and usage examples.

## jamf-reports-community

Tony Young's [jamf-reports-community](https://github.com/tonyyo11/jamf-reports-community) is a Python-based reporting tool that generates comprehensive Excel workbooks from Jamf Pro data — no Power BI or custom infrastructure required.

When configured with jamf-cli, it pulls live data for fleet overview, device summaries, extension attribute coverage, software installs, patch compliance, policy/profile deployment health, and mobile device inventory. It also supports Jamf Protect overview sheets and Platform API blueprint/DDM status (preview).

Key features:

- **CSV-driven baseline** — works from exported CSVs even without live API access
- **Security agent tracking** — CrowdStrike, SentinelOne, Splunk installation status
- **Custom EA analysis** — dedicated sheets driven by extension attribute data
- **Embedded trend charts** — PNG charts embedded directly in workbook sheets
- **Multi-tenant workspaces** — manage reports across multiple Jamf instances
- **Offline snapshots** — cache API data for report generation without live auth
- **Scheduled automation** — macOS LaunchAgent support for recurring report generation

## JamfReport

Marco Devliegere's [JamfReport](https://github.com/DevliegereM/JamfReport) produces a self-contained HTML snapshot of a Jamf Pro instance using jamf-cli — one `.html` file with no external dependencies, dark-mode toggle included.

All data is pulled through jamf-cli, so it inherits your active profile and credentials without requiring any storage of its own. A single `./report.sh` run produces the default report; opt-in flags layer on additional sections as needed.

Default sections:

- **Instance overview** — server URL, version, health, active alerts, managed/unmanaged counts, DEP token expiry, built-in CA expiry
- **Security posture gauges** — animated charts for FileVault, Gatekeeper, SIP, and Firewall compliance
- **macOS version distribution** — donut chart with `.0` patch-variant normalisation
- **Flagged devices** — searchable table of devices failing at least one security check
- **Deployment hierarchy** — expandable tree grouped by category for policies, profiles, and scripts
- **Organisational structure** — smart groups, sites, buildings, departments, categories
- **Self Service icon** — automatically extracted from the local Self Service app and embedded

Opt-in sections:

- `--track-history` — macOS adoption timeline across runs (needs ≥ 2 snapshots before it renders)
- `--cleanup` — disabled policies, unscoped policies/profiles, unused packages, unused scripts
- `--patch-status` — per-title patch compliance
- `--profile-status [--profile-days N]` — MDM profile install failures over a configurable window
- `--app-status [--app-days N]` — MDM app deployment failures
- `--update-status` — managed software update plan-state pill grid
- `--device-compliance [--checkin-days N]` — check-in compliance with a configurable stale threshold

Requires jamf-cli ≥ 1.9.0, `jq`, `bash`, and `sips`. `report-ui.zsh` additionally uses swiftDialog for an interactive wrapper.

## JamfDash

Marco Devliegere's [JamfDash](https://github.com/DevliegereM/JamfDash) is a native macOS app (Swift, macOS 14+) that puts a full GUI in front of jamf-cli. On first launch it downloads and manages the jamf-cli binary automatically, then walks through a product-selection and authentication flow — no manual CLI installation or profile setup needed.

Supported products and sections:

| Product | Sections |
| ------- | ------- |
| Jamf Pro | Overview · Security Posture · Fleet & Config · Devices · Mobile Devices · Device Lookup · Reports · Bulk Actions · Org Browser · Extension Attributes · Patch Management · Enrollment · Webhooks · Blueprints · Compliance Benchmarks |
| Jamf Protect | Overview · Events · Computers · Plans · Alerts · Insights · Audit Logs · Removable Storage · Unified Logging · Action Configs · Telemetry · Prevent Lists · Roles · Users · Groups · API Clients |
| Jamf School | Overview · Devices · Device Groups · Users · User Groups · Classes · Apps |

Auth options cover local admin credentials (app creates a dedicated API client automatically), manual OAuth2 client credentials (for SSO/no-local-accounts instances), and the Platform API gateway (unlocks Blueprints and Compliance Benchmarks; requires jamf-cli ≥ 1.17). A Demo Mode lets you explore the UI without any credentials.

## Command-Line-User-Bridge

Matt Jerome's [Command-Line-User-Bridge](https://github.com/mattdjerome/Command-Line-User-Bridge) is a bash script that wraps jamf-cli in a swiftDialog-driven UI. It presents menus and forms so users can trigger jamf-cli commands through familiar point-and-click dialogs rather than the terminal — useful for teams that want CLI power without requiring command-line familiarity.

Requires jamf-cli and swiftDialog (auto-installed if missing).
