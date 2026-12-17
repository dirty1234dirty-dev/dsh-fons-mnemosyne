# dsh-fons-mnemosyne

Fons-Mnemosyne's event-sourced project memory for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`), packaged as a dsh bundle. It mounts the Fons-Mnemosyne MCP server and installs the session guidance that tells the model how to use it.

English | [繁體中文](README.zh-TW.md)

- **Local-first.** The ledger lives in `<workspace>/.fons-mnemosyne`; nothing leaves the machine.
- **Event-sourced.** Append-only JSONL ledger with generated Markdown views, checkpoints, and shadow-Git code snapshots.
- **MCP-only integration.** DSH gets the memory tools plus AGENTS guidance. DSH does not auto-record turns, reasoning, tool calls, or diffs; the model records deliberately.

This repository is the bundle, so the repository root declares `dsh.bundle` and can be installed directly by URL. The separate `fons-mnemosyne` repository is the core memory package (CLI, HTTP API, SDK, MCP server); it intentionally declares no bundle and cannot be installed as a dsh plugin.

## Requirements

| Component | Version |
|---|---|
| DeepSeek Harness (`dsh`) | `>=0.2.0 <0.4.0` (developer preview) |
| Node.js | `>=22` (provides `npx`) |
| `fons-mnemosyne` | optional; the bundle starts `0.6.3` through `npx` from its GitHub Release tarball |

## Install

```bash
# 1. The bundle, into a dsh profile. Pick one source:
dsh plugin --profile default add github:dirty1234dirty-dev/dsh-fons-mnemosyne
#   or the currently published 0.1.x bundle from npm:
dsh plugin --profile default add dsh-fons-mnemosyne

# 2. Session guidance in the project's AGENTS.md
npx dsh-fons-mnemosyne /path/to/your/project
```

pnpm resolves the `github:` spec to this repository's root package, which declares `dsh.bundle`. There is no build step. The first MCP start runs `npx -y --package https://github.com/dirty1234dirty-dev/fons-mnemosyne/releases/download/v0.6.3/fons-mnemosyne-0.6.3.tgz fons-mnemosyne-mcp`, so no global install is required; later starts use the npm cache. If the first start must work offline, install the executable globally from the same tarball (`npm install --global https://github.com/dirty1234dirty-dev/fons-mnemosyne/releases/download/v0.6.3/fons-mnemosyne-0.6.3.tgz`) and use the fallback row below.

Do not point dsh at the core repository `github.com/dirty1234dirty-dev/fons-mnemosyne`: its root is the `fons-mnemosyne` core package, which deliberately has no `dsh.bundle` declaration, and dsh rejects it with "this package does not declare a bundle".

Restart `dsh`, then ask it to call `mcp__fons_mnemosyne__fons_mnemosyne_status`. Start `dsh` from the project directory: the patch binds the workspace to `process.cwd()`. The server starts on first tool discovery; tools appear as `mcp__fons_mnemosyne__<tool>`.

`dsh-fons-mnemosyne <workspace>` rewrites the marked block in `AGENTS.md` (`<!-- fons-mnemosyne:begin -->` … `<!-- fons-mnemosyne:end -->`) and leaves the rest of the file untouched. It warns if `npx` is not on `PATH`.

## What the bundle registers

One `@deepseek-ai/dsh-mcp-client` row (`id: memory-fons-mnemosyne`) that starts the stdio server in the workspace. The bundle passes the workspace explicitly because dsh strips `DSH_*` and credential-like variables from the ambient environment:

```yaml
- insert:
    - id: memory-fons-mnemosyne
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: fons_mnemosyne
        transport: stdio
        command: npx
        args: ['-y', '--package', 'https://github.com/dirty1234dirty-dev/fons-mnemosyne/releases/download/v0.6.3/fons-mnemosyne-0.6.3.tgz', 'fons-mnemosyne-mcp']
        cwd: !!js process.env.USERPROFILE || process.env.HOME || process.cwd()
        env:
          FONS_MNEMOSYNE_WORKSPACE: !!js process.cwd()
        toolCallTimeoutMs: 120000
```

The server process runs from the home directory so a workspace package named `fons-mnemosyne` cannot shadow the `npx`-resolved server; the workspace is carried by `FONS_MNEMOSYNE_WORKSPACE`.

Key tools: `status`, `recover`, `context`, `search`, `checkpoint`, `record`, `memory`, `memories`, `catalog`, `forget`, `restore`, `code_history`, `code_restore`, `session_close`, `session_markdown`, plus document and product-memory tools. All 50 tools carry MCP annotations so approval prompts and read-only hints work.

## Manual install (no bundle)

```bash
npx dsh-fons-mnemosyne --print-patch
```

Merge the printed `insert` row into `$DSH_HOME/profiles/<profile>/cordis.patch.yml` (or `$DSH_HOME/cordis.patch.yml`). Keep existing rows and ids. Patches replace the whole config of a row with the same id.

### If `npx` is unavailable or the first start must be offline

Install the executable globally and replace the `command`/`args` lines:

```bash
npm install --global https://github.com/dirty1234dirty-dev/fons-mnemosyne/releases/download/v0.6.3/fons-mnemosyne-0.6.3.tgz
```

```yaml
        command: fons-mnemosyne-mcp
        args: []
```

Or point at a built copy directly:

```yaml
        command: node
        args: ['/absolute/path/to/fons-mnemosyne/dist/mcp.js']
```

## Recording model

| Host | Messages/tools/diffs |
|---|---|
| OpenCode | recorded automatically by the plugin |
| DSH (this bundle) | **not** recorded automatically; use `checkpoint` / `record` |

Memory is pull-only and relevance-gated: the model makes one small targeted lookup (600–1200 tokens) when resuming, editing existing work, asking about earlier decisions, or reading stored preferences/rules/facts, and skips memory for brand-new self-contained tasks. Never dump all memories or full transcripts. If a `work_type_switch` or `proactive_size` segment compaction appears (for example in a workspace shared with the OpenCode adapter or CLI), treat its summary as a pointer to its source event IDs and verify details before relying on it.

Recommended cadence: `status`; on a recall trigger, `recover { latest: true }` only if resuming an interrupted session and one focused `search`/`context`; `checkpoint` at decisions, plan changes, edit sets, large tool outputs, and before a topic/work-type switch or host compaction; `session_close` when the user ends the session. Timestamps and event IDs are written by the ledger — never by the model.

## Data and privacy

- Ledger: `<workspace>/.fons-mnemosyne` (override with `FONS_MNEMOSYNE_HOME`).
- No network calls, no telemetry, no external index.
- Time-range deletion is a dry run until `apply: true`; deletions are tombstoned and restorable with the manifest id.

## Uninstall

```bash
dsh plugin --profile default remove dsh-fons-mnemosyne
```

Remove the marked block from `AGENTS.md` if you no longer want the guidance. The ledger directory is yours to keep or delete.

## License

AGPL-3.0-only. Fons-Mnemosyne's is part of OLITHM.

Bundle repository: <https://github.com/dirty1234dirty-dev/dsh-fons-mnemosyne> · Core package: <https://github.com/dirty1234dirty-dev/fons-mnemosyne> · npm: <https://www.npmjs.com/package/dsh-fons-mnemosyne>
