# 03｜SRBMiner-MULTI 挖 PRL：重裝、85°C 門檻與維護

> 搭配 [01-NVIDIA-Driver.md](01-NVIDIA-Driver.md) 和 [02-XMRig-CPU.md](02-XMRig-CPU.md) 閱讀，即可重建目前 XMR CPU＋PRL GPU 的配置。未來 AI 先取得目標主機安裝授權、核對新機 SSH 指紋、GPU、登入帳號與錢包；文件不包含密碼、SSH 私鑰、助記詞或轉帳簽章。下方為**公開收款地址**，若放入公開 GitHub，任何人都可能關聯礦池及鏈上紀錄。

## 本次版本／錢包／實際狀態

- SRBMiner-MULTI **3.6.7**，官方 Linux 檔 `SRBMiner-Multi-3-6-7-Linux.tar.gz`；本機安裝於 `/home/pilotgaea/srbminer-3.6.7/SRBMiner-MULTI`。重裝時重新核對 [官方 3.6.7 Release](https://github.com/doktor83/SRBMiner-Multi/releases/tag/3.6.7) 與下載檔。
- 原官方 Release 給的 Linux 壓縮檔 MD5：`28684249ae9a2dfafa0afadcc77ca9f7`。2026-09-15 本機下載所得 SHA-256：`5589329ad985d26dbd0d5fda63d90b6564d3c12f8a8123b415b9c35e3637e3ae`；官方頁當時只列 MD5，SHA-256 是本次安裝紀錄，不假稱官方簽署。任何一項不一致，先停止、重新核實，不強行解壓。
- 演算法 `pearlhash`、LuckyPool `pearl-eu2.luckypool.io:3360`、只用 NVIDIA GPU，CPU 挖礦停用。這是 2026-09-15 已成功連線的設定；將來要重新核對 [LuckyPool Pearl 教學](https://pearl.luckypool.io/how-to-mine) 的礦池端點。
- PRL 公開收款地址來自先前 LuckyPool 截圖，本次經 **Bech32m 校驗通過**（63 字元）：

```text
prl1ptune0zc2v6hcn8m6klmtc05jckkytl4ynfdkvct9pcj0jyq09lmqavqu6w
```

> AI 重新安裝時，先請使用者確認仍要沿用此錢包；圖片中的礦池歷史收益不是私鑰。不要把原 SSH 密碼檔或其他私密錢包資料放到 GitHub。

- `~/prlMiner.sh` 與 `~/prlMiner.conf` 同在登入帳號家目錄；config 權限 `600`。腳本 `--gpu-off-temperature 85`，GPU 達 85°C 時停止 GPU 挖礦，**不是**關閉整台電腦，也不是 CPU 散熱保護；參數見 [SRBMiner 官方清單](https://github.com/doktor83/SRBMiner-Multi/blob/master/Parameters)。
- `srbminer-prl.service` 使用 `pilotgaea`、已 `enabled`；舊機搬到冷氣房前是 `inactive`，搬機後開機尚未驗證。此前手動測試 LuckyPool 有多筆 accepted share、未見 rejected share；GPU 約 73°C、CPU 約 49°C、GPU 約 450W。雙礦工同時在原房間短測，CPU 4 秒達 94.5°C，立即停止。不能把手動單礦工成功當成長期雙礦工安全證據。

## 新機／重裝前檢查

1. 完成 [01](01-NVIDIA-Driver.md)：`nvidia-smi -L` 看得到 GPU、驅動正常；XMRig CPU 安裝見 [02](02-XMRig-CPU.md)。SRBMiner GPU 使用驅動，不必為此安裝 CUDA Toolkit。新 GPU 需核對 `pearlhash` 相容性。
2. 確認新機登入帳號與家目錄，以下 `pilotgaea`／`/home/pilotgaea` 是**舊機值**，新機不同時要在腳本、服務、工作目錄一起替換。核對 sudo、空間、RAM、VRAM、網路、時間同步及是否已有 SRBMiner／其他 GPU 礦工；先備份既有檔案，不覆寫其他任務。
3. 確認礦池 DNS、TCP 3360 可連，先確認新的 PRL 地址仍屬使用者。官方壓縮檔是第三方可執行檔，請只從指定官方 GitHub Release 取得、核對版本和 checksum；不執行陌生網站的 `curl | bash`。

## 下載、核對並安裝

```bash
mkdir -m 750 "$HOME/srbminer-3.6.7"      # 若已存在，先檢查並備份，不盲目覆寫
curl -fL --retry 2 --max-time 180 \
  'https://github.com/doktor83/SRBMiner-Multi/releases/download/3.6.7/SRBMiner-Multi-3-6-7-Linux.tar.gz' \
  -o "$HOME/srbminer-3.6.7/release.tar.gz"
sha256sum "$HOME/srbminer-3.6.7/release.tar.gz"
# 預期 5589329ad985d26dbd0d5fda63d90b6564d3c12f8a8123b415b9c35e3637e3ae
md5sum "$HOME/srbminer-3.6.7/release.tar.gz"
# 預期 28684249ae9a2dfafa0afadcc77ca9f7
tar -tzf "$HOME/srbminer-3.6.7/release.tar.gz" | head -n 20
# 必須確認檔名都在 SRBMiner-Multi-3-6-7/ 下，沒有 ../ 或絕對路徑
tar -xzf "$HOME/srbminer-3.6.7/release.tar.gz" \
  -C "$HOME/srbminer-3.6.7" --strip-components=1
test -x "$HOME/srbminer-3.6.7/SRBMiner-MULTI"
"$HOME/srbminer-3.6.7/SRBMiner-MULTI" --help | head -n 8
nvidia-smi -L
```

舊機的 `--help` 顯示 3.6.7；若新版本檔名、哈希、CLI 或 `pearlhash` 支援不同，AI 應核實新版官方文件，再更新本檔，不假裝仍是 3.6.7。

## 錢包設定與手動腳本

用編輯器／AI 檔案編輯工具建立 `~/prlMiner.conf`，把 `__PRL_WALLET__` 替換成上方地址；`chmod 600 ~/prlMiner.conf`。這是 shell 設定檔，不是 JSON；**不**把 SSH 密碼或私鑰放入其中。不要把實際 `prlMiner.conf` 上傳公開 GitHub。

```bash
PRL_WALLET='__PRL_WALLET__'
PRL_POOL='pearl-eu2.luckypool.io:3360'
```

用檔案編輯工具建立 `~/prlMiner.sh`，並 `chmod 750 ~/prlMiner.sh`。腳本允許與 XMRig 同時執行，但防止同一張 GPU 開第二個 SRBMiner：

```bash
#!/usr/bin/env bash
set -euo pipefail
config="$HOME/prlMiner.conf"
miner="$HOME/srbminer-3.6.7/SRBMiner-MULTI"
[[ -r "$config" ]] || { echo 'prlMiner.conf 不可讀' >&2; exit 1; }
# shellcheck source=/dev/null
source "$config"
: "${PRL_WALLET:?PRL_WALLET 未設定}"
: "${PRL_POOL:?PRL_POOL 未設定}"
[[ -x "$miner" ]] || { echo 'SRBMiner-MULTI 不可執行' >&2; exit 1; }
if pgrep -u "$(id -u)" -x SRBMiner-MULTI >/dev/null; then
  echo 'SRBMiner-MULTI 已在執行；避免 GPU 重複挖礦。' >&2
  exit 1
fi
nvidia-smi -L >/dev/null 2>&1 || { echo 'NVIDIA GPU 不可用' >&2; exit 1; }
cd "$(dirname "$miner")"
exec "$miner" \
  --disable-cpu \
  --algorithm-gpu pearlhash \
  --pool "$PRL_POOL" \
  --wallet "$PRL_WALLET" \
  --worker "$(hostname)" \
  --gpu-off-temperature 85
```

參數 `--disable-cpu`、`--algorithm-gpu`、`--pool`、`--wallet`、`--worker`、`--gpu-off-temperature` 都列於 [SRBMiner 官方 Parameters](https://github.com/doktor83/SRBMiner-Multi/blob/master/Parameters)。**不**加 `--api-enable`，避免開放礦工管理 API。手動執行時 `cd ~ && ./prlMiner.sh`，按 `Ctrl+C` 結束；若服務已 `active`，不要手動另開一份。

## systemd 開機服務

以 root 建立 `/etc/systemd/system/srbminer-prl.service`；如新機帳號不是 `pilotgaea`，同步替換 `User`、`Group`、`HOME`、`WorkingDirectory` 與 `ExecStart`：

```ini
[Unit]
Description=SRBMiner-MULTI Pearl GPU miner
After=network-online.target
Wants=network-online.target
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
Type=simple
User=pilotgaea
Group=pilotgaea
Environment=HOME=/home/pilotgaea
WorkingDirectory=/home/pilotgaea/srbminer-3.6.7
ExecStart=/home/pilotgaea/prlMiner.sh
Restart=on-failure
RestartSec=20s
KillSignal=SIGINT
TimeoutStopSec=30s
NoNewPrivileges=yes
ProtectSystem=full
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
PrivateTmp=yes
UMask=0077
StandardOutput=journal
StandardError=journal
SyslogIdentifier=srbminer-prl
LogRateLimitIntervalSec=30s
LogRateLimitBurst=100

[Install]
WantedBy=multi-user.target
```

```bash
bash -n "$HOME/prlMiner.sh"
sudo systemctl daemon-reload
systemd-analyze verify /etc/systemd/system/srbminer-prl.service
sudo systemctl enable srbminer-prl.service     # 只設定下次開機；不立刻挖礦
systemctl is-enabled srbminer-prl.service
systemctl is-active srbminer-prl.service
```

若要兩個礦工開機自動執行，`xmrig.service` 與 `srbminer-prl.service` 都要 `enabled`；`enable` 不等於正在挖，`active` 才表示運行。兩個腳本均有防止**同名程序重複啟動**的檢查，不阻止 XMR CPU＋PRL GPU 同時執行。

## 維護：排程、門檻、CPU／RAM／VRAM、礦池

```bash
systemctl is-enabled xmrig.service srbminer-prl.service
systemctl is-active xmrig.service srbminer-prl.service
systemctl status srbminer-prl.service --no-pager
journalctl -u srbminer-prl.service -b --no-pager -n 100
ps -eo user,pid,%cpu,%mem,comm | grep -E 'xmrig|SRBMiner-MULTI'
free -h
uptime
nvidia-smi --query-gpu=temperature.gpu,utilization.gpu,memory.used,memory.total,power.draw --format=csv,noheader
nvidia-smi --query-compute-apps=pid,process_name,used_gpu_memory --format=csv,noheader

sudo systemctl stop srbminer-prl.service            # 暫停；開機設定保留
sudo systemctl disable --now srbminer-prl.service   # 停止並取消開機啟動
sudo systemctl enable srbminer-prl.service          # 重新設定開機啟動
sudo systemctl start srbminer-prl.service           # 環境安全後才立即執行
```

調 GPU 停挖門檻：先備份 `~/prlMiner.sh`，把唯一的 `--gpu-off-temperature 85` 改成經你確認的值，例如 90（原使用者指定 85–90°C 範圍，現行為 **85°C**）；執行 `bash -n ~/prlMiner.sh`、`grep -- '--gpu-off-temperature' ~/prlMiner.sh` 核對；若服務正在執行，再 `sudo systemctl restart srbminer-prl.service` 套用。不要誤改成 `--shutdown-temperature`，後者會關閉整台主機。AI 不得為了改門檻自行降低／提高 GPU 電壓或超頻。

更完整的 CPU Tctl 自動尋找、RAM、VRAM、風扇、GPU 使用率和電力查詢見 [01](01-NVIDIA-Driver.md)。`journalctl` 要確認 Connected、Job received、share accepted；如果一直 rejected、DNS／TLS 出錯或服務反覆重啟，停止服務並核對錢包、礦池、演算法與版本。開機後還需看 `ps` 確認兩個程序都是 `pilotgaea`，沒有第二個 SRBMiner 對同一張卡挖礦。

## 回復與移機

先 `sudo systemctl disable --now srbminer-prl.service`，再確認要移除的 service、`~/srbminer-3.6.7`、`~/prlMiner.sh`、`~/prlMiner.conf` 確實屬本次安裝且已備份；不要批量刪家目錄或碰其他軟體。舊機曾保留 `~/prlMiner.sh.before-autostart-20260915` 作為先前腳本備份。新機的 SSH 指紋、登入密碼與 GPU 型號必須重新核對，不從此 GitHub 文件複製舊機的連線認證。
