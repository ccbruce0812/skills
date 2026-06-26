# AI 模型部署

> 適用：模型權重檔下載、格式轉換（PyTorch → ONNX → TensorRT / GGUF）、
> 推理引擎部署、GPU 記憶體調校。
> 以下為相較於[通用準則](porting.md#通用準則所有類型適用)的**類型特有**補充。
>
> 模型部署有兩種作法：[Docker 容器作法](#docker-容器作法) 與 [獨立作法](#獨立作法)。
> 兩者的 [通用規則](#通用規則) 相同，差別僅在容器層的配置。

---

## 通用規則

以下規則不論 Docker 或獨立作法皆必須遵守。

### 1. 一定會做

#### 環境檢查補充

除通用基線外，額外收集：GPU 型號與驅動版本、CUDA 版本、可用 GPU 記憶體（`nvidia-smi`）、
推理引擎版本（llama.cpp、TensorRT、ONNX Runtime 等）。

#### 模型下載與完整性驗證

下載完成後必須驗證檔案完整性：
- 記錄檔案大小（`ls -lh`）
- 若有 SHA256 checksum，比對驗證
- 至少執行一次 dummy inference 確認模型可載入（不要求輸出正確，只要求不 crash）

#### 記錄模型資訊

log 中必須記錄：模型名稱、來源 URL / repo、檔案大小、量化格式（如 IQ4_XS、q4_k）、下載時間。

#### GPU 記憶體管理

啟動推理前必須：
- 記錄 GPU 記憶體使用量（空閒狀態）
- 載入模型後再次記錄
- 若同時執行多個模型，確保總用量不超過可用記憶體

#### 系統效能配置

為確保推理效能極大化，`readme.md` 必須記錄以下系統配置步驟：

- **記憶體清空**：載入模型前清除 GPU 上殘留的 process 與 cache（如 `fuser -v /dev/nvidia*` 檢查佔用、必要時釋放）
- **記憶體重整**：若 GPU 記憶體碎片化嚴重（多次載入/卸載後），記錄重整方式（如重啟 GPU 或 reset）
- **處理器效能極大化**：依硬體平台記錄效能設定方式
  - NVIDIA GPU：`nvidia-smi -pm 1`（持久模式）、鎖定最大時脈（`nvidia-smi -lgc <max>`）
  - Jetson：`nvpmodel -m0` + `jetson_clocks`
  - 其他平台：對應的最高效能配置指令

這些步驟必須整合進 `scripts/model/install.sh`，在載入模型前自動執行。

#### 產出可重現文件補充

`readme.md` 必須額外包含：模型下載來源、推理引擎版本、啟動指令、GPU 記憶體需求、
以及 `scripts/model/install.sh` 與 `scripts/model/uninstall.sh` 的使用方式。

#### 安裝容易，移除乾淨

- **安裝**：`scripts/model/install.sh` — 下載模型並驗證完整性
- **移除**：`scripts/model/uninstall.sh` — 刪除模型檔案不留殘留
- 滿足[通用準則](porting.md)的重建驗證要求：清除 → 重建 → 再驗證

---

### 2. 一定不會做

#### 不使用雲端服務

所有 AI 推論必須在本地硬體上執行。禁止呼叫任何雲端 API（含 OpenAI、NVIDIA API Catalog、HuggingFace Inference API 等）。HuggingFace Hub 僅用於下載模型權重檔。

#### CPU fallback 不可接受

若 GPU 推論失敗，不可降級為 CPU 推論並宣稱成功。GPU 不可用時必須排錯修復，而非繞過。

#### 不混用不同格式的模型

同一模型若有多個格式（PyTorch `.pt`、ONNX `.onnx`、TensorRT `.engine`、GGUF `.gguf`），
必須明確記錄哪個格式用於哪個推理引擎，不可隨意替換。

#### 不略過 warm-up

模型載入後必須執行至少一次 warm-up inference，確認：
- 無 CUDA out of memory
- 輸出 shape 正確
- 無 NaN / Inf 輸出

warm-up 失敗 = 模型未正確部署。

---

### 3. 驗收條件

| # | 條件 | 驗證方式 |
|---|------|---------|
| 1 | 模型檔案存在且大小正確 | `ls -lh` 與預期值比對 |
| 2 | 模型可載入不 crash | dummy inference 成功 |
| 3 | warm-up inference 通過 | 輸出 shape 正確、無數值異常 |
| 4 | 推論全程使用 GPU | `nvidia-smi` 顯示 GPU 使用率 > 0% |
| 5 | GPU 記憶體未超用 | 總用量 < available VRAM |
| 6 | 未使用雲端服務 | 檢查 log 中無外部 API 呼叫 |

---

### 4. 檔案交付

```
專案目錄/
├── readme.md           # 可重現的部署說明
├── log.md              # 結構化執行記錄
├── scripts/            # 自動化腳本
│   └── model/          #   模型管理專用
│       ├── install.sh  #     下載模型 + 驗證完整性
│       └── uninstall.sh#     刪除模型檔案
├── models/             # 模型權重檔（.gguf、.engine、.onnx 等）
└── engines/            # 推理引擎設定（若需要）
```

---

## Docker 容器作法

> 模型在 Docker 容器內執行。Docker 通用規則參見 [Docker 容器化的部署](porting-docker.md)，
> 以下僅列出 AI 模型與 Docker 交疊的特有補充。

### 1. 一定會做

#### GPU 資源宣告

`docker-compose.yml` 必須明確宣告 GPU 資源，並在 `readme.md` 中記錄：
- `deploy.resources.reservations.devices`：GPU 數量與型號限制
- `CUDA_VISIBLE_DEVICES`：若只使用特定 GPU

#### 模型傳入方式

模型檔案必須以 volume 掛載進容器，不可寫死在映像內。`readme.md` 必須記錄：
- 主機端存放路徑（如 `models/`）
- 容器內掛載路徑

#### 跨類型產出相依

模型下載必須在容器建置之前完成；`readme.md` 的建置順序中需明確標示此依賴。

---

### 2. 標準流程

```text
下載模型 → 驗證完整性 → 格式轉換（若需要）→ 建置容器 → 啟動服務 → warm-up → 功能測試 → 重建驗證
```

---

### 3. 驗收條件

在[通用驗收條件](#3-驗收條件)之外，額外增加：

| # | 條件 | 驗證方式 |
|---|------|---------|
| 7 | 容器內推論使用 GPU | `docker exec <container> nvidia-smi` |
| 8 | 功能測試通過（與 Docker 類型連動） | 完整推理產出合理結果 |

---

## 獨立作法

> 模型在裸機上直接執行（非容器），如直接執行 `llama.cpp`、Python 推理腳本等。

### 1. 一定會做

#### 環境檢查補充

在[通用環境檢查](#環境檢查補充)之外，若推理引擎需要額外依賴（如 Python venv），
參見對應的 [Python 部署](porting-python.md) 或 [Binary 部署](porting-bin.md) 規則。

---

### 2. 標準流程

```text
下載模型 → 驗證完整性 → 格式轉換（若需要）→ 安裝推理引擎 → 載入測試 → warm-up → 功能測試 → 重建驗證
```

---

### 3. 驗收條件

在[通用驗收條件](#3-驗收條件)之外，額外增加：

| # | 條件 | 驗證方式 |
|---|------|---------|
| 7 | 推理引擎可正確載入模型 | dummy inference 成功 |
| 8 | 功能測試通過 | 完整推理產出合理結果 |
