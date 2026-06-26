# Python 基礎程式的部署

> 適用：Python script、venv 隔離環境、pip 套件、純 Python 專案。
> 以下為相較於[通用準則](porting.md#通用準則所有類型適用)的**類型特有**補充。

---

## 1. 一定會做

### 環境檢查補充

除通用基線外，額外收集：Python 版本（`python3 --version`）、pip 可用性。

### 使用 venv 隔離

所有 pip 套件安裝在專案 venv 內，不可汙染系統 Python 環境。`requirements.txt` 必須含確切版本號（`package==X.Y.Z`）。

### 產出可重現文件補充

`readme.md` 必須額外包含：Python 版本要求、`requirements.txt`（含版本鎖定）、venv 建立指令，
以及 `scripts/py/install.sh` 與 `scripts/py/uninstall.sh` 的使用方式。

### 安裝容易，移除乾淨

- **安裝**：一條指令完成部署（`scripts/py/install.sh`），建立 venv 並安裝所有依賴
- **移除**：一條指令清除（`scripts/py/uninstall.sh`），刪除 venv 不留殘留
- 滿足[通用準則](porting.md)的重建驗證要求：清除 → 重建 → 再驗證

---

## 2. 一定不會做

### 不修改系統全域 Python

不 `pip install` 到系統路徑、不修改 `/usr/lib/python*`、不使用 `sudo pip`。一律使用 venv 或 `--user`。

---

## 3. 驗收條件

| # | 條件 | 驗證方式 |
|---|------|---------|
| 1 | venv 可重建 | 刪除後依 readme.md 重建成功 |
| 2 | 所有依賴可安裝 | `pip install -r requirements.txt` 無錯誤 |
| 3 | 所有模組可 import | `python -c "import <module>"` 全部通過 |
| 4 | 功能測試通過 | 依 readme 中的測試指令執行 |
| 5 | 未汙染系統 Python | 人工檢查（無 `sudo pip` 痕跡） |

---

## 4. 標準流程

```text
環境檢查 → 建立 venv → 安裝依賴 → 功能測試 → 重建驗證（刪除 venv 重建）→ 產出文件
```

---

## 5. 檔案交付

```
專案目錄/
├── readme.md           # 可重現的部署說明
├── log.md              # 結構化執行記錄
├── scripts/            # 自動化腳本
│   └── py/             # Python 部署專用
│       ├── install.sh  # 建立 venv + pip install
│       └── uninstall.sh# 刪除 venv
├── requirements.txt    # Python 依賴（含版本鎖定）
├── venv/               # 虛擬環境（可重建，不進版本控制）
└── src/                # 原始碼（下載進來的東西不進版本控制）
```
