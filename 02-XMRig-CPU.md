# 02｜XMRig CPU：重裝、設定、開機服務與維護

> 本文件與 [01-NVIDIA-Driver.md](01-NVIDIA-Driver.md)、[03-SRBMiner-PRL.md](03-SRBMiner-PRL.md) 組成完整重裝手冊。未來 AI 先讀三份、取得機器擁有者的安裝授權與新機連線資訊，再逐項執行。**不要**從公開 GitHub 取得或寫入 SSH 密碼、sudo 密碼、助記詞、私鑰。錢包下方是公開收款地址，公開 GitHub 會讓地址及收益可被關聯。

## 已記錄版本及現行目標

- Ubuntu 主機 2026-09-15 實際安裝過 XMRig **v6.26.0**，官方 release commit 短碼 `b2ca724`；主程式路徑為 `/home/pilotgaea/xmrig-runtime/xmrig`。版本與簽署狀態請在重裝當日重新核對 [XMRig 官方 Release](https://github.com/xmrig/xmrig/releases/tag/v6.26.0)。
- 現行 `~/config.json`：SupportXMR `pool.supportxmr.com:3333`、CPU 啟用、`max-threads-hint: 100`、`yield: true`、`autosave: false`、Huge Pages 嘗試啟用、MSR 寫入停用、OpenCL／CUDA 挖礦停用、HTTP API 停用、捐贈比例 1%。`max-threads-hint` 只是自動執行緒配置提示，**不是**精確的 CPU 使用率上限；換 CPU 需重新驗證，見 [官方 CPU 設定](https://xmrig.com/docs/miner/config/cpu)。
- 2026-09-15 最終服務 `xmrig.service` 使用 **pilotgaea** 帳號／群組、呼叫 `~/xmrMiner.sh`，已設定 `enabled`；主機關機搬機前為 `inactive`，搬到冷氣房後的實際開機尚未驗證。舊的專用 `xmrig` 帳號仍存在但服務不使用。
- 舊機曾編譯 XMRig CUDA 外掛 **v6.22.1** 到 `~/xmrig-runtime/libxmrig-cuda.so`，現在 JSON 中 `cuda.enabled=false`；PRL GPU 由 [03](03-SRBMiner-PRL.md)負責。新機按現行用途重裝時，**不必**為 XMRig 安裝或啟用 CUDA 外掛。
- 公開 XMR 收款地址（原 `Ubuntu.txt` 的 `key`；本次為 95 字元 Monero 地址格式）：

```text
4A8zCJ2gszz6SfoxMELBWA3q7TvxrvjsDfS2wosTXQrHC3pUQNRGvwSarMXfaXTnHT833zbRT5Tcw3EtZH9YdWm9HWjq8fX
```

> AI 重裝前向使用者核對是否仍使用此地址。地址不是付款私鑰，但公開後可被查詢、關聯挖礦帳戶。絕不把原 `Ubuntu.txt`、密碼或助記詞上傳 GitHub。

## AI 執行前檢查

1. 先完成 [01](01-NVIDIA-Driver.md) 環境檢查，核對新機 SSH 指紋、Ubuntu、x86_64、登入帳號、sudo、時間同步、RAM、磁碟、網路及既有 XMRig／systemd；不要覆寫使用者已有的 config 或程式。新機登入帳號不叫 `pilotgaea` 時，以下路徑與服務的 `User`、`Group` 都要改，worker 名稱也換成新機 hostname。
2. 檢查礦池 DNS／TCP 及最新官方連線說明；這裡的 `pool.supportxmr.com:3333` 是**當時已使用的設定**，不保證將來永遠可用。若礦池變更，停下來核對並更新，不改用陌生礦池。
3. 新機若已有 GPU 挖礦或散熱警訊，先暫停啟動動作；可完成安裝與 `systemctl enable`，但 `start`／重開機啟動後仍需監看。原房間雙礦工短試，CPU 約 4 秒升至 94.5°C；冷氣房長時間散熱尚未驗證。

## 從官方原始碼編譯

[XMRig 官方 Ubuntu 編譯說明](https://xmrig.com/docs/miner/build/ubuntu)列出的基本依賴與步驟：

```bash
sudo apt update
sudo apt install git build-essential cmake libuv1-dev libssl-dev libhwloc-dev
git clone --branch v6.26.0 --depth 1 https://github.com/xmrig/xmrig.git "$HOME/xmrig-src-v6.26.0"
git -C "$HOME/xmrig-src-v6.26.0" rev-parse --short=7 HEAD
# 預期 b2ca724；不一致時停下來查官方 release／簽署狀態
cmake -S "$HOME/xmrig-src-v6.26.0" -B "$HOME/xmrig-build-v6.26.0" \
  -DCMAKE_BUILD_TYPE=Release -DWITH_OPENCL=OFF -DWITH_CUDA=OFF -DWITH_MSR=OFF
cmake --build "$HOME/xmrig-build-v6.26.0" --parallel "$(nproc)"
ldd "$HOME/xmrig-build-v6.26.0/xmrig"
install -d -m 750 "$HOME/xmrig-runtime"
install -m 750 "$HOME/xmrig-build-v6.26.0/xmrig" "$HOME/xmrig-runtime/xmrig"
"$HOME/xmrig-runtime/xmrig" --version
```

這是重建**現行 CPU-only 功能**的最小流程；與舊機保留的 CUDA-capable 二進位檔不必位元完全相同。若要額外保留 CUDA 後端／外掛，需在相容的 CUDA Toolkit 上另外編譯 [XMRig CUDA 外掛 v6.22.1](https://github.com/xmrig/xmrig-cuda/releases/tag/v6.22.1)，並將主程式改用 `-DWITH_CUDA=ON` 建置；RTX 4090 對應 CUDA arch 89。舊機用了 CUDA 12.4＋GCC 13 編譯，但 NVIDIA CUDA 12.4 不支援 Ubuntu 26.04 的正式矩陣，因此**不要**把這條歷史流程當成新機 26.04 的預設安裝。現行 XMR 挖 CPU，`cuda.enabled` 必須維持 `false`。

## 建立家目錄設定檔

用文字編輯器或 AI 的檔案編輯工具建立 `~/config.json`，將 `__XMR_WALLET__` 替換成上方地址、`__WORKER__` 替換成新機 `hostname`；JSON **不能寫註解**。如果檔案已存在，先備份及比對，不盲目覆寫。

```json
{
  "api": {"id": null, "worker-id": "__WORKER__"},
  "http": {"enabled": false, "host": "127.0.0.1", "port": 0},
  "autosave": false,
  "background": false,
  "colors": false,
  "randomx": {"rdmsr": false, "wrmsr": false, "numa": true},
  "cpu": {"enabled": true, "huge-pages": true, "yield": true, "max-threads-hint": 100},
  "opencl": {"enabled": false},
  "cuda": {"enabled": false, "loader": "/home/pilotgaea/xmrig-runtime/libxmrig-cuda.so", "nvml": true},
  "donate-level": 1,
  "log-file": null,
  "pools": [{"coin": "monero", "url": "pool.supportxmr.com:3333", "user": "__XMR_WALLET__", "pass": "__WORKER__", "keepalive": true, "tls": false}],
  "print-time": 60,
  "health-print-time": 60,
  "watch": false
}
```

```bash
chmod 600 "$HOME/config.json"
python3 -m json.tool "$HOME/config.json" >/dev/null
grep -E 'HugePages|MemTotal' /proc/meminfo
sysctl vm.nr_hugepages
```

`huge-pages:true` 只表示嘗試使用；原機曾測試 1280 個 2 MiB Huge Pages，但過熱後把永久保留設定停用、`vm.nr_hugepages` 還原為 0。**不要**在不同 RAM 的新機直接永久預留 1280 頁；先看記憶體、日誌與實際收益，再決定是否另行設定。

## 手動腳本與 systemd（目前兩個礦工都用登入帳號）

建立 `~/xmrMiner.sh`，新機帳號和路徑需一起替換；`chmod 750 ~/xmrMiner.sh`。腳本只讀同目錄 JSON、不在命令列硬編錢包、不允許重複啟動：

```bash
#!/usr/bin/env bash
set -euo pipefail
if [[ "$(id -un)" != 'pilotgaea' ]]; then
  echo '請以 pilotgaea 帳號執行：~/xmrMiner.sh' >&2
  exit 1
fi
script_dir="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
config_file="${script_dir}/config.json"
miner_file="${script_dir}/xmrig-runtime/xmrig"
[[ -r "$config_file" ]] || { echo 'config.json 不可讀' >&2; exit 1; }
[[ -x "$miner_file" ]] || { echo 'xmrig 不可執行' >&2; exit 1; }
if pgrep -u "$(id -u)" -x xmrig >/dev/null; then
  echo 'XMRig 已在執行；避免重複啟動。' >&2
  exit 1
fi
cd -- "$script_dir"
exec "$miner_file" --config="$config_file"
```

建立 `/etc/systemd/system/xmrig.service`（需 root 權限；新機帳號／家目錄同步替換）：

```ini
[Unit]
Description=XMRig CPU miner
After=network-online.target
Wants=network-online.target
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
Type=simple
User=pilotgaea
Group=pilotgaea
WorkingDirectory=/home/pilotgaea
ExecStart=/home/pilotgaea/xmrMiner.sh
Restart=on-failure
RestartSec=15s
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=read-only
ProtectKernelTunables=yes
ProtectControlGroups=yes
PrivateTmp=yes
LimitMEMLOCK=infinity
AmbientCapabilities=CAP_IPC_LOCK
CapabilityBoundingSet=CAP_IPC_LOCK
StandardOutput=journal
StandardError=journal
SyslogIdentifier=xmrig
LogRateLimitIntervalSec=30s
LogRateLimitBurst=100

[Install]
WantedBy=multi-user.target
```

```bash
bash -n "$HOME/xmrMiner.sh"
sudo systemctl daemon-reload
systemd-analyze verify /etc/systemd/system/xmrig.service
sudo systemctl enable xmrig.service          # 只設定開機啟動；不立刻挖礦
systemctl is-enabled xmrig.service
systemctl is-active xmrig.service
```

## 維護：啟停、JSON、負載、日誌

```bash
sudo systemctl start xmrig.service           # 散熱／礦池核對後才執行
sudo systemctl stop xmrig.service            # 暫時停止；開機設定不變
sudo systemctl disable --now xmrig.service   # 停止並取消開機啟動
sudo systemctl enable xmrig.service          # 恢復下次開機啟動
sudo systemctl restart xmrig.service         # 修改 config.json 後重新載入
systemctl status xmrig.service --no-pager
journalctl -u xmrig.service -b --no-pager -n 100
ps -eo user,pid,%cpu,%mem,comm | grep xmrig
free -h
uptime
```

查看 CPU 溫度與 GPU／VRAM 的通用命令見 [01](01-NVIDIA-Driver.md)。開機後須核對 `systemctl is-active`、程序帳號 `pilotgaea`、CPU 執行緒／Huge Pages 日誌、SupportXMR 新工作與 accepted share、SSH 回應及散熱。沒有看到 accepted share、連線／DNS／TLS 持續錯誤、過熱或反覆重啟時，先停用服務並調查，不自行假裝安裝成功。當時 XMRig 曾出現 accepted share，但**此最終 CPU-only＋pilotgaea 開機服務**在搬機前尚未重新開機驗證。

## 回復與移機

先 `sudo systemctl disable --now xmrig.service`。只刪除本次確認由 AI 安裝、且不再被其他軟體使用的檔案；保留使用者既有資料與編譯依賴。舊機曾留下 `~/xmrMiner.sh.before-pilotgaea-20260915` 與 `~/xmrig.service.before-pilotgaea-20260915` 供帳號回復。新機的密碼、SSH 指紋與 hostname 不應寫入本 GitHub 文件；不要把舊 IP 當作新機地址。
