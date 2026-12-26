# Changelog

## [Unreleased]

## [0.3.8] - 2026-12-26

### Fixed

- In a project received from someone else, the plan lists the programs and online services that are not on this computer yet; it said they were already installed (`@agenteca/cli` 0.8.6).

## [0.3.7] - 2026-12-26

### Fixed

- The files that a skill or a command names outside its own folder are installed with it, in `.agents/shared/` (`@agenteca/cli` 0.8.5).

## [0.3.6] - 2026-12-26

### Changed

- Works in a project where the `apm` tool of Microsoft (1.0) has run, and installs the license of a skill next to it (`@agenteca/cli` 0.8.4).

## [0.3.5] - 2026-12-25

### Changed

- The first installation of a package is faster: only the folder it needs is downloaded, not the whole git repository (`@agenteca/cli` 0.8.3).

## [0.3.4] - 2026-12-24

### Fixed

- Codex loads the hosted MCP server again: it ignored it because of a key meant for the OpenAI directory (`extensions` in `mcp.json`), so searching and reading packages fell back to the command line. The key now goes only in the archive uploaded to the directory.
- The skill is called with `$agenteca:hub` in Codex: the README and the skill said `$hub`.

### Changed

- The README installs the plugin with `codex plugin add agenteca@agenteca`.

## [0.3.3] - 2026-12-24

### Added

- Packs by profession: the skill shows them with `catalog_packs` and installs a whole pack with `add pack:<name>`, after its plan.

### Fixed

- `update` and `remove` accept the names of the catalog (`pdf@agenteca`): the skill runs `@agenteca/cli` 0.8.2. With 0.2.4 they answered "is not a direct dependency of this project".
- Installing, updating or removing a package for one tool no longer removes the other packages from the other tools.
- The plan shown before an installation names the tools that receive the package, and the skill also shows the warnings of `ahub`.

### Changed

- New icon.

## [0.3.2] - 2026-12-13

### Changed

- The OpenAI directory listing describes what the plugin does in Codex and ChatGPT without naming other assistants, and the review case that filtered by tool now filters on Codex (the directory check flags names of other assistants).

## [0.3.1] - 2026-12-13

### Added

- What the OpenAI plugin directory needs: the listing (descriptions, links to the site, privacy policy and terms of use, icons), five positive and three negative review cases, release notes, and `mcp.json` with the hosted server and no sign-in.
- In ChatGPT, where commands cannot run, the skill gives the user the commands to run instead.

## [0.3.0] - 2026-12-13

### Changed

- Searching and reading packages go through the hosted Agenteca MCP server, `https://agenteca.org/mcp` (read only: `catalog_search`, `package_info`, `catalog_uses`): nothing is started on the computer for that. Installing, updating and removing run `npx -y @agenteca/cli@0.2.4 …`, which Codex asks the user to approve, after the skill has shown the plan.
- The README says what is sent to whom: the searches to the hosted server, and the anonymous install counts of `ahub` (they used to say that nothing was sent).

## [0.2.0] - 2026-12-13

### Added

- `/hub` with no argument opens the catalog (`catalog_browse`), shown as an interactive view in hosts that support MCP Apps.

### Changed

- The `hub` skill lists OpenCode (`opencode`) among the tools to install for.
- `/hub` knows that the official catalog works with no setup, and shows results as short cards with the web page of each package. Starts `@agenteca/mcp` 0.2.0.

## [0.1.0] - 2026-11-14

### Added

- `hub` skill (`/hub search|info|install|update|remove|list|outdated`).
- Declaration of the `agenteca` MCP server, pinned to an exact version.
- Marketplace file in the tool's native format.
