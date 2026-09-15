# 01｜Ubuntu NVIDIA 驅動、環境檢查與監控

> 版本紀錄：2026-09-15。這是三份重裝手冊的第一份；依序閱讀 [02-XMRig-CPU.md](02-XMRig-CPU.md) 和 [03-SRBMiner-PRL.md](03-SRBMiner-PRL.md)。只有在機器擁有者明確授權後，AI 才依文件安裝或變更。這三份文件不含 SSH 密碼、sudo 密碼、私鑰或錢包助記詞。

## 本次主機與目標狀態

- 已記錄主機：Ubuntu Server 26.04 LTS、x86_64、Ryzen 9 7900X（24 邏輯執行緒）、GeForce RTX 4090（約 24 GiB VRAM）。2026-09-15 實測 NVIDIA 驅動 `595.58.03`；當時 `nvidia-smi` 正常。
- 當時已有 CUDA Toolkit 12.4，但目前 XMRig 只挖 CPU、SRBMiner 使用 NVIDIA GPU；**這兩個現行用途不需要重裝 CUDA Toolkit**。CUDA 12.4 發布時的官方支援作業系統清單沒有 Ubuntu 26.04；新裝 26.04 不要盲目套用舊版 CUDA 12.4 安裝包。需額外編譯 CUDA 程式時，查 [NVIDIA 現行相容性表](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/) 後選適用版本；[CUDA 12.4 歷史支援表](https://docs.nvidia.com/cuda/archive/12.4.0/cuda-installation-guide-linux/)僅供對照。
- 目前主機已正常關機、準備搬到冷氣房。兩個礦工的服務設定是 `enabled`，搬機後的實際開機運行尚未驗證。
- 換電腦時，以新機的使用者、GPU、Ubuntu 版本、IP 與 SSH 指紋為準；不要把舊機 `192.168.11.100` 或舊指紋直接套到新機。

## 給 AI 的重裝順序與安全邊界

1. 先取得使用者授權的新機連線方式，首次 SSH 指紋由機器擁有者核對；指紋變動要停下來確認。文件只存公開收款地址，絕不把登入密碼、SSH 金鑰、助記詞或 API token 寫入 GitHub、安裝日誌或服務檔。
2. 唯讀確認 Ubuntu 版本、架構、GPU、`sudo`、磁碟、記憶體、時間同步、既有驅動及既有礦工服務。若已正常工作，跳過驅動重裝；若有既有設定，先備份並核對，不盲目覆寫。
3. 驅動可用後，依 02 安裝 XMRig CPU，再依 03 安裝 SRBMiner PRL GPU。兩個服務都用目標登入帳號執行（本機為 `pilotgaea`），不使用 root 挖礦。新機的登入帳號若不同，要同步替換家目錄、腳本和 systemd `User`／`Group`。
4. 待網路、礦池與散熱確認後才啟動／重啟服務；開機自啟與立即啟動是不同動作。這台舊機在原房間雙礦工測試約 4 秒升到 CPU 94.5°C；移入冷氣房後也要實測，不可把「冷氣房一定夠冷」當成已驗證結果。

## 先檢查，只有必要時安裝驅動

```bash
cat /etc/os-release
uname -m
uname -r
lspci | grep -i nvidia
timedatectl show -p NTPSynchronized --value
df -h ~
free -h
nvidia-smi -L
nvidia-smi --query-gpu=name,driver_version,memory.total,temperature.gpu --format=csv,noheader
```

若 `nvidia-smi` 可正確看到 GPU 與驅動，**不要**為了配合舊機的 `595.58.03` 數字重裝。若無驅動，新機是 Ubuntu Server／運算用途時可按 [Ubuntu 官方驅動指南](https://ubuntu.com/server/docs/how-to/graphics/install-nvidia-drivers/) 先列出可用套件，再讓工具挑相容版本：

```bash
sudo apt update
sudo apt install ubuntu-drivers-common
sudo ubuntu-drivers list --gpgpu
sudo ubuntu-drivers install --gpgpu
sudo systemctl reboot
```

安裝前先檢查 `mokutil --sb-state`（若有 Secure Boot）、`apt-mark showmanual | grep nvidia` 與 `cat /proc/driver/nvidia/version`。不要混用 Ubuntu 套件、NVIDIA `.run` 安裝器與未核實的 PPA；有舊驅動時，先辨識安裝來源、備份與回復方式，再選擇移除。安裝後重開機並再次執行 `nvidia-smi -L`、`nvidia-smi`；若出現 NVML driver/library mismatch，查核心模組和使用者空間版本，常見原因是升級後尚未重開機。以上流程與故障排查見 [Ubuntu 官方文件](https://ubuntu.com/server/docs/how-to/graphics/install-nvidia-drivers/)。

`nvidia-smi` 顯示的 `CUDA Version` 是驅動可支援的 CUDA 能力，不等於已安裝 Toolkit；要確認 Toolkit 才執行 `command -v nvcc && nvcc --version`。本次 SRBMiner 直接用 NVIDIA 驅動即可，不需為它安裝 `nvcc`。

## CPU、RAM、GPU／VRAM 的維護查詢

```bash
# CPU 架構、邏輯執行緒、負載、個別礦工耗用
lscpu
nproc
uptime
ps -eo user,pid,%cpu,%mem,rss,comm --sort=-%cpu | head -n 20

# 系統 RAM、swap、I/O 壓力
free -h
vmstat 1 5

# 不硬編碼 hwmon2：自動尋找 AMD k10temp 的 Tctl
for h in /sys/class/hwmon/hwmon*; do
  if [ "$(cat "$h/name" 2>/dev/null)" = k10temp ]; then
    awk '{printf "CPU Tctl: %.3f C\n", $1/1000}' "$h/temp1_input"
  fi
done

# GPU 溫度、使用率、VRAM 與耗電；單位由 nvidia-smi 顯示
nvidia-smi --query-gpu=name,driver_version,temperature.gpu,utilization.gpu,utilization.memory,memory.used,memory.total,power.draw,fan.speed --format=csv,noheader
nvidia-smi --query-compute-apps=pid,process_name,used_gpu_memory --format=csv,noheader
nvidia-smi dmon -s pucm -c 5
```

可用 `watch -n 5 nvidia-smi` 即時觀看；部分 GPU 不支援某些欄位時顯示 `N/A`。GPU／FB memory 指標與 `dmon` 解釋見 [NVIDIA nvidia-smi 文件](https://docs.nvidia.com/deploy/nvidia-smi/index.html)。CPU 溫度感測器若沒有 k10temp，先確認 CPU 與 hwmon 裝置，不要隨便把另一顆感測器當 CPU。`sensors` 是可選工具，需時才安裝 `lm-sensors`。

## 兩個礦工共同維護命令

```bash
# 是否設定開機啟動、目前是否真的正在執行
systemctl is-enabled xmrig.service srbminer-prl.service
systemctl is-active xmrig.service srbminer-prl.service
systemctl status xmrig.service srbminer-prl.service --no-pager
ps -eo user,pid,comm | grep -E 'xmrig|SRBMiner-MULTI'

# 本次開機日誌、失敗／反覆重啟原因
journalctl -u xmrig.service -u srbminer-prl.service -b --no-pager -n 100

# 暫停；下次開機設定仍保留
sudo systemctl stop xmrig.service srbminer-prl.service

# 取消開機啟動且立即停止
sudo systemctl disable --now xmrig.service srbminer-prl.service

# 只設定下次開機啟動，不在目前房間立即啟動
sudo systemctl enable xmrig.service srbminer-prl.service

# 環境安全且已驗證後才立刻啟動
sudo systemctl start xmrig.service srbminer-prl.service
```

冷氣房實際開機驗證完成前，不把兩個服務標記為「已長時間穩定」。若 CPU／GPU 過熱、SSH 無回應、礦池持續 rejected 或服務反覆重啟，先 `sudo systemctl stop ...`，再查原因。GPU 停挖門檻請依 [03](03-SRBMiner-PRL.md)修改，不是 NVIDIA 驅動參數。
