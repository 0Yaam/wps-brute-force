# WPS brute-force 安全测试工具

> 本工具仅用于 **获得授权的安全测试、教学与研究目的**。  
> 请在取得网络所有者明确授权后使用；任何未经许可的使用均可能导致法律责任。

---

## 功能
- **Pixie Dust 攻击**（离线恢复 WPS PIN）  
- **在线 WPS PIN 暴力破解**（Bruteforce）  
- **Wi-Fi 扫描**：列出附近的接入点，并高亮显示可能存在漏洞的 AP  
- 支持 **Android (Termux)** 和 **Linux**  
- 自动处理部分 **Android MediaTek** 驱动兼容问题（取决于设备与内核）

---

## 要求
- Python 3.8 或更高版本  
- Root 权限（使用 `sudo`、`tsu` 或等效命令）  
- 系统依赖（需安装并在 PATH 可用）：  
  - `wpa_supplicant`  
  - `iw`  
  - `pixiewps`  
  - `openssl`  
- 在 Termux (Android) 中建议启用 `root-repo` 以便安装 `pixiewps` 等依赖包

---

## 安装方法

### 在 Termux (Android)
```sh
# 启用 root-repo 并安装依赖（示例）
pkg install -y root-repo
pkg install -y git tsu python wpa-supplicant pixiewps iw openssl

# 克隆并运行（请将 wlan0 替换为你的无线网卡接口名）
git clone --depth 1 https://github.com/chickendrop89/OneShot-Extended wifi
cd wifi
tsu
python3 ose.py -i wlan0 -K
```
---
## 项目来源 (Project Source)
Based on: OneShot-Extended by chickendrop89
Reference repository: https://github.com/chickendrop89/OneShot-Extended