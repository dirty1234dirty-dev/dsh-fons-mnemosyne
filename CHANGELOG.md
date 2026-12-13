# Changelog

All notable changes to `dsh-fons-mnemosyne` are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] - 2026-12-13

### Fixed

- The MCP row starts the server through `npx --yes --package fons-mnemosyne@0.6.0 fons-mnemosyne-mcp` from the user's home directory. No global core install is required, and a workspace package named `fons-mnemosyne` can no longer shadow the npx-resolved server.
- `bin/init.js` checks for `npx` instead of a global `fons-mnemosyne-mcp`, and documents the offline/global fallback.

### Docs

- The repository root is the installable bundle, so the GitHub URL works directly: `dsh plugin --profile <profile> add github:dirty1234dirty-dev/dsh-fons-mnemosyne`. The npm package `dsh-fons-mnemosyne` carries the same bundle.

## [0.1.0] - 2026-12-13

### Added

- Initial dsh bundle: a `@deepseek-ai/dsh-mcp-client` patch row that mounts the Fons-Mnemosyne memory MCP server as `serverName: fons_mnemosyne`, plus `bin/init.js` (`dsh-fons-mnemosyne [workspace]`, `--print-patch`) that writes the marked AGENTS.md guidance block idempotently.
- Bundle guidance for the MCP-only recording model: no automatic capture of turns, reasoning, tool calls, or diffs; the model must use `checkpoint`/`record`.

[0.1.1]: https://github.com/dirty1234dirty-dev/dsh-fons-mnemosyne/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/dirty1234dirty-dev/dsh-fons-mnemosyne/releases/tag/v0.1.0
