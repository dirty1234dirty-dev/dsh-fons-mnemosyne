# Changelog

All notable changes to `dsh-fons-mnemosyne` are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.1] - 2026-12-17

### Changed

- Core is pinned to the npm registry package `fons-mnemosyne@0.6.3` again (`npx --package fons-mnemosyne@0.6.3 fons-mnemosyne-mcp`) after 0.6.3 was published to npm. The 0.2.0 GitHub Release tarball pin remains valid for existing installs.
- README and `bin/init.js` restored the standard npm package install path.

## [0.2.0] - 2026-12-17

### Changed

- The MCP row and docs now pin core `fons-mnemosyne` 0.6.3 through its built GitHub Release tarball (`https://github.com/dirty1234dirty-dev/fons-mnemosyne/releases/download/v0.6.3/fons-mnemosyne-0.6.3.tgz`) via `npx`. This brings pull-only relevance-gated recall, DSML redaction, morphology/coverage retrieval, and proactive segment compaction from core 0.6.2/0.6.3 even while the npm registry remains at 0.6.1.
- DSH AGENTS guidance now uses small targeted recall (600–1200 tokens), explicit recall trigger conditions, coverage-aware query guidance, proactive checkpointing before host compaction, and pointer-only treatment of segment compaction summaries. DSH remains MCP-only and does not auto-record turns.
- README and `bin/init.js` text updated for the 0.6.3 pin and the 50-tool surface.

### Fixed

- `package.json` version now matches the release tag; `v0.1.2` had shipped with `0.1.1` in `package.json`.

## [0.1.2] - 2026-12-13

### Added

- GitHub Marketplace composite action (`action.yml`) writes the bundle guidance block into an `AGENTS.md` workspace path.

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

[0.2.1]: https://github.com/dirty1234dirty-dev/dsh-fons-mnemosyne/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/dirty1234dirty-dev/dsh-fons-mnemosyne/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/dirty1234dirty-dev/dsh-fons-mnemosyne/releases/tag/v0.1.2
[0.1.1]: https://github.com/dirty1234dirty-dev/dsh-fons-mnemosyne/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/dirty1234dirty-dev/dsh-fons-mnemosyne/releases/tag/v0.1.0
