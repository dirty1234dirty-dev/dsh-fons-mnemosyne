# dsh-fons-mnemosyne

為 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（`dsh`）打造的法恩斯記憶（Fons-Mnemosyne's）事件溯源專案記憶，以 dsh bundle 形式封裝。它掛載 Fons-Mnemosyne 的 MCP 伺服器，並安裝工作階段指引，告訴模型如何使用。

[English](README.md) | 繁體中文

- **本地優先。** 帳本位於 `<workspace>/.fons-mnemosyne`，資料不離開本機。
- **事件溯源。** 僅追加的 JSONL 帳本，產生 Markdown 視圖、檢查點與影子 Git 程式碼快照。
- **僅 MCP 整合。** dsh 取得記憶工具與 AGENTS 指引；dsh 不會自動錄製回合、推理、工具呼叫或差異，由模型主動記錄。

本儲存庫本身就是 bundle，根目錄宣告了 `dsh.bundle`，可以直接用 GitHub 網址安裝。另一個 `fons-mnemosyne` 儲存庫是核心記憶套件（CLI、HTTP API、SDK、MCP server），刻意不宣告 bundle，不能當作 dsh 外掛安裝。

## 需求

| 元件 | 版本 |
|---|---|
| DeepSeek Harness（`dsh`） | `>=0.2.0 <0.4.0`（開發者預覽） |
| Node.js | `>=22`（提供 `npx`） |
| `fons-mnemosyne` | 選用；bundle 會經 `npx` 從 GitHub Release tarball 啟動 `0.6.3` |

## 安裝

```bash
# 1. 將 bundle 加入 dsh profile，二選一：
dsh plugin --profile default add github:dirty1234dirty-dev/dsh-fons-mnemosyne
#   或從 npm 安裝目前已發佈的 0.1.x bundle：
dsh plugin --profile default add dsh-fons-mnemosyne

# 2. 在專案的 AGENTS.md 寫入工作階段指引
npx dsh-fons-mnemosyne /path/to/your/project
```

pnpm 會把 `github:` 規格解析到本儲存庫根目錄的套件，其中已宣告 `dsh.bundle`，不需要建置步驟。MCP 首次啟動會執行 `npx -y --package https://github.com/dirty1234dirty-dev/fons-mnemosyne/releases/download/v0.6.3/fons-mnemosyne-0.6.3.tgz fons-mnemosyne-mcp`，因此不需要全域安裝；之後的啟動會使用 npm 快取。若首次啟動必須離線，請從同一個 tarball 全域安裝執行檔（`npm install --global https://github.com/dirty1234dirty-dev/fons-mnemosyne/releases/download/v0.6.3/fons-mnemosyne-0.6.3.tgz`）並改用下方的備援列。

請不要指向核心儲存庫 `github.com/dirty1234dirty-dev/fons-mnemosyne`：它的根目錄是 `fons-mnemosyne` 核心套件，刻意沒有 `dsh.bundle` 宣告，dsh 會以「這個套件沒有宣告組合包」拒絕。

重新啟動 `dsh`，請它呼叫 `mcp__fons_mnemosyne__fons_mnemosyne_status`。請從專案目錄啟動 `dsh`：patch 以 `process.cwd()` 綁定工作區。伺服器會在首次工具探索時啟動；工具名稱形如 `mcp__fons_mnemosyne__<tool>`。

`dsh-fons-mnemosyne <workspace>` 只改寫 `AGENTS.md` 中標記區塊（`<!-- fons-mnemosyne:begin -->` … `<!-- fons-mnemosyne:end -->`），其餘內容不動；若 `npx` 不在 `PATH` 上會提示。

## Bundle 註冊的內容

一列 `@deepseek-ai/dsh-mcp-client`（`id: memory-fons-mnemosyne`），在工作區啟動 stdio 伺服器。由於 dsh 會從環境中剝除 `DSH_*` 與疑似憑證的變數，bundle 明確傳入工作區路徑：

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

伺服器程序從家目錄執行，避免工作區中名為 `fons-mnemosyne` 的套件遮蔽 `npx` 解析出的伺服器；工作區由 `FONS_MNEMOSYNE_WORKSPACE` 傳入。

主要工具：`status`、`recover`、`context`、`search`、`checkpoint`、`record`、`memory`、`memories`、`catalog`、`forget`、`restore`、`code_history`、`code_restore`、`session_close`、`session_markdown`，以及文件與產品記憶工具。全部 50 個工具都帶 MCP 註解，核准提示與唯讀提示可正常運作。

## 手動安裝（不使用 bundle）

```bash
npx dsh-fons-mnemosyne --print-patch
```

把印出的 `insert` 列合併到 `$DSH_HOME/profiles/<profile>/cordis.patch.yml`（或 `$DSH_HOME/cordis.patch.yml`）。保留既有列與 id；同 id 的 patch 會整列取代設定。

### `npx` 無法使用或首次啟動必須離線時

全域安裝執行檔，並將 `command`/`args` 改成：

```bash
npm install --global https://github.com/dirty1234dirty-dev/fons-mnemosyne/releases/download/v0.6.3/fons-mnemosyne-0.6.3.tgz
```

```yaml
        command: fons-mnemosyne-mcp
        args: []
```

或直接指向已建置的檔案：

```yaml
        command: node
        args: ['/absolute/path/to/fons-mnemosyne/dist/mcp.js']
```

## 錄製模型

| 宿主 | 訊息／工具／差異 |
|---|---|
| OpenCode | 由外掛自動錄製 |
| dsh（本 bundle） | **不會**自動錄製；使用 `checkpoint` / `record` |

記憶採用拉取式且依相關性閘控：模型在續接工作、編輯既有工作、詢問先前決策，或讀取已儲存的偏好／規則／事實時，只做一次小型精準查詢（600–1200 tokens）；全新且自足的任務則跳過記憶。切勿傾倒全部記憶或完整逐字稿。若出現 `work_type_switch` 或 `proactive_size` 分段壓縮摘要（例如與 OpenCode 轉接器或 CLI 共用的工作區），將其視為指向來源事件 ID 的指標，依賴前先核對細節。

建議節奏：`status`；符合召回觸發條件時，僅在續接中斷的工作階段使用 `recover { latest: true }`，並做一次聚焦的 `search`／`context`；在決策、計畫變更、編輯集、大型工具輸出，以及切換主題／工作類型或宿主壓縮前呼叫 `checkpoint`；使用者結束工作階段時呼叫 `session_close`。時間戳與事件 ID 由帳本寫入，模型不得自行編造。

## 資料與隱私

- 帳本：`<workspace>/.fons-mnemosyne`（可用 `FONS_MNEMOSYNE_HOME` 覆寫）。
- 無網路呼叫、無遙測、無外部索引。
- 時間範圍刪除在 `apply: true` 前皆為試運行；刪除會留下墓碑，可用 manifest id 還原。

## 移除

```bash
dsh plugin --profile default remove dsh-fons-mnemosyne
```

不再需要指引時，可刪除 `AGENTS.md` 中的標記區塊。帳本目錄由你自行保留或刪除。

## 授權

AGPL-3.0-only。Fons-Mnemosyne's 為 OLITHM 的一部分。

Bundle 儲存庫：<https://github.com/dirty1234dirty-dev/dsh-fons-mnemosyne> · 核心套件：<https://github.com/dirty1234dirty-dev/fons-mnemosyne> · npm：<https://www.npmjs.com/package/dsh-fons-mnemosyne>
