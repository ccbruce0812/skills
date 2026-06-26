# Docker 容器化的部署

> 適用：Dockerfile + docker-compose、GPU 容器、多容器服務編排。
> 以下為相較於[通用準則](porting.md#通用準則所有類型適用)的**類型特有**補充。
>
> 若容器涉及 AI 模型推論，另參見 [AI 推論容器補充](#ai-推論容器補充)。

---

## 1. 一定會做

### 環境檢查補充

除通用基線外，額外收集：Docker 版本、nvidia-container-runtime 狀態、GPU 驅動版本、基礎映像可用性。

### 先近端準備，再遠端部署

Dockerfile、docker-compose.yml、腳本先在近端建立並驗證語法正確，再透過 SCP 上傳到遠端。不在遠端主機上直接開發。

### 產出可重現文件補充

`readme.md` 必須額外包含：Docker 版本要求、GPU 驅動需求、`docker compose` 指令，
以及 `scripts/docker/` 中各腳本（`install.sh`、`start.sh`、`stop.sh`、`logs.sh`、`uninstall.sh`）的使用方式。

### 安裝容易，移除乾淨

- **建置**：`scripts/docker/install.sh` — 建置 Docker 映像
- **啟動**：`scripts/docker/start.sh` — 啟動所有容器
- **停止**：`scripts/docker/stop.sh` — 停止所有容器
- **記錄**：`scripts/docker/logs.sh` — 收集容器 log 供除錯
- **移除**：`scripts/docker/uninstall.sh` — 停止容器、刪除映像與相關資源，不留殘留
- 滿足[通用準則](porting.md)的重建驗證要求：清除 → 重建 → 再驗證

### 容器參數與目錄掛載

`docker-compose.yml` 中必須明確宣告以下項目，並在 `readme.md` 中說明其用途：

- **volume**：哪些主機目錄或外部檔案掛載進容器（如設定檔、資料檔），對應路徑與讀寫權限
- **environment**：容器需要的環境變數（如 port 號、路徑參數等）
- **ports**：主機與容器的 port 對映
- **devices**：GPU 或其他硬體裝置的傳入（如 `/dev/nvidia0`）

不可依賴容器內的預設值運作；所有對外界的依賴都必須透過 volume / env / port 顯式傳入。

### 跨類型產出相依

若 Docker 映像在建置或執行時依賴其他部署類型的產出，必須在 `readme.md` 與 `Dockerfile` 中明確記錄：

- **binary 產出**（如編譯好的執行檔、`.so`）：來源專案、建置指令、如何透過 `COPY` 或 volume 傳入容器
- **Python 產出**（如 venv、wheel）：來源專案、建置指令、傳入方式
- **設定檔**：來源、目標路徑

若涉及模型檔案，參見 [AI 推論容器補充](#ai-推論容器補充)。

`readme.md` 中必須列出完整的建置順序（哪些類型先、哪些後），確保重建驗證時能依正確順序從頭來過。

---

## 2. 一定不會做

（無類型特有規則。AI 推論相關限制參見 [AI 推論容器補充](#ai-推論容器補充)。）

---

## 3. 驗收條件

| # | 條件 | 驗證方式 |
|---|------|---------|
| 1 | 所有容器成功啟動 | `docker ps` 顯示全部 healthy |
| 2 | API 端點正確回傳 | `curl` 或等效測試 |
| 3 | 所有功能均可使用 | 自動化測試腳本全部通過 |

---

## 4. 標準流程

```text
環境檢查 → 系統配置 → 安裝基本套件 → 建置容器 → 啟動服務 → 功能測試 → 排錯與最佳化 → 重建驗證 → 產出文件
```

---

## 5. 檔案交付

```
專案目錄/
├── readme.md            # 可重現的部署說明
├── log.md               # 結構化執行記錄
├── scripts/             # 自動化腳本
│   └── docker/          # Docker 部署專用
│       ├── install.sh   # 建置映像
│       ├── start.sh     # 啟動容器
│       ├── stop.sh      # 停止容器
│       ├── logs.sh      # 收集容器 log
│       └── uninstall.sh # 停止容器 + 刪除映像與資源
├── docker-compose.yml   # 容器編排
└── <service>/           # 各服務的 Dockerfile 與原始碼
```

---

# AI 推論容器補充

> 若容器涉及 AI 模型推論，所有模型相關規則（下載、驗證、格式、warm-up、GPU 管理等）
> 統一參見 [AI 模型部署](porting-model.md)。
> Docker 特有的 GPU 資源宣告與模型傳入方式亦在該文件的 [Docker 容器作法](porting-model.md#docker-容器作法) 章節。
