# CUI Member Skill

本專案提供了一套自動化工具與工作流（Skills），旨在將 **[小翠時政財經](https://www.youtube.com/@cui_news)**（包含「會員直播」與「每日要聞」）、**[美投侃新聞](https://www.youtube.com/@MeiTouNews)** 以及 **[美投講美股](https://www.youtube.com/@MeiTouJun)**（每週日更新）的 YouTube 影片音訊下載、轉譯為文字，並透過 AI Agent（如 Claude、GitHub Copilot、Codex 或 Antigravity）進行各自的重點摘要與投資分析，最後將各頻道的觀點進行異同對比與歸檔。

## 專案設計理念

- **AI Agent 優先 (Agent-centric)**：功能被封裝為一系列的 Scripts (Skills)，設計初衷是交由 AI Agent 閱讀 `AGENTS.md` 後自動呼叫與執行，而非完全依賴人類手動輸入指令。
- **環境隔離**：所有 Python 腳本皆使用 `uv` 管理內聯依賴（Inline dependencies），確保不污染系統全域環境。
- **靈活的模型切換**：文字轉譯功能（Whisper）支援本地端運算與雲端 API（OpenAI, Azure）。詳細規格因 OS 不同，請見下方各平台設定說明。

---

## 斜線指令（Slash Commands）一覽

將以下指令直接貼給 AI Agent（如本聊天視窗），Agent 將自動完成對應步驟。

> **請注意**：所有指令皆以 `.agents/skills/` 下的技能名稱（kebab-case）呼叫，請將底線 `_` 改為連字號 `-`（例如 `/catch_up` → `/catch-up`、`/sync_gist` → `/sync-gist`）。GitHub Copilot、Antigravity、Codex 等支援 Agent Skills 開放標準的 Agent 皆會自動讀取此目錄。

| 指令 | 功能 | 必要輸入 |
|------|------|----------|
| `/scan_cui` | 自動檢查小翠最新直播，若未處理則觸發下載與分析 | （無） |
| `/scan_meitou_news` | 自動檢查美投侃新聞最新影片，若未處理則觸發下載與分析 | （無） |
| `/scan_meitou_stock` | 自動檢查美投講美股最新影片（每週日更新），若未處理則觸發下載與分析 | （無） |
| `/process` | **總管排程 (Orchestrator)**：自動掃描三頻道，若有新影片則執行分析，並進行觀點對比與同步 | （無） |
| `/catch_up [mode]` | **批次補齊（僅限手動）**：找出三頻道所有未下載影片，依美東日期分組，逐組完成下載→摘要→對比，最後僅對最新一組同步。`mode` 可為 `proceed`（自動處理）或 `stop`（僅列出，預設） | （選填）`proceed` / `stop` |
| `/download <YouTube URL>` | Step 1: 下載音訊與元數據 | YouTube URL |
| `/organize <mp3路徑>` | Step 2: AI 依 `channel` 欄位判斷類型，建立目錄並移動檔案 | `.mp3` 檔案路徑 |
| `/transcribe <mp3路徑>` | Step 3: 語音轉文字，產生 `.txt` 文字稿 | `.mp3` 檔案路徑 |
| `/summarize <txt路徑>` | Step 4: 讀取文字稿，輸出繁體中文投資分析報告 `summary.md` | `.txt` 檔案路徑 |
| `/compare` | Step 5: 依最新內容類型動態選擇主比較對象，產生觀點對比與異同分析（`每日新聞綜述`） | （無） |
| `/sync_gist` | Step 6: 將各分類最新的筆記自動同步至 GitHub Gist（維持單一最新檔案，清理舊檔） | （無） |
| `/archive` | Step 7: 掃描 `./archive` 配下的 Git 專案並同步文件（安全起見需手動 Push） | （無） |
| `/pull_from_archive`| Step 8: 從存檔提取（反向操作，將 archive 專案內容提取回本地端，僅限手動執行） | （無） |
| `/clean_up [force/yes]` | 特殊任務: 統計 `docs/` 下非 `.md` 檔案及專案根目錄下 `.mp3`／`.mp4` 的數量與合計大小（保留 `.gitkeep`、`.keep`）；`force` 或 `yes` 會略過確認並強制刪除，預設不刪除（僅限手動執行） | （選填）`force` / `yes` |
| `/hit_rate` | 特殊任務: 計算兩位分析師的預言命中率（消耗較多 Context，僅限手動執行） 【Preview】 | （無） |
| `/stock_eval` | 特殊任務: 以小翠 EP39「股價 = EPS × PE」框架並補強內部人/機構/經營陣容等視角，客觀評價指定公司/代碼（預設輸出 Gemini 提示詞，亦可由 Agent 分析；僅限手動執行） | 公司名稱或股票代碼 |

---

## 🛠️ 技術工作流與生成方式

本專案所有的分析筆記皆由自動化工作流生成，目前的完整執行架構如下：

```mermaid
graph TD
    %% 節點定義
    Orchestrator["總管排程 /process\n自動掃描三頻道"]

    subgraph 頻道掃描
        ScanCui["/scan_cui\n小翠時政財經"]
        ScanNews["/scan_meitou_news\n美投侃新聞"]
        ScanStock["/scan_meitou_stock\n美投講美股（每週日）"]
    end

    subgraph 影片處理管線
        Download("Step 1: download_audio.py\n下載音訊與元數據")
        Organize("Step 2: organize\n依 channel 欄位歸檔至對應頻道/日期")
        Transcribe("Step 3: transcribe.py\nWhisper-MLX 語音轉譯")
        Summarize("Step 4: AI 摘要分析\n套用 keywords.md 糾錯與結構化輸出")
    end

    subgraph 綜述與發佈
        Compare("Step 5: 觀點對比\n依最新類型切換主比較對象\n產生每日新聞綜述")
        SyncGist("Step 6: sync_gist.py\n同步至 GitHub Gist")
        SyncArchive("Step 7: sync_archive.py\n提交至本地 Archive 專案")
    end

    %% 流程線
    Orchestrator --> ScanCui
    Orchestrator --> ScanNews
    Orchestrator --> ScanStock
    ScanCui -->|掃描到新影片| Download
    ScanNews -->|掃描到新影片| Download
    ScanStock -->|掃描到新影片| Download
    Download --> Organize
    Organize --> Transcribe
    Transcribe --> Summarize

    Summarize -->|"完成所有頻道處理"| Compare
    Compare --> SyncGist
    SyncGist --> SyncArchive
```

---

## 前置需求與安裝

> ⚠️ **Mac 版** 與 **Windows 版** 的設定有所不同，請根據您的系統參考下方對應章節。

### AI Agent 執行環境與依賴檢查

為了確保 AI Agent 能順利且安全地執行腳本，本專案在執行後續處理前會進行以下的依賴檢查。若缺乏相關依賴，Agent 將中斷執行並提示您安裝：

- **Mac 環境**：僅以 `USE_CONTAINER` 判斷是否使用容器；`USE_CUDA` 會被忽略，且 `WHISPER_MODE`（包含 `local`）不會自動強制使用容器。若判定為不使用容器且偵測到未安裝 `uv`，將停止執行。請參考 [uv 官方 GitHub](https://github.com/astral-sh/uv) 進行安裝。
- **Windows 環境**：
  - 當 `USE_CONTAINER` 為 Truthy、或 `USE_CUDA` 為 Truthy、或 `WHISPER_MODE` 為 `local` 時：必須使用容器。若未偵測到 `CONTAINER_RUNTIME` 所指定的容器工具（`docker` 或 `podman`），將停止執行並促請安裝。
  - 當 `USE_CONTAINER` 為 Falsy（且不滿足強制使用容器的條件）時：不使用容器。若偵測到未安裝 `uv`，將停止執行。請參考 [uv 官方 GitHub](https://github.com/astral-sh/uv) 進行安裝。

---

## 🍎 Mac 版設定（適用 Apple Silicon M3 或以上）

### 1. 安裝系統工具

```bash
# 使用 Homebrew 進行安裝
brew install yt-dlp ffmpeg uv
```

### 2. 同步 Python 專案與依賴套件

本專案已使用 `uv` 進行專案初始化與套件管理 (`pyproject.toml` / `uv.lock`)。
取得專案後，請在專案根目錄下執行以下指令以安裝並同步所需的 Python 依賴套件（如 `mlx-whisper`、`openai`、`requests` 等）：

```bash
uv sync
```

*註：`uv sync` 會自動建立 `.venv` 虛擬環境並完成所有套件安裝。*

### 3. 準備 Cookies 檔案（下載會員限定影片）

要下載會員專屬內容，需要將瀏覽器的 Cookies 傳遞給 yt-dlp。
基於目前的設定，**系統會自動嘗試從您的瀏覽器（預設為 Chrome）讀取 Cookies**，因此通常情況下您**不需手動匯出 Cookies**，即可直接執行腳本下載。

若您使用的是其他瀏覽器，請在 `.env` 檔案中修改 `COOKIES_BROWSER` 變數：
```bash
# .env 檔案
COOKIES_BROWSER=firefox  # 支援 chrome, firefox, edge, safari 等
```

#### 特殊情況：手動匯出 Cookies

只有當自動讀取 Cookies 失敗，或是您基於隱私/環境限制不希望 yt-dlp 直接存取瀏覽器資料時，才需要手動匯出 Cookies。
詳細的 Cookies 取得方式，請參考 [yt-dlp 官方文件說明](https://github.com/yt-dlp/yt-dlp/wiki/Extractors#exporting-youtube-cookies)。

- **Firefox**：使用 [cookies.txt](https://addons.mozilla.org/en-US/firefox/addon/cookies-txt/) 擴充功能
- **Chrome**：使用 [Get cookies.txt LOCALLY](https://chrome.google.com/webstore/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc) 擴充功能
  - ⚠️ 注意：「Get cookies.txt」（不含 "LOCALLY" 的版本）曾**被舉報為惡意軟體**，請絕對不要安裝。務必使用帶有 "**LOCALLY**" 字樣的版本。

請將匯出的檔案放置於 `./cookies.txt`（根據 `.env` 中的 `COOKIES_PATH` 設定）。
*請注意：Cookies 檔案包含敏感的登入資訊，絕對不要提交（Commit）到 Git 中（已在 `.gitignore` 排除）。*

### 4. 設定環境變數

```bash
cp .env.example .env
```

可以在 `.env` 中設定的主要參數：

| 變數名稱 | 說明 | 預設值 |
|--------|------|-----------|
| `WHISPER_MODE` | 轉譯模式（`local` / `openai` / `azure`） | `local` |
| `WHISPER_MODEL` | 本地端模式時的模型名稱 | `mlx-community/whisper-medium-mlx-8bit` |
| `COOKIES_PATH` | Cookies 檔案的存放路徑 | `./cookies.txt` |
| `COOKIES_BROWSER`| 從指定瀏覽器自動讀取 Cookies（**Mac 專用**，如 `firefox`, `chrome`）| （未設定） |
| `OPENAI_API_KEY` | 使用 OpenAI API 模式時為必填 | — |
| `GITHUB_TOKEN` | 同步 Gist 專用（需包含 `gist` 權限） | — |
| `GIST_ID` | 同步 Gist 專用（目標 Gist 的 ID） | — |

> ⚠️ **注意 (API 限制)**：當 `WHISPER_MODE` 設定為 `azure`（或 `openai`）時，受限於官方 API 規格，**音訊檔案大小不得超過 25MB**。對於超過此大小的影片（例如長篇直播），請務必切換為 `local` 模式進行轉譯。

### 5. 關於 Mac 的本地端轉譯模型

在 Mac（Apple Silicon）上，可以利用 **MLX 框架** 進行高速轉譯。

| 模型 | 精準度 | 處理時間預估 | 推薦用途 |
|--------|------|----------------|----------|
| `mlx-community/whisper-medium-mlx-8bit` | 普通至良好 | **預設**。30分鐘影片約需數分鐘 | 日常一般用途 |
| `mlx-community/whisper-large-v3-mlx` | 最高精準度 | **可能需要 30 分鐘以上** | 僅在極需高精準度時使用 |

> ⚠️ `whisper-large-v3-mlx` 雖然精準度高，但對於長度超過 30 分鐘的影片，**轉譯過程可能會耗時超過 30 分鐘**，請在時間充裕時再使用。

若要更換模型，請編輯 `.env` 檔案：

```bash
# .env
WHISPER_MODEL=mlx-community/whisper-large-v3-mlx
```

對於非 Apple Silicon 的 Mac（Intel Mac），系統將自動降級使用 CPU 版本的 `faster-whisper`（預設為 medium 模型）。

---

## 🪟 Windows 版設定（完全容器化支援 Docker / Podman）

Windows 版本支援**容器化**架構。當啟用容器時（例如預設的 `WHISPER_MODE=local`，或設定 `USE_CONTAINER` / `USE_CUDA` 為 Truthy 時），不需要在主機上安裝 Python、uv、yt-dlp 或 ffmpeg，只需準備好容器環境即可。
若您設定 `USE_CONTAINER=false` 且不滿足上述強制容器條件，系統將直接於本機執行腳本。此時您必須在主機上安裝 `uv`（請參考 [uv 官方 GitHub](https://github.com/astral-sh/uv)）、`yt-dlp` 與 `ffmpeg`（可透過 `winget install --id=Gyan.FFmpeg -e` 安裝），操作方式與 Mac 版類似。

### 1. 安裝必要工具

- 請安裝 [Docker Desktop](https://www.docker.com/products/docker-desktop/) 或 [Podman Desktop](https://podman-desktop.io/)。
  - 有 NVIDIA GPU 的環境請另行安裝 NVIDIA Container Toolkit 以支援 CUDA 加速。
- 所有 Python 工具皆在容器內執行，**主機無需安裝 Python、uv、yt-dlp 或 ffmpeg**。
  - *註：若選擇本機執行模式，ffmpeg 可透過執行 `winget install --id=Gyan.FFmpeg -e` 快速安裝。*

### 2. 準備 Cookies 檔案（下載會員限定影片）

由於容器化環境無法直接讀取本機瀏覽器的 Cookies，要下載會員專屬內容，**必須手動匯出 Cookies**。
詳細的 Cookies 取得方式，請參考 [yt-dlp 官方文件說明](https://github.com/yt-dlp/yt-dlp/wiki/Extractors#exporting-youtube-cookies)。

- **Firefox**：使用 [cookies.txt](https://addons.mozilla.org/en-US/firefox/addon/cookies-txt/) 擴充功能
- **Chrome**：使用 [Get cookies.txt LOCALLY](https://chrome.google.com/webstore/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc) 擴充功能

請將匯出的檔案命名為 `cookies.txt`，並放置於專案根目錄下。
> ⚠️ **注意換行字元**：請確保換行字元為 **CRLF (`\r\n`)** 或 LF，格式錯誤可能會發生 `HTTP Error 400: Bad Request`。

### 3. 設定環境變數並啟動容器

```bash
copy .env.example .env
```

在 `.env` 中設定主要參數後，於 PowerShell 中執行以下指令。`load-env.ps1` 會將 `.env` 載入為環境變數（相當於 bash 的 `set -a; . .env; set +a`），並依 `USE_CUDA` 自動選擇正確的 Compose 檔與容器名稱：

```powershell
# .env 載入與環境初始化（每次開新 PowerShell 視窗時執行）
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass; . scripts/load-env.ps1

# 容器啟動（初次或設定變更後需加 --build）
& $env:CONTAINER_RUNTIME compose -f $env:CUI_COMPOSE_FILE up -d
```

`USE_CUDA=false`（預設）→ 使用 `Dockerfile.cpu` + `docker-compose.cpu.yml`（容器名：`cui-tools-cpu`）  
`USE_CUDA=true` → 使用 `Dockerfile`（CUDA）+ `docker-compose.cuda.yml`（容器名：`cui-tools-cuda`）

可以在 `.env` 中設定的主要參數：

| 變數名稱 | 說明 | 預設值 |
|--------|------|------|
| `WHISPER_MODE` | 轉譯模式（`local` / `openai` / `azure`） | `local` |
| `CONTAINER_RUNTIME` | 容器工具（`docker` 或 `podman`） | `docker` |
| `USE_CUDA` | NVIDIA GPU 加速（`true` / `false`） | `false` |
| `COOKIES_PATH` | 會員限定影片用 Cookies 檔案路徑 | `./cookies.txt` |
| `OPENAI_API_KEY` | OpenAI API 模式時必填 | — |
| `AZURE_OPENAI_API_KEY` | Azure OpenAI API 模式時必填 | — |
| `GITHUB_TOKEN` | 同步 Gist 專用（需 `gist` 權限） | — |
| `GIST_ID` | 同步 Gist 專用 | — |

> ⚠️ **注意 (API 限制)**：`WHISPER_MODE=azure`（或 `openai`）時，音訊檔案大小不得超過 25MB。超過此大小的影片請切換為 `local` 模式。

### 4. 在容器內執行腳本

執行 `load-env.ps1` 後，可以以下形式執行各腳本：

```powershell
& $env:CONTAINER_RUNTIME exec $env:CUI_CONTAINER uv run skills/transcribe.py docs/your-dir/audio.mp3
```

---

## 使用方法 (Workflow)

**最推薦的方式是直接使用 `/process` 指令，讓 AI Agent 自動檢查雙頻道並處理所有流程。**

若需一次補齊「多部」或「跨多日」漏抓的影片，請改用 `/catch_up`（詳見下方「批次補齊」）。

### 手動執行步驟（供參考）

> **⚠️ 注意**：以下指令以 Mac 版 (`uv run`) 為例。Windows 版請先執行 `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass; . scripts/load-env.ps1`，之後將所有 `uv run` 指令替換為 `& $env:CONTAINER_RUNTIME exec $env:CUI_CONTAINER uv run`。

**Step 1: 下載音訊**
```bash
uv run skills/download_audio.py "https://www.youtube.com/watch?v=YOUR_VIDEO_ID"
# 會員限定影片需先準備 cookies.txt（Mac 可設定 COOKIES_BROWSER；Windows 容器環境請使用 COOKIES_PATH）
```

**Step 2: 建立分類目錄並移動檔案**（交由 AI Agent 自動判斷）
```
./docs/<Channel>/<VideoType>/<Date>/  例如: ./docs/小翠時政財經/會員直播/20260717/
```

**Step 3: 語音轉文字**
```bash
uv run skills/transcribe.py "./docs/小翠時政財經/會員直播/20260717/audio_file.mp3"
```

**Step 4: 摘要與分析**
依照 `.agents/skills/summarize/SKILL.md` 的提示詞，讓 AI Agent 讀取 `.txt` 並生成 `summary.md` 報告。

**Step 5: 觀點對比分析 (每日新聞綜述)**
根據 `.agents/skills/compare/SKILL.md` 的指示，AI Agent 會以「每日要聞」與「美投侃新聞」的最新摘要進行對比（週更的「會員直播」「美投講美股」不納入），並參考對比日期前最多 5 份、14 天以內的近期綜述觀察趨勢，產生對比分析報告；若兩者皆無 2 天以內的更新或已輸出過，則略過。

**Step 6: 同步至 Gist (選擇性)**
將各分類的最新分析報告與每日新聞綜述上傳至 Gist，自動覆蓋並清理舊檔以維持頁面整潔。
```bash
uv run skills/sync_gist.py
```
> 💡 **如何取得 GitHub Token 與 Gist ID？**
> 1. **GitHub Token**：前往 GitHub [Personal Access Tokens (classic)](https://github.com/settings/tokens) 頁面，點擊 `Generate new token (classic)`，填寫名稱並**務必勾選 `gist` 權限**，生成後將其填入 `.env`。
> 2. **Gist ID**：前往 [GitHub Gist](https://gist.github.com/)，隨意建立一個新的 Gist。建立完成後，網址列中 `https://gist.github.com/您的帳號/` 後方的一長串英數代碼即為 `GIST_ID`。

**Step 7: 同步至存檔 (Sync to Archive)**
若在 `./archive` 目錄下存在您的 Git 存檔專案（任意名稱的目錄），此腳本會自動將最新的 `docs/**/*.md` 拷貝至專案內，並自動執行 `git add` 與 `git commit`。
⚠️ **安全性提示**：為避免在 Docker 容器內掛載 SSH 私鑰帶來潛在的資安風險，本腳本**不會**自動執行 `git push`。請於腳本執行完畢後，手動在主機端推送至 GitHub。
```bash
uv run skills/sync_archive.py
```

**Step 8: 從存檔提取 (Pull from Archive)**
手動將存檔的內容提取回本機的 `docs` 與 `logs` 目錄（不覆蓋現有檔案），此為 Step 7 的反向操作。此指令僅限手動使用。
```bash
uv run skills/pull_from_archive.py
```

**特殊任務: 計算預言命中率 (Hit Rate Analysis) 【Preview】**
預設每月月底執行。以「前次命中率報告的分析範圍之後」與「執行日往前 1 個月內」兩者中較短的期間為對象，讀取 `docs/每日新聞綜述/` 期間內的對比報告（期間內需至少 5 份），對兩位分析師的預言命中率進行量化與質性分析，並輸出具體命中/未命中實例。結果將儲存至 `docs/預言命中率分析/`。
> 由於會一次性載入大量文字稿，將消耗較多 Context Token，此指令僅限**手動執行**，未包含在自動排程中。

---

## 批次補齊 (Catch-up / `/catch_up`)

`/catch_up` 用於**手動補處理**：一次找出三個頻道（小翠時政財經、美投侃新聞、美投講美股）**所有尚未下載**的影片，依「**美國東部時間（America/New_York）**」的日期分組，並可選擇是否一路自動處理到「每日新聞綜述」與同步。

**行為與參數（`mode`）**
| 參數 | 行為 |
|------|------|
| （未提供） | 先列出未下載清單，接著**主動詢問**是否繼續。使用者無回覆時採預設動作（停止）。 |
| `stop` / `list` | 只列出清單即停止（**預設**）。 |
| `proceed` / `auto` | 列出清單後自動逐組處理並完成最終同步。 |

**處理流程**
1. 執行 `list_new_videos.py` 掃描三頻道並以 `logs/download.log` 過濾已下載者，取得每部影片的美東時間後**依日期分組（由舊到新）**。
2. 依 `mode` 決定停止或繼續。
3. **逐組（由舊到新）** 對每部影片執行下載→整理→轉譯→摘要（Step 1–4），每組完成後執行一次 `/compare`（Step 5）產生該日綜述。
4. 全部組別處理完畢後，**僅對最新一組**執行一次 `/sync_gist`（Step 6）與 `/archive`（Step 7）。

```bash
# 僅列出未下載影片（預設，不處理）
# 直接向 AI Agent 下達：/catch_up  或  /catch_up stop

# 列出後自動逐組處理並同步
# 直接向 AI Agent 下達：/catch_up proceed
```

> **與 `/process` 的區別**：`/process` 為每日增量排程，僅抓每頻道**最新一部**影片；`/catch_up` 則可抓**多部、跨多日**並依美東日期分組逐組產生綜述，**僅供手動執行**。兩者定位不同，維持獨立、不合併。


---

## 專案結構

```
cui-member-skill/
├── AGENTS.md                  # 給 AI Agent 閱讀的自動化操作手冊
├── README.md                  # 本文件
├── pyproject.toml             # uv 專案設定與 Python 依賴定義
├── uv.lock                    # 依賴版本鎖定檔
├── .env.example               # 環境變數設定範本
├── .gitignore
├── Dockerfile                 # Windows CUDA 版容器映像定義檔
├── Dockerfile.cpu             # Windows CPU 版容器映像定義檔
├── docker-compose.cuda.yml    # Windows NVIDIA GPU (CUDA) 專用
├── docker-compose.cpu.yml     # Windows CPU 專用（完整獨立設定）
├── scripts/
│   └── load-env.ps1           # .env → 環境變數展開 + CUDA/CPU 容器自動選擇（PowerShell）
├── skills/                    # 自動化技能腳本
│   ├── download_audio.py      # 音訊與中繼數據的下載
│   ├── get_latest_video.py    # 取得頻道最新影片（支援 --limit 與 --with-time 美東時間）
│   ├── list_new_videos.py     # 批次掃描三頻道未下載影片，依美東日期分組（供 /catch_up 使用）
│   ├── log_download.py        # 下載紀錄查驗與寫入工具
│   ├── transcribe.py          # 語音轉文字（支援 Local/OpenAI/Azure，自動判別 CPU/GPU）
│   ├── sync_gist.py           # 同步 Gist 的腳本
│   ├── sync_archive.py        # 本地 Git 專案同步（歸檔）腳本
│   └── clean_up.py            # 清理 docs 下非 .md 檔案與根目錄 .mp3/.mp4（預設僅統計，不刪除）
├── .agents/skills/            # Agent Skills（各指令提示詞，<name>/SKILL.md；Copilot / Antigravity / Codex 共用）
│   ├── process/               # 一鍵總管排程
│   ├── catch-up/              # 批次補齊未下載影片（依美東日期分組，僅限手動）
│   ├── scan-cui/ · scan-meitou-news/ · scan-meitou-stock/
│   ├── download/ · organize/ · transcribe/
│   ├── summarize/             # 摘要與分析（含分析指令與輸出格式）
│   ├── compare/               # 觀點對比分析（每日要聞 × 美投侃新聞）
│   ├── hit-rate/              # 計算預言命中率 【Preview】
│   ├── stock-eval/            # 個股客觀評價（Gemini 提示詞／Agent 分析）
│   ├── sync-gist/ · archive/ · pull-from-archive/
│   └── clean-up/              # 清理 docs 下非 .md 檔案與根目錄 .mp3/.mp4（僅限手動）
├── docs/                      # 輸出目錄（按影片類型/日期分類存放）
└── cookies.txt                # Cookies 檔案（已在 Git 中忽略）
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
