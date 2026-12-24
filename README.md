# agenteca-codex

The Agenteca plugin for **Codex**. It adds the `/hub` command and connects to the hosted Agenteca MCP server, so you can search, inspect, install, update and remove AI agent packages without leaving the tool.

Agenteca is a catalog and manager for agent packages: skills, agents, commands, hooks and MCP servers, installed from git repositories into Claude Code, Codex, GitHub Copilot and Cursor. Packages follow the OpenAPM format.

## Install

```bash
codex plugin marketplace add agenteca/agenteca-codex
```

Then install the `agenteca` plugin from `/plugins` inside Codex.

## Use

| Command                      | What it does                                               |
| ---------------------------- | ---------------------------------------------------------- |
| `/hub search <words>`        | Search the catalog                                         |
| `/hub info <package>`        | Show what a package contains before installing it          |
| `/hub install <package>`     | Install, after showing the plan and getting your agreement |
| `/hub packs [name]`          | Show the packs by profession, or what is in one            |
| `/hub install pack:<name>`   | Install a whole pack, with one plan to approve             |
| `/hub update [package]`      | Update                                                     |
| `/hub remove <package>`      | Remove the package and its files                           |
| `/hub list`, `/hub outdated` | Installed packages, available updates                      |

In Codex the skill is called with `$hub`; Codex has no project slash commands.

## What this plugin connects to, runs and writes

Nothing here is hidden; this section lists all of it.

- **It connects to one remote MCP server, which only reads.** Searching and reading packages goes through the Agenteca MCP server at `https://agenteca.org/mcp` (`catalog_search`, `package_info`, `catalog_uses`, `catalog_packs`). Nothing is started on your computer for that.
- **It runs `ahub` only to install, update or remove, and only with your approval.** The skill has Codex run `npx -y @agenteca/cli@0.8.2 …` in your project: `npx` downloads that exact version of [`@agenteca/cli`](https://github.com/Agenteca/agenteca-cli) and `@agenteca/core` from npm (open source, Apache-2.0). Codex asks you before each command; the skill first shows the plan (`--dry-run`) and applies it only after you agree.
- **It fetches the git repositories of the packages you install.** `ahub` clones them with `git`. No code from a package is executed during installation.
- **It writes files in your project, after you agree.** Installing a package writes that package's agents, skills, commands, hooks and MCP server entries into your project, plus `apm.yml` and `apm.lock.yaml`. Every write is listed in a plan first, and a file you edited by hand is never overwritten without a separate agreement.
- **What it sends, and to whom.** The hosted MCP server receives your searches and the names of the packages you read. `ahub` contacts npm, the git hosts of the packages you install and the Agenteca catalog; after you install or update a package listed there, it tells the catalog the package name, its version and the target tool, to count installs: no identifier, no IP address kept, nothing about your project. The first time, it explains this and sends nothing. To turn it off: `ahub config set install-count off` (or `DO_NOT_TRACK=1`). Details: [agenteca.org/privacy](https://agenteca.org/privacy).
- **It reads no credentials.** Access to private repositories relies on your existing git configuration.
- **It has no hooks.** The plugin itself contains one skill and the declaration of the hosted MCP server.

To search, read and install through MCP tools from your own computer instead, use the local server [`@agenteca/mcp`](https://github.com/Agenteca/agenteca-mcp).

Each package is scanned before installation (invisible Unicode, download-and-execute commands, and similar patterns). A package with a critical finding cannot be installed from the agent. The scan catches known tricks; it does not prove a package is safe, so read what you install.

## What is in this repository

| File                               | Role                                                              |
| ---------------------------------- | ----------------------------------------------------------------- |
| `plugin.json`                      | Manifest in the Agent Plugins standard (preferred by Codex)       |
| `.codex-plugin/plugin.json`        | Compatibility manifest                                            |
| `.agents/plugins/marketplace.json` | Marketplace in the Codex format                                   |
| `skills/hub/SKILL.md`              | The `hub` skill                                                   |
| `.mcp.json`                        | Declaration of the hosted MCP server (`https://agenteca.org/mcp`) |

## Status

Version 0.3.3. Searching and reading go through `https://agenteca.org/mcp`; installing runs `@agenteca/cli` 0.8.2. Checked: `plugin.json` validates against the official Agent Plugins 1.0.0 schema, and `scripts/validate.mjs` passes. Not checked: everything else. Codex was not installed on the development machine, so loading the plugin, reading `.mcp.json` (the documentation also mentions `mcp.json`) and the exact marketplace schema have not been tried in the tool.

## OpenAI plugin directory

`plugin.json` carries what the OpenAI plugin directory needs under `extensions["com.openai"]`: the listing, five positive and three negative review cases, and the release notes. The directory reads the MCP server from `mcp.json` (no sign-in: `auth.type` is `none`). To build the archive to upload:

```bash
git archive --format=zip -o agenteca-codex-$(node -p "require('./plugin.json').version").zip HEAD
```

Files marked `export-ignore` in `.gitattributes` (CI, checks, Codex marketplace) stay out of it. In ChatGPT, where commands cannot run, the skill gives the user the commands instead of running them.

## Development

```bash
node scripts/validate.mjs
```

## License

Apache-2.0.
