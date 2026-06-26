# 其它（script、設定檔、靜態資源）的部署

> 適用：shell script、systemd unit、config 檔（`.yaml`、`.json`、`.conf`）、
> nginx/Apache site 設定、cron job、靜態網頁檔等不需編譯的部署。
> 以下為相較於[通用準則](porting.md#通用準則所有類型適用)的**類型特有**補充。

---

## 1. 一定會做

### 環境檢查補充

除通用基線外，額外收集：目標服務是否存在（如 `systemctl status nginx`）、設定檔目錄結構、權限需求。

### 語法驗證

任何設定檔或腳本在上傳前，必須在近端通過語法檢查：
- shell script：`bash -n <script>.sh`
- YAML：`python3 -c "import yaml; yaml.safe_load(open('<file>'))"`
- JSON：`python3 -c "import json; json.load(open('<file>'))"`
- systemd unit：若可行，在近端用 `systemd-analyze verify` 檢查

語法錯誤不得上傳。

### 備份原有設定

若部署會覆蓋遠端既有設定檔，必須先備份原檔（`cp <file> <file>.bak.YYYYMMDD`），並在 log 中記錄備份路徑。

### 產出可重現文件補充

`readme.md` 必須額外包含：各設定檔的目標路徑、權限需求、備份策略，
以及 `scripts/cfg/install.sh` 與 `scripts/cfg/uninstall.sh` 的使用方式。

### 安裝容易，移除乾淨

- **安裝**：一條指令完成部署（`scripts/cfg/install.sh`），備份原檔後上傳設定檔
- **移除**：一條指令清除（`scripts/cfg/uninstall.sh`），還原備份並刪除部署的檔案
- 滿足[通用準則](porting.md)的重建驗證要求：清除 → 重建 → 再驗證

---

## 2. 一定不會做

### 不覆蓋後直接生效

設定檔部署後不可直接 reload/restart 服務（如 `systemctl restart nginx`），除非：
- 已在驗收條件中明確列出
- 使用者事先同意

預設行為：部署完成後由使用者自行決定何時生效。

---

## 3. 驗收條件

| # | 條件 | 驗證方式 |
|---|------|---------|
| 1 | 檔案已放置到正確路徑 | `ls -la <target_path>` |
| 2 | 語法檢查通過 | 對目標檔案執行對應的語法檢查 |
| 3 | 權限正確 | `stat <file>` 確認 owner/group/mode |
| 4 | 原檔已備份（若有覆蓋） | 確認 `.bak` 檔案存在 |

---

## 4. 標準流程

```text
環境檢查 → 近端語法驗證 → 備份原檔（若需要）→ 上傳 → 驗證路徑/權限 → 產出文件
```

---

## 5. 檔案交付

```
專案目錄/
├── readme.md           # 可重現的部署說明
├── log.md              # 結構化執行記錄
├── scripts/            # 自動化腳本
│   └── cfg/            #   設定檔部署專用
│       ├── install.sh  #     備份原檔 + 上傳設定檔
│       └── uninstall.sh#     還原備份 + 清除部署檔
├── config/             # 設定檔（.yaml、.json、.conf）
├── systemd/            # systemd unit 檔
└── static/             # 靜態資源（網頁、圖片等）
```
