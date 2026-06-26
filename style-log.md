# log.md 格式規範

> 適用：產出部署記錄 `log.md` 時，作為階段結構、內容格式與最低記錄要求的規範。
> 排版細節（標題層級、程式碼區塊等）另參見 [style-markdown.md](style-markdown.md)。

---

## 基本原則

- **只記真實輸出**：所有內容必須來自指令的真實 stdout / stderr，不可人工簡化或偽造
- **包含決策**：每個階段除了輸出，還需記錄當時的判斷與決策
- **無內容不跳過**：無內容的階段標示 `(no data)`，不可省略
- **不可只記成功**：失敗、錯誤、warning 一律記錄

---

## 檔案結構

`log.md` 由多個階段（phase）組成，每個階段一個 H2 章節。

```markdown
# log.md

## 00_env_check
(內容)

## 01_dependency_analysis
(內容)

## 02_docker_setup
...
```

---

## 階段格式

### 章節標題

```
## NN_name
```

- `NN`：兩位數字編號（00、01、02……），對應執行順序
- `name`：英文 snake_case，簡短描述該階段

### 階段開頭

每個階段以 phase 宣告開頭：

```
=== Phase N: Description ===
Timestamp: 2026-06-24T16:54:06Z
```

### 指令輸出

每個指令的輸出以 `=== label ===` 標頭分隔：

```
=== pwd ===
/home/brucehsu

=== python3 --version ===
Python 3.10.12
```

| 標頭格式 | 說明 |
|---------|------|
| `=== cmd ===` | 指令名稱 |
| `=== 中文簡述 ===` | 執行步驟的描述性標頭（如 `=== Super Mode Complete ===`） |
| `=== BEFORE: ... ===` | 操作前的狀態 |
| `=== AFTER: ... ===` | 操作後的狀態 |

### 輸出內容

- stdout / stderr 原樣保留，精確字元
- 指令不存在時的錯誤保留原樣（如 `bash: line N: cmd: command not found`）
- 過長的輸出（如 `nvidia-smi` 完整表格、`docker info`）完整保留，不可截斷

### 判斷與決策

若階段中有需要說明的決策，以普通段落寫在輸出之間：

```
=== moondream2 q4_k ===
Status: LOADED (chat template mismatch)
Prompt tokens: 767 | 2597ms
Response: empty (1 token)
Issue: phi2 architecture requires MoondreamChatHandler with specific chat format
Noted for Phase 8 troubleshooting
```

---

## 標準階段順序

部署應依以下順序產出 log 階段。無該階段內容者標示 `(no data)`。

| 編號 | 階段 | 說明 |
|------|------|------|
| `00_env_check` | 環境檢查 | OS、kernel、CPU、磁碟、RAM、GPU、關鍵依賴版本 |
| `01_dependency_analysis` | 依賴分析 | toolchain 版本、Docker 狀態、推理引擎可用性、基礎映像查詢 |
| `02_<tool>_setup` | 工具安裝 | Docker、jetson-containers、Python venv 等安裝記錄 |
| `03_super_mode` | 效能配置 | 處理器效能模式切換前後對照、時脈鎖定、記憶體釋放 |
| `04_model_download` | 模型下載 | 每個模型的下載指令、檔案大小、SHA256（若有）、磁碟變化 |
| `05_container_build` | 容器建置 | 每個映像的 build log、編譯時間、映像大小 |
| `06_first_run` | 首次執行 | 首次啟動後的健康檢查、推論測試、GPU 記憶體快照 |
| `07_troubleshooting` | 疑難排解 | 遇到的錯誤、根因分析、修復步驟與指令 |
| `08_optimization` | 效能調校 | 參數調整、快取配置、編譯最佳化選項 |
| `09_rebuild_validation` | 重建驗證 | 清除後依 readme.md 重建的完整記錄 |
| `10_<custom>` | 自訂階段 | 依專案需要擴充，編號遞增 |

---

## 範例

```markdown
# log.md

## 00_env_check
=== Phase 1: Environment Check ===
Timestamp: 2026-06-24T16:54:06Z

=== pwd ===
/home/user

=== python3 --version ===
Python 3.10.12

=== uname -a ===
Linux host 5.15.0 aarch64 GNU/Linux

=== df -h ===
Filesystem      Size  Used Avail Use% Mounted on
/dev/mmcblk0p1   57G   25G   30G  45% /

=== free -h ===
               total   used   free  shared  buff/cache  available
Mem:           7.4Gi   2.2Gi  3.7Gi   161Mi       1.6Gi      4.9Gi
```

---

## 備註

- 各部署類型的 porting 規則可能要求記錄額外的類型特有資訊（如 binary 類型的 `ldd` 輸出、AI 類型的 GPU 記憶體前後對照），依對應 `porting-*.md` 規則補入
- `log.md` 產出後，對照 `porting.md` 的驗收條件確認所有階段已記錄
