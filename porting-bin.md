# 普通的函式庫或執行檔部署

> 適用：C/C++ 編譯產物（binary、`.so`、`.a`）、預編譯執行檔。
> 以下為相較於[通用準則](porting.md#通用準則所有類型適用)的**類型特有**補充。

---

## 1. 一定會做

### 環境檢查補充

除通用基線外，額外收集：可用 toolchain（gcc/g++/cmake 版本）、依賴庫是否存在（`ldconfig -p`）。

### 產出可重現文件補充

`readme.md` 必須額外包含：編譯工具鏈版本、依賴庫清單、configure / make 指令、安裝路徑（`/opt/<project>/`）、
執行時需要的環境變數（`LD_LIBRARY_PATH`、`PATH` 等），以及 `scripts/bin/install.sh` 與 `scripts/bin/uninstall.sh` 的使用方式。

### 安裝容易，移除乾淨

- **安裝**：一條指令完成部署（`scripts/bin/install.sh`），將 `opt/` 複製到遠端 `/opt/<project>/`
- **移除**：一條指令清除（`rm -rf /opt/<project>/` 或 `scripts/bin/uninstall.sh`），不留殘留
- 滿足[通用準則](porting.md)的重建驗證要求：清除 → 重建 → 再驗證

### 相依庫優先使用套件管理

需要的外部函式庫，優先透過系統套件管理器安裝（`apt install`、`dnf` 等），
確認版本相容後直接使用。僅在無現成套件或版本不符時，才下載原始碼自行編譯。

---

## 2. 一定不會做

### 不修改系統全域連結環境

遠端不修改 `/etc/ld.so.conf`、`/usr/local/lib`。庫檔案安裝在使用者目錄或專案目錄下，透過 `LD_LIBRARY_PATH` 或 `-rpath` 指定。

---

## 3. 驗收條件

| # | 條件 | 驗證方式 |
|---|------|---------|
| 1 | binary / 庫檔案可正常載入 | `ldd <binary>` 無 missing |
| 2 | 功能測試通過 | 依 readme 中的測試指令執行 |

---

## 4. 標準流程

```text
環境檢查 → 安裝依賴 → 編譯 → 安裝到目標路徑 → 功能測試 → 重建驗證 → 產出文件
```

---

## 5. 檔案交付

```
專案目錄/
├── readme.md           # 可重現的部署說明
├── log.md              # 結構化執行記錄
├── scripts/            # 自動化腳本
│   └── bin/            # binary 部署專用
│       ├── install.sh  # 部署 opt/ 到遠端 /opt/<project>/
│       └── uninstall.sh# 清除遠端 /opt/<project>/
├── src/                # 原始碼（下載進來的東西不進版本控制）
├── build/              # 編譯中間產物（無固定佈局，可重建，不進版本控制）
└── opt/                # 安裝樹，直接對映遠端 /opt/<project>/（可重建，不進版本控制）
    ├── bin/            # 執行檔
    ├── lib/            # 函式庫（.so、.a）
    ├── etc/            # 設定檔
    └── ...             # 其他目錄依專案需求
```
