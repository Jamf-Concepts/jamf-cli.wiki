# jamf-cli

`jamf-cli` is a command-line interface for the Jamf platform, covering Jamf Pro, the Jamf Platform API, Jamf Protect, Jamf School and Jamf Security Cloud. That spans 200+ Jamf Pro API resources, Platform API resources (blueprints, compliance benchmarks, DDM reports), the Jamf Platform's own surfaces (AI Governance, Jamf Account, audit), Jamf Protect configuration management, Jamf School device and user administration, and Jamf Security Cloud risk, DNS, ZTNA and UEM Connect. You drive all of it from the terminal instead of writing REST calls by hand, and `open` takes you to the web interface for the work that belongs there.

## Getting Started

The **[[Setup Guide]]** takes you from installation to your first command.

For Jamf Pro, **platform gateway setup (`jamf-cli platform setup`) is the recommended path**. It routes Pro API traffic through the Jamf Platform Gateway and enables the Platform API commands (blueprints, compliance benchmarks, DDM reports), the Jamf Platform namespace and the gateway-served half of Jamf Security Cloud. Two things to know before you commit to it:

- A gateway credential is created at one of **three scope levels** (organization, platform environment or tenant) and only works with the level it was created at. Prefer a **platform environment**. See [[Configuration & Profiles]].
- Some Jamf Pro and Classic commands sit outside the gateway's published API and are **refused on a gateway profile** with exit code 8, including MDM device actions such as `lock` and lost mode. Keep a second `oauth2` profile against the instance for those. The full list and the reasoning are in [[Platform API GA Migration]].

For installation and releases, see the [GitHub repository](https://github.com/Jamf-Concepts/jamf-cli).

## Community Showcase

Jamf admins are building on jamf-cli: AutoPkg processors, reporting tools and native macOS apps. The **[[Community Showcase]]** collects them, with who built each one and what it does. If you've built something with jamf-cli, open an issue or pull request on the [jamf-cli repository](https://github.com/Jamf-Concepts/jamf-cli) to have it featured.

## Examples

```bash
jamf-cli pro overview                                    # instance health, inventory counts, alerts
jamf-cli pro computers list -o csv --out-file fleet.csv  # export the fleet to CSV
jamf-cli pro open policies                               # open the web interface at a section
jamf-cli protect plans list
jamf-cli school devices list
jamf-cli security risk list
```

Each product's commands and workflows pages, listed under [Contents](#contents), carry the rest.

## Upgrading

The [CHANGELOG](https://github.com/Jamf-Concepts/jamf-cli/blob/main/CHANGELOG.md) records each breaking change and its migration. Check these before you upgrade a script or a profile:

- **v1.40.0** adds `--timeout` and `--timeout-retries`, moves to the Jamf Pro 11.35.0 API schema and adds Security Cloud device commands.
  - **A read that times out is sent again, twice by default**, so a `GET` against an unresponsive server can take about six minutes to fail. `--timeout-retries 0` turns it off. **A write waits 200 seconds**, not 120. See [[Error Handling & Exit Codes#Timeouts (v1.40.0+)]].
  - **TeamViewer remote administration calls `/v1`, which needs Jamf Pro 11.35.0.** These commands and `pro user-sessions` are now refused on a gateway profile, which brings the refused `pro` entries from 36 to 57. See [[Platform API GA Migration#Commands refused on a gateway profile]].
  - **New commands:** `pro action-logs`, `pro directory-cache`, `pro sso-flow-protocols`, `pro remote-administration`, `security security-devices` and `platform audit list-transactions`.
- **v1.38.0** renames the list-input flag, adds `protect threat-prevention-versions` and reports body sizes and response times under `-v`.
  - **A list of records is `--list-file`; `--from-file` is a request body only.** The ID, serial and name lists on bulk `delete`, the device actions, group-member commands, `classic-policies enable` / `disable`, `pro bulk`, `multi` and `pro setup` moved to `--list-file`, and `--list-file -` reads stdin. `--from-file` still works on those commands until 2027-05, hidden from `--help`, with a deprecation line on stderr. `get` and the `--name`-lookup `delete` commands take `--list-file` too. A bulk `delete` now skips a line it cannot resolve, reports it and exits 7 instead of stopping at the first one. See [[CLI Patterns#List input (`--list-file`, v1.38.0+)]].
  - **`protect threat-prevention-versions` (`tpv`)** lists the threat prevention content versions, newest first. See [[Jamf Protect Commands#Threat Prevention Versions (`tpv`, v1.38.0+)]].
  - **`-v` adds `(req N)`, `(resp N)` and response times** to every request line. See [[Output Formats#Verbose Mode]].
  - **A server-timeout hint names only the flags the command has.** A script that matches the old `--page-size or --section or --filter` wording needs updating.
- **v1.37.0** adds Protect prevent list sets, lets Platform lists page like Jamf Pro lists and sends a versioned User-Agent.
  - **`protect prevent-list-sets` (`pls`)** groups custom prevent lists so a plan can carry them. A custom prevent list reaches endpoints only through a set on a plan. `protect backup` and `restore` handle sets. See [[Jamf Protect Commands#Prevent List Sets (`pls`, v1.37.0+)]].
  - **Platform lists take `--all`, `--page`, `--page-size` and `--limit`**, and fetch a timed-out page again at half the size. See [[CLI Patterns#Pagination]].
  - **Every request sends `jamf-cli/<version> (+https://github.com/Jamf-Concepts/jamf-cli)` as its User-Agent.** A proxy or WAF rule that matches the old `jamf-cli/1.0` needs updating. See [[Architecture & Development#HTTP Client (`internal/client/`)]].
- **v1.36.0** makes `import-profile` takeover opt-in, uploads packages to SMB file shares and adds `classic-logflush`.
  - **`pro blueprints import-profile` converts by default and takes over only with `--takeover`.** v1.33.0 to v1.35.0 took over by default, and unscoping the Classic profile of a taken-over blueprint made Jamf Pro retry failed `RemoveProfile` commands, and on a large fleet the failures can exhaust the server's memory. A script that relied on takeover adds `--takeover`; `--takeover-only` implies it, and `--convert` is now the deprecated default. See [[Platform API Commands#Import Classic Profile as Blueprint]].
  - **`pro packages upload` writes to an SMB file share distribution point**, with `--distribution-point`, `upload-multiple`, `smb-setup` and file removal on `delete`. A tenant with no cloud distribution point uses its master SMB share. See [[Jamf Pro Commands#Upload subcommands (attachments and binary files)]].
  - **`pro classic-logflush policy` and `computer`** flush policy logs so a "Once per computer" policy runs again. See [[Jamf Pro Commands#Flush Policy Logs (Classic API, v1.36.0+)]].
- **v1.35.0** makes `--dry-run` real for Protect, School and Pro uploads, stops re-sending writes, tightens `pro backup` file modes and prints server text safely.
  - **`-n` refuses Protect and School writes and previews Pro uploads.** Before, `protect api-clients apply -n` created the client. Now each write prints `[dry-run] <method> <path>` on stderr and the command exits non-zero. See [[CLI Patterns#Dry-Run Mode]].
  - **`pro backup` writes files `0600` and directories `0700`**, and ends with a `WARNING:` naming each resource that carries a credential. Grant another account or a scheduled job access. See [[Jamf Pro Commands#Backup]].
  - **Server text is made safe for the terminal.** jamf-cli prints a control character in a name, id or error as `\xNN`, so a multi-line table cell shows `\x0a` (use `-o json` for the raw value). `-o csv` prefixes `'` to a cell a spreadsheet would read as a formula. See [[Output Formats#Terminal safety]].
  - **`--select` columns follow the order you give** and can name fields outside the table's summary. A `--list-file` list refuses a line holding a control character or longer than 255 characters. See [[Output Formats#Field Projection]].
  - **MCP `run_command` refuses `pro api-roles` and `pro api-integrations` writes** and `pro supervision-identities download`. See [[MCP Server]].
- **v1.34.0** moves macOS keychain items to a rule that trusts jamf-cli, changes what `config validate` reports, and serves the MDM device actions on a gateway profile.
  - **macOS keychain items trust jamf-cli, not `/usr/bin/security`.** The first read of each item an earlier release wrote re-creates it. Downgrading to 1.33 or earlier afterwards makes those releases prompt, and fail where no dialog can show. A binary built from source prompts once per item per rebuild. See [[Secrets & Keychain#Keychain items trust jamf-cli]].
  - **`config validate` reports credentials as `set`, not `pass`.** A script that matches `"status": "pass"` on the `client-id`, `client-secret` and `token` rows needs to accept `set`. The new `--auth` flag sends the credentials to the server. See [[Configuration & Profiles#Validate]].
  - **`pro packages upload` fails on a transfer that ends in `ERROR`** and on a hash mismatch against any of the three hashes, where it used to wait out a timeout and exit 0. See [[Jamf Pro Commands#File Uploads]].
  - **`unlock-user-account` exits 1** when Jamf Pro queued no unlock, and `pro computers unlock-user-account` is new. See [[Jamf Pro Commands#Device Actions]].
  - **`pro environment-type` is gone** (Jamf Pro 11.33.0 dropped the endpoint). On a gateway profile 36 `pro` entries are now refused, down from 53, because the MDM device actions work. See [[Platform API GA Migration]].
- **v1.33.0** narrows `pro setup --scope standard`, replaces `import-profile --legacy` with `--convert`, deprecates `pro bulk`, and refuses more writes over MCP.
  - **`standard` no longer grants privileges that change privileges or logins** (API roles, integrations, accounts, LDAP, SSO, SMTP). A role an earlier setup created keeps its old privileges until you re-run `pro setup --credentials create --scope standard`. See [[Setup Guide#Scope options]].
  - **`pro blueprints import-profile` keeps the profile as installed** and takes over the installed copy where it can. `--legacy` is gone; scripts that relied on native DDM conversion add `--convert`. See [[Platform API Commands#Import Classic Profile as Blueprint]].
  - **`pro bulk` moved to the resources it acts on**: `classic-policies enable` / `disable`, `classic-computer-groups` and `classic-mobile-device-groups` `add-members` / `remove-members`. `bulk send-command` now refuses ten of its twelve commands (exit 8). Device actions exit 7, not 1, on a partial failure. See [[Jamf Pro Commands#Bulk Operations]].
  - **MCP `run_command` refuses the writes that change who can log in** to a Jamf product. See [[MCP Server]].
- **v1.32.0** reads device secrets from files (`--new-password-file`, `--pin-file`, `--unlock-token-file`) and refuses a credential field in `--set`. See [[Jamf Pro Commands#Device Actions]].
- **v1.30.0** gives the Classic `scope` subcommands an ID positional, with `--name` for a name. See [[Jamf Pro Commands]].
- **v1.29.0** renamed the `pro` resource commands. The old names warn on stderr and stop working after 2027-03-09. See [[Pro Command Renames]].
- **Platform API GA** (2026-09-03) changed the gateway base URL, the credentials and the scoping model. See [[Platform API GA Migration]].

## Contents

### Community
- **[[Community Showcase]]**: Projects, integrations, and write-ups from the Jamf community

### Getting Started
- **[[Setup Guide]]**: Installation, interactive setup wizard, shell completion
- **[[Hands-On With Jamf Concepts]]**: The JNUC walk-up lab — a guided five-minute run through the CLI against a sandbox, then a buffet of recipes to pick from
- **[[Platform API GA Migration]]**: Moving a public-beta gateway profile to GA (base URL, credentials, scope levels, refused commands, exit code 8)
- **[[Pro Command Renames]]**: The v1.29.0 `pro` resource renames: the old-to-new tables, the 2027-03-09 window, the moved invocations, and the three that exit 0 with help text
- **[[Claude Code Skills]]**: Administer Jamf through natural language with the Claude Code skills plugin
- **[[MCP Server]]**: Expose the CLI to any MCP client (Claude Desktop, Cursor, custom agents) via `mcp serve`

### CLI Reference
- **[[CLI Patterns]]**: Apply, scaffold, `--set`, pagination, patch, name lookup, dry-run and destructive ops, shared across all products
- **[[Output Formats]]**: Table, JSON, CSV, YAML, plain; status indicators, relative timestamps
- **[[Fleet Dashboard]]**: The cross-product HTML report (`dashboard`), its two collection tiers, and `generate_report` over MCP

### Product Commands
- **[[Jamf Pro Commands]]**: Fleet inventory, device actions, App Installers, reports, audit, backup, bulk ops, Classic API, scope management
- **[[Platform API Commands]]**: Blueprints, compliance benchmarks, DDM reports, platform devices and groups
- **[[Jamf Platform Commands]]**: AI Governance, Jamf Account (licensing, partners, environments, tenants, SSO) and platform audit, in the `platform` namespace rather than `pro`
- **[[Jamf Protect Commands]]**: Plans, analytics and overrides, detection sets, exception sets, USB control, alerts, insights, audit logs, downloads, tenant backup and restore
- **[[Jamf School Commands]]**: Devices, device groups, users, classes, apps, profiles, locations, iBeacons, DEP devices
- **[[Jamf Security Cloud Commands]]**: Device risk, device lifecycle, SSE; plus DNS, ZTNA, content categories, device groups, UEM Connect and enrollment through the platform gateway

### Product Workflows
- **[[Pro Workflows]]**: Daily fleet checks, inventory exports, scope management, device actions, multi-instance operations
- **[[Platform Workflows]]**: Blueprint management, profile import, compliance benchmarks, DDM reports
- **[[Protect Workflows]]**: Community analytics import, severity overrides, detection sets, export/import round-trip, USB control, tenant backup and cross-tenant clone
- **[[School Workflows]]**: Device management, class administration, user management, DEP enrollment
- **[[Security Cloud Workflows]]**: Device risk reporting, risk overrides, device purge, SSE stream configuration, DNS and ZTNA setup, UEM Connect

### Configuration
- **[[Configuration & Profiles]]**: Config file, auth methods, scope levels, profile management, global flags, environment variables
- **[[Secrets & Keychain]]**: Secret formats (`env:`, `file:`, `keychain:`), macOS Keychain integration, credential input policy

### Reference
- **[[Error Handling & Exit Codes]]**: Exit codes, HTTP error mapping, permission vocabularies, structured JSON errors, retry logic
- **[[CI/CD & Scripting]]**: Non-interactive mode, GitHub Actions examples, Docker usage
- **[[Architecture & Development]]**: Project structure, code generation, Platform SDK, Protect SDK, contributing
