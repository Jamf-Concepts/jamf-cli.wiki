# Claude Code Skills

jamf-cli ships a [Claude Code](https://claude.ai/code) skills plugin that lets you administer Jamf environments through natural language. Instead of composing commands yourself, you describe what you want and the agent handles the CLI calls: looking up IDs, fetching API specs, constructing request bodies and chaining operations.

## Requirements

- [Claude Code](https://claude.ai/code) CLI installed and signed in
- jamf-cli installed and at least one profile configured (see [[Setup Guide]])

## Installing the Skills Plugin

The plugin is published as a [Claude Code marketplace](https://github.com/Jamf-Concepts/jamf-cli) plugin. Add the marketplace and install the plugin from within Claude Code:

```
/plugin marketplace add Jamf-Concepts/jamf-cli
/plugin install jamf-cli-skills@jamf-cli
```

Once installed, the following skills are available:

| Skill | Invoke with | What it does |
|---|---|---|
| `jamf-cli` | `/jamf-cli` | Session setup: verifies install, loads the CLI reference, and selects a profile. **Run this first.** |
| `jamf-audit` | `/jamf-audit` | Runs a Jamf Pro instance health audit, prioritises findings, and offers remediation |
| `jamf-backup` | `/jamf-backup` | Guides a config backup, compares with previous backups, and optionally initialises git tracking |
| `jamf-bulk` | `/jamf-bulk` | Safe batch operations: previews every batch before executing, requires explicit confirmation |
| `jamf-investigate` | `/jamf-investigate` | Answers natural language questions about a Jamf Pro instance |
| `jamf-migrate` | `/jamf-migrate` | Guided migration workflows between Jamf Pro instances |
| `jamf-report` | `/jamf-report` | Generates ad-hoc reports from Jamf Pro data |

## Starting a Session

Run `/jamf-cli` at the start of a session, before any other skill. It:

1. Verifies `jamf-cli` is installed (offers Homebrew install if not)
2. Fetches the full CLI command reference into context
3. Prompts you to select an existing profile or create a new one

Once the skill completes, you can describe tasks in plain English:

> "List all computers that haven't checked in for 30 days"

> "Create a test device group, scope the macOS Hardening blueprint to it, and deploy"

> "Back up all scripts and config profiles to a local directory"

## How the Agent Works

The agent works only through `jamf-cli` and never calls a Jamf API directly.

**Before any create, update, apply, or patch operation**, the agent must:

1. Fetch the OpenAPI spec for the resource from the repository to get the authoritative request body schema
2. Run `--scaffold` to get the exact JSON template from the installed binary
3. Construct the body from those sources only, never from memory

A `PreToolUse` hook fires when the agent is about to run a mutating command, reminding it to complete these steps if it hasn't already.

## Agentic Usage Tips

### Be specific about the resource and operation

Good prompts name the resource and what you want to do:

> "Create a static Platform device group called 'Test - Staging' and scope the Jamf Security Cloud blueprint to it"

Vague prompts like "set up a test group" leave the agent guessing whether you mean a Classic smart group, a Classic static group, or a Platform device group. Those three have incompatible APIs.

### Platform resources require Platform device groups

Blueprints, compliance benchmarks, and DDM reports scope to **Platform device groups only** (`pro platform-device-groups`). These groups use UUID identifiers. The Platform API rejects Classic computer groups, which carry integer IDs.

When asking the agent to create a test group for Platform workflows, be explicit:

> "Create a Platform device group called 'Test - Blueprints'" ✅

> "Create a computer group called 'Test - Blueprints'" ← agent may use Classic API ⚠️

### IDs are positional, not flags

The CLI uses positional arguments for object IDs, not an `--id` flag:

```bash
jamf-cli pro scripts get 42        # correct
jamf-cli pro scripts get --id 42   # --id does not exist
```

Ask for a resource by name and the agent lists the collection first to resolve the ID, then runs the operation.

### Prefer `apply` over `create`/`update`

`apply` is an idempotent name-based upsert: it creates or replaces, which makes it the right default for most configuration tasks. `create` fails if the resource already exists; `update` requires a known ID and an existing resource. The agent prefers `apply` unless you ask for a different operation.

### Confirming destructive operations

The agent asks for confirmation before:

- `delete` operations
- `apply` that would replace an existing resource
- Any bulk operation affecting multiple objects

To skip confirmations (in an automated context, say), pass `--yes` in your prompt:

> "Delete all scripts in the 'Legacy' category, yes to all"

### Checking available commands

If you're unsure what the agent can do for a resource, ask:

> "What operations are available for compliance benchmarks?"

The agent consults the CLI reference loaded during session setup and lists the subcommands.

## Troubleshooting

**"jamf-cli is not installed"**. Run `/jamf-cli` and select the Homebrew install option, or follow the [[Setup Guide#Installation]].

**"No profiles found"**. Run `jamf-cli pro setup` or `jamf-cli platform setup` in your terminal, then re-run `/jamf-cli` to pick the new profile. See [[Setup Guide]] for full setup instructions.

**Agent uses the wrong API for groups**. Specify "Platform device group" explicitly in your prompt when working with blueprints or compliance benchmarks.

**Agent constructed an incorrect request body**. The agent should fetch the spec before constructing a body. If it didn't, ask it to run `jamf-cli pro <resource> create --scaffold` and retry using that template.
