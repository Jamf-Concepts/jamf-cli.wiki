# Community Showcase

We're grateful to the Jamf community members who are building on jamf-cli and sharing their work. This page highlights community projects, integrations, and write-ups that extend jamf-cli in creative ways.

If you've built something with jamf-cli and would like it featured here, open an issue or pull request on the [jamf-cli repository](https://github.com/Jamf-Concepts/jamf-cli).

## Projects

| Project | Author | Description | Links |
|---------|--------|-------------|-------|
| [**JamfCLI-Runner**](#jamfcli-runner) | Graham Pugh | AutoPkg processor that drives jamf-cli from AutoPkg recipes — create, update, and manage Jamf Pro and Jamf Protect objects as part of automated packaging workflows. Supports file-based templates with variable substitution and multi-step recipes with output variable mapping. | [Blog post](https://grahamrpugh.com/2026/04/12/jamf-cli-runner.html), [GitHub](https://github.com/autopkg/grahampugh-recipes/tree/main/JamfCLI-Runner) |
| [**jamf-reports-community**](#jamf-reports-community) | Tony Young | Configuration-driven reporting tool that generates multi-sheet Excel workbooks from Jamf Pro inventory data. Uses jamf-cli for live API access — fleet overview, security posture, EA coverage, patch compliance, software distribution, and more — with offline snapshot caching for report generation without live auth. | [GitHub](https://github.com/tonyyo11/jamf-reports-community) |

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
