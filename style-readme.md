# readme 寫作規範

> 適用：產出專案 `readme.md` 時，作為章節結構與最低內容要求的檢查清單。
> 排版細節（標題層級、程式碼區塊、表格、內文樣式等）統一參見 [style-markdown.md](style-markdown.md)。
>
> 本文件定義專案 `readme.md` 必須涵蓋的章節結構與最低內容要求。

---

## 通用章節

以下章節所有類型的專案 `readme.md` 都必須包含。

> **指令區塊規則**：任何包含 shell 指令區塊的章節（前置準備、建置、啟動、測試、疑難排解等），
> 每個指令區塊後必須緊接一行參考腳本：
> ```
> > 📄 參考腳本：`scripts/XX-name.sh`（可直接 `bash scripts/XX-name.sh` 執行）
> ```
> 格式細節參見 [style-markdown.md](style-markdown.md) 第 3.3 節。

### 1. 專案概述

| 項目 | 說明 |
|------|------|
| 定位 | 一句話描述專案用途 |
| 架構圖 | 若涉及多組件，以 Mermaid flowchart 呈現（參見 style-markdown.md 第 7 節） |
| 硬體需求 | OS 版本、CPU 架構、RAM、儲存空間 |
| 軟體需求 | 關鍵依賴版本（依部署類型補充，見下方各節） |

### 2. 前置準備

- **環境檢查**：基線資訊收集（OS、kernel、`uname -m`、磁碟、RAM）
- **系統配置**：硬體相關設定（如效能模式、kernel 參數、記憶體配置），指令需可複製執行
- **依賴安裝**：套件管理器安裝指令、版本要求、安裝後驗證方式

### 3. 建置

- **建置指令**：從乾淨環境到產出完整可執行 artifact 的完整步驟
- **產出說明**：建置完成後的產物（binary、映像、venv、模型檔案等）與其位置
- **依類型補充**：見下方各類型章節

### 4. 啟動

- **啟動指令**：如何啟動服務/程式
- **參數說明**：必要的參數、環境變數
- **驗證啟動成功**：如何確認服務已正常運行（`docker ps`、`curl`、`systemctl status` 等）

### 5. 測試

- **測試指令**：驗證功能正常的最小可執行測試
- **預期輸出**：測試成功應有的輸出範例
- **快速驗證**：若可行，提供不依賴外部資源的 smoke test

### 6. 效能數據

以表格呈現，至少包含：
- 產出大小（binary 大小、映像大小、模型大小）
- 資源用量（RAM、GPU 記憶體）
- 執行速度（吞吐量、延遲、編譯時間）

### 7. 疑難排解

每項問題使用 style-markdown.md 第 5.2 節的定義清單格式：

```
- **何時發生**：觸發情境
- **原因**：根因分析
- **解法**：具體指令
```

### 8. 安裝與移除

- **安裝**：`scripts/<type>/install.sh` 的使用方式與前置條件
- **移除**：`scripts/<type>/uninstall.sh` 的使用方式與清理範圍
- **重建驗證**：如何從零重建（清除產出 → 依本文重建 → 再次通過測試）

### 9. 檔案結構

以純文字 tree 呈現專案目錄佈局，每個目錄/檔案附註用途。

---

## 類型特有章節

依專案的部署類型，`readme.md` 需額外包含以下內容。

### Binary 類型（porting-bin）

| 章節 | 必須包含 |
|------|---------|
| 前置準備 | 編譯工具鏈版本（gcc/g++/cmake）、依賴庫清單（`ldconfig -p`） |
| 建置 | `configure` / `make` 指令、安裝路徑（`/opt/<project>/`） |
| 啟動 | 執行期環境變數：`LD_LIBRARY_PATH`、`PATH` 設定方式 |
| 安裝與移除 | `scripts/bin/install.sh` 與 `scripts/bin/uninstall.sh` 用法 |

### Docker 類型（porting-docker）

| 章節 | 必須包含 |
|------|---------|
| 前置準備 | Docker 版本、nvidia-container-runtime 狀態、GPU 驅動版本 |
| 建置 | `docker build` 指令、基礎映像來源 |
|    | Image ↔ Container 對照表（名稱、port、用途） |
| 啟動 | `docker compose up` 或 `docker run` 指令 |
|    | 容器參數：volume 掛載路徑、environment 變數、ports 對映、devices 傳入 |
|    | 跨類型產出相依：若容器依賴 binary / Python / 模型產出，列出建置順序 |
| 安裝與移除 | `scripts/docker/install.sh`、`start.sh`、`stop.sh`、`logs.sh`、`uninstall.sh` 用法 |

### Python 類型（porting-python）

| 章節 | 必須包含 |
|------|---------|
| 前置準備 | Python 版本、pip 可用性 |
| 建置 | `python3 -m venv` 建立指令、`pip install -r requirements.txt` |
|    | `requirements.txt`（含確切版本號 `package==X.Y.Z`） |
| 安裝與移除 | `scripts/py/install.sh` 與 `scripts/py/uninstall.sh` 用法 |

### AI 模型類型（porting-model）

| 章節 | 必須包含 |
|------|---------|
| 前置準備 | GPU 型號與驅動、CUDA 版本、可用 GPU 記憶體、推理引擎版本 |
|    | **系統效能配置**：記憶體清空方式、記憶體重整方式、處理器效能極大化指令 |
| 建置/下載 | 模型下載來源（URL / HuggingFace repo）、檔案清單與大小 |
|    | 量化格式（如 IQ4_XS、q4_k）、SHA256 checksum（若有） |
|    | 格式轉換步驟（PyTorch → ONNX → TensorRT / GGUF，若需要） |
| 啟動 | 推理引擎啟動指令、GPU 記憶體需求（單模型 / 多模型） |
|    | **Docker 作法**：`docker-compose.yml` GPU 資源宣告、volume 掛載路徑 |
|    | **獨立作法**：推理引擎依賴（Python venv / binary） |
| 測試 | warm-up inference 步驟、預期輸出 shape |
| 安裝與移除 | `scripts/model/install.sh` 與 `scripts/model/uninstall.sh` 用法 |
|    | install.sh 必須在載入模型前自動執行系統效能配置步驟 |

### 其它類型（porting-misc）

| 章節 | 必須包含 |
|------|---------|
| 前置準備 | 目標服務狀態（`systemctl status`）、設定檔目錄結構、權限需求 |
| 建置/部署 | 各設定檔的目標路徑、備份策略（`cp <file> <file>.bak.YYYYMMDD`） |
| 啟動 | 是否需 reload/restart 服務（預設不自動生效，由使用者決定） |
| 安裝與移除 | `scripts/cfg/install.sh` 與 `scripts/cfg/uninstall.sh` 用法 |

---

## 交叉引用

若專案跨多個部署類型，`readme.md` 中需明確標示章節歸屬：

```markdown
## 建置

### Binary 產出
（參見 porting-bin 規則）

### Docker 映像
（參見 porting-docker 規則）
```

並在「檔案結構」中將 `scripts/` 依類型分開陳列。
