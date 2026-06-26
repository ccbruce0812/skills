# Markdown 排版規範

> 適用：撰寫任何 markdown 文件時的排版規則。
> 涵蓋標題層級、程式碼區塊、表格、清單、內文樣式等格式。

---

## 1. 標題層級

| 層級 | 語法 | 用途 | 範例 |
|------|------|------|------|
| H1 | `#` | 文件標題（全文件只有一個） | `# Cosmos-Reason2 + moondream2 + YOLO GGUF 容器化推論平台` |
| H2 | `##` | 主要章節 | `## 前置準備`、`## 模型下載`、`## 疑難排解` |
| H3 | `### N.` | 章節內子項目，**一律帶數字編號** | `### 1. 架構`、`### 2. 系統配置` |
| H4 | `####` | 保留，目前未使用 | — |

規則：
- H1 只出現一次，為文件標題。
- H2 為頂層章節，之間空一行。
- H3 一律使用 `### N. 標題` 格式（N 從 1 開始，逐章節獨立編號）。
- H2 與其第一個 H3 之間可以有一段說明文字。

---

## 2. 章節順序

全文件依此邏輯排列：

```
平台概述 → 前置準備 → 模型/資源下載 → 建置 → 啟動 → 測試 → 效能數據 → 疑難排解 → 檔案結構
```

---

## 3. 程式碼區塊

### 3.1 語言標籤

| 內容 | 標籤 |
|------|------|
| Shell / bash | ` ```bash ` |
| Mermaid 圖 | ` ```mermaid ` |
| 純文字（如檔案樹） | ` ``` `（不加語言） |

### 3.2 區塊內註解

- 用 `#` 開頭，後接中文說明。
- 不再使用 `──` 裝飾線或 `1.` `2.` 步驟編號。
- 較長的步驟群組之間空一行。

```bash
# 查看目前狀態
sudo nvpmodel -q

# 設定 MAXN 效能模式
sudo nvpmodel -m 0

# 鎖定最高時脈（CPU + GPU + EMC）
sudo jetson_clocks
```

### 3.3 區塊後參考腳本

每個指令區塊結束後，緊接一行引用：

```
> 📄 參考腳本：`scripts/XX-name.sh`（可直接 `bash scripts/XX-name.sh` 執行）
```

格式固定：`> 📄 參考腳本：` + backtick 路徑 + `（可直接 `bash ...` 執行）`

---

## 4. 表格

使用標準 markdown table，欄位對齊：

```markdown
| Image | Container | Port | 用途 |
|-------|-----------|------|------|
| `router` | `router` | 8080 | API 閘道，動態模型偵測 |
```

- 表頭與分隔線之間無空格。
- 技術名詞（image 名、container 名）用 backtick 包覆。

---

## 5. 清單與項目符號

### 5.1 無序清單

```markdown
- 容器停止 → 自動從列表中移除
- 容器啟動 → 3 秒內自動出現
```

### 5.2 定義清單（疑難排解專用）

```markdown
- **何時發生**：手動同時啟動 cosmos 與 yolo
- **原因**：兩個模型同時搶 GPU CMA 記憶體
- **解法**：先停其他模型，啟動 cosmos，再恢復
```

三個固定欄位：`**何時發生**`、`**原因**`、`**解法**`。

---

## 6. 內文樣式

| 用途 | 語法 | 範例 |
|------|------|------|
| 檔案路徑 | `` `path` `` | `scripts/01-disable-gui.sh` |
| 指令/參數 | `` `cmd` `` | `--flash-attn on` |
| 容器/Image 名 | `` `name` `` | `cosmos-reason2` |
| 強調 | `**text**` | **最大化 GPU 可用的連續記憶體** |
| 區塊引用 | `>` | 用於驗證清單、腳本參考 |
| 大小/容量 | 無修飾 | `~500MB`、`~6.5MB`、`7.08GB` |
| Port 標示 | 無修飾 | `:8080`、`:8090` |

---

## 7. Mermaid 圖

```markdown
```mermaid
flowchart LR
    Browser["Browser"]
    WebUI["live-vlm-webui<br/>:8090"]
    Router["Router<br/>:8080"]

    Browser --> WebUI --> Router
```
```

- 節點名稱用 `NodeName["顯示文字"]` 格式。
- 換行用 `<br/>`。
- 節點定義區與連線區之間空一行。

---

## 8. 驗證清單

用巢狀 blockquote + code block：

```markdown
> **驗證清單**（reboot 後執行）：
> ```bash
> systemctl get-default              # → multi-user.target
> nmcli -t -f ACTIVE,SSID dev wifi  # → 應顯示 yes:你的SSID
> free -h                           # → available 應比原先多 ~400-500MB
> ```
```

---

## 9. 編號規則

- H3 子項目一律從 1 開始編號，每個 H2 章節獨立計數。
- 腳本檔名：`XX-description.sh`（XX 為兩位數字，對應執行順序）。
- 數字編號只用於 H3 標題，不在程式碼區塊內手動加步驟號碼。

---

## 10. 語言

- 說明文字：繁體中文。
- 技術名詞：保留英文（CMA、NVMap、TensorRT、docker-compose）。
- 混合使用時不加引號或特殊標記，直接並列。
