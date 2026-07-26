# Jetson Nano Ubuntu 18.04：Codex 安装、手机代理、桌面快捷方式与 U 盘问题交接总结

## 1. 当前设备信息

- 设备：Jetson Nano
- 芯片：NVIDIA Tegra X1
- 系统：Ubuntu 18.04.6 LTS
- 架构：`aarch64`
- 内存：约 4 GB
- 用户名：`wisdom`
- 主机名：`wisdom-desktop`
- Codex CLI：已安装成功
- 当前安装版本：`0.144.4`
- ChatGPT 登录：已完成
- Codex 已经可以正常打开并使用
- 截图中 Codex 当前显示模型：`gpt-5.6-sol`

常用检查命令：

```bash
whoami
grep PRETTY_NAME /etc/os-release
uname -m
hostname -I
command -v codex
codex --version
```

---

## 2. 手机热点和代理环境

Jetson Nano 当前通过手机热点联网。

曾检测到的手机热点网关：

```text
10.31.239.174
```

手机代理可用端口：

```text
7890
```

成功验证的代理地址：

```text
http://10.31.239.174:7890
```

### 手机端必须满足

1. 手机 VPN/代理节点已连接。
2. 手机热点已打开。
3. Jetson 已连接该手机热点。
4. 手机代理软件开启：
   - `Allow LAN`
   - `允许局域网`
   - `局域网共享`
5. 代理监听地址不是：
   ```text
   127.0.0.1
   ```
6. 代理应监听：
   ```text
   0.0.0.0
   ```
7. Mixed/HTTP 代理端口为：
   ```text
   7890
   ```

注意：

> 只连接手机热点，不等于 Jetson 自动使用手机 VPN。Jetson 必须连接手机热点网关上的代理端口。

---

## 3. 自动获取当前手机热点网关

手机热点重新连接后，网关地址可能变化，因此脚本不能写死 IP。

自动获取网关：

```bash
GW="$(ip route | awk '/^default/ {print $3; exit}')"
echo "当前热点网关：$GW"
```

自动组成代理地址：

```bash
PROXY="http://${GW}:7890"
echo "当前代理：$PROXY"
```

---

## 4. 检查手机代理端口

执行：

```bash
GW="$(ip route | awk '/^default/ {print $3; exit}')"

for PORT in 7890 7897 7893 8080 10809 10808 1080 20171; do
    timeout 2 bash -c "echo >/dev/tcp/$GW/$PORT" \
        >/dev/null 2>&1 \
        && echo "✅ 端口已打开：$PORT" \
        || echo "❌ 端口未打开：$PORT"
done
```

实际结果：

```text
✅ 端口已打开：7890
```

其余端口未打开不影响使用。

---

## 5. 设置当前终端代理

先清除旧代理：

```bash
unset http_proxy https_proxy all_proxy
unset HTTP_PROXY HTTPS_PROXY ALL_PROXY
unset socks_proxy SOCKS_PROXY
```

重新获取网关并设置代理：

```bash
GW="$(ip route | awk '/^default/ {print $3; exit}')"
PROXY="http://${GW}:7890"

export http_proxy="$PROXY"
export https_proxy="$PROXY"
export HTTP_PROXY="$PROXY"
export HTTPS_PROXY="$PROXY"
export ALL_PROXY="$PROXY"
export all_proxy="$PROXY"

export NO_PROXY="127.0.0.1,localhost,::1"
export no_proxy="$NO_PROXY"
```

查看当前代理：

```bash
env | grep -i proxy
```

正确结果应指向当前手机热点网关，例如：

```text
HTTP_PROXY=http://10.31.239.174:7890
HTTPS_PROXY=http://10.31.239.174:7890
```

不能出现旧的错误地址：

```text
127.0.0.1:7890
127.0.0.1:7891
```

---

## 6. 手机代理测试结果

### 普通 HTTP 测试

```bash
curl \
  -v \
  -x "$PROXY" \
  --connect-timeout 10 \
  --max-time 30 \
  http://example.com \
  -o /dev/null
```

成功结果：

```text
HTTP/1.1 200 OK
```

### ChatGPT HTTPS 测试

```bash
curl \
  -v \
  -x "$PROXY" \
  --tlsv1.2 \
  --http1.1 \
  --connect-timeout 10 \
  --max-time 40 \
  -I \
  https://chatgpt.com/codex/install.sh
```

成功结果：

```text
HTTP/1.1 200 Connection established
SSL certificate verify ok
HTTP/1.1 302 Found
location: https://releases.openai.com/codex/install.sh
```

`302` 跳转是正常现象，说明代理、TLS 和 ChatGPT 安装地址均可访问。

---

## 7. Codex 安装过程

下载安装脚本：

```bash
rm -f /tmp/codex-install.sh

curl \
  -fL \
  -x "$PROXY" \
  --tlsv1.2 \
  --http1.1 \
  --retry 5 \
  --retry-delay 3 \
  --connect-timeout 20 \
  --max-time 600 \
  --progress-bar \
  -o /tmp/codex-install.sh \
  https://chatgpt.com/codex/install.sh
```

检查：

```bash
ls -lh /tmp/codex-install.sh
head -n 5 /tmp/codex-install.sh
```

实际下载成功，脚本约 25 KB，开头为：

```text
#!/bin/sh

set -eu
```

运行安装器时曾出现：

```text
curl: (22) The requested URL returned error: 403
Could not fetch GitHub release metadata for Codex latest.
```

原因：

- 安装器查询 GitHub 最新版本元数据时遇到 403。
- 这不是手机代理断开。
- 后续通过指定确定版本或直接下载安装包绕过。

最终 Codex 已安装成功，版本为：

```text
0.144.4
```

检查方式：

```bash
source "$HOME/.bashrc"
export PATH="$HOME/.local/bin:$PATH"
hash -r

command -v codex
codex --version
```

---

## 8. Codex 登录时的地区错误

登录时 Chromium 曾显示：

```json
{
  "error": {
    "code": "unsupported_country_region_territory",
    "message": "Country, region, or territory not supported"
  }
}
```

原因：

- 终端已经走手机代理；
- 但 Chromium 浏览器不一定继承终端代理；
- 因此登录网页可能仍从未支持地区出口访问。

### 给 Ubuntu 桌面设置代理

```bash
GW="$(ip route | awk '/^default/ {print $3; exit}')"

gsettings set org.gnome.system.proxy mode 'manual'

gsettings set org.gnome.system.proxy.http host "$GW"
gsettings set org.gnome.system.proxy.http port 7890

gsettings set org.gnome.system.proxy.https host "$GW"
gsettings set org.gnome.system.proxy.https port 7890

gsettings set org.gnome.system.proxy ignore-hosts \
"['localhost','127.0.0.0/8','::1']"
```

检查：

```bash
gsettings get org.gnome.system.proxy mode
gsettings get org.gnome.system.proxy.http host
gsettings get org.gnome.system.proxy.http port
```

浏览器代理启动示例：

```bash
BROWSER_BIN="$(command -v chromium-browser || command -v chromium)"
GW="$(ip route | awk '/^default/ {print $3; exit}')"

"$BROWSER_BIN" \
  --proxy-server="http://${GW}:7890" \
  --proxy-bypass-list="localhost;127.0.0.1;::1" \
  https://ipinfo.io/country &
```

确认浏览器显示美国出口后重新登录。

最终登录成功，Codex 已可以正常使用。

---

## 9. Codex 一键启动与自动切换网关

需求：

- 桌面双击直接打开 Codex。
- 每次自动获取当前手机热点网关。
- 自动测试 7890 等常见代理端口。
- 更换手机热点后不需要改脚本。
- 支持在“手机代理”和“直接连接”之间切换。

### 推荐关键文件

```text
/home/wisdom/.codex/auto_proxy.sh
/home/wisdom/.codex/network_mode
/home/wisdom/.local/bin/codex-oneclick
/home/wisdom/.local/bin/codex-network-toggle
/home/wisdom/Desktop/Codex_OpenAI.desktop
/home/wisdom/Desktop/Codex_Network_Toggle.desktop
/home/wisdom/CodexProjects/test
```

### 网络模式文件

```text
/home/wisdom/.codex/network_mode
```

支持：

```text
proxy
```

表示使用手机代理。

```text
direct
```

表示直接连接。

查看当前模式：

```bash
cat "$HOME/.codex/network_mode"
```

手动切换为代理：

```bash
echo "proxy" > "$HOME/.codex/network_mode"
```

手动切换为直连：

```bash
echo "direct" > "$HOME/.codex/network_mode"
```

---

## 10. 自动代理脚本核心逻辑

脚本每次启动时：

1. 清除旧代理变量。
2. 获取当前默认网关。
3. 依次测试：
   ```text
   7890
   7897
   7893
   8080
   10809
   20171
   1080
   ```
4. 找到可用端口后设置：
   ```text
   http_proxy
   https_proxy
   HTTP_PROXY
   HTTPS_PROXY
   ALL_PROXY
   ```
5. 同时更新 Ubuntu 桌面浏览器代理。
6. 保留：
   ```text
   localhost
   127.0.0.1
   ::1
   ```
   不走代理，避免 Codex 本地登录回调出问题。

运行方式：

```bash
source "$HOME/.codex/auto_proxy.sh"
```

---

## 11. Codex 手动启动方式

```bash
source "$HOME/.bashrc"

unset http_proxy https_proxy all_proxy
unset HTTP_PROXY HTTPS_PROXY ALL_PROXY
unset socks_proxy SOCKS_PROXY

source "$HOME/.codex/auto_proxy.sh"

mkdir -p "$HOME/CodexProjects/test"
cd "$HOME/CodexProjects/test"

codex
```

---

## 12. U 盘最初报错

U 盘最初能够被系统检测到，但打开时提示：

```text
unknown filesystem type 'exfat'
```

说明：

- U 盘硬件已识别；
- U 盘格式是 exFAT；
- Ubuntu 18.04 缺少 exFAT 驱动。

不是 U 盘名称中的 `#` 导致的。

---

## 13. 安装 exFAT 支持

执行：

```bash
sudo add-apt-repository universe
sudo apt-get update
sudo apt-get install -y exfat-fuse exfat-utils
```

实际已经成功安装：

```text
正在设置 exfat-utils (1.2.8-1) ...
正在设置 exfat-fuse (1.2.8-1) ...
```

确认命令：

```bash
command -v mount.exfat
command -v fsck.exfat
```

预期：

```text
/sbin/mount.exfat
/sbin/fsck.exfat
```

---

## 14. ROS 软件源密钥报错

执行 `apt-get update` 时出现：

```text
EXPKEYSIG F42ED6FBAB17C654 Open Robotics
```

涉及源：

```text
http://mirrors.tuna.tsinghua.edu.cn/ros/ubuntu
http://mirrors.tuna.tsinghua.edu.cn/ros2/ubuntu
```

结论：

- 这是 ROS/ROS2 软件源密钥过期。
- 没有阻止 `exfat-fuse` 和 `exfat-utils` 成功安装。
- 当前不影响 U 盘 exFAT 支持。
- 暂时不要执行：
  ```bash
  sudo apt autoremove
  ```
  因为 Jetson 系统可能仍依赖列出的某些包。

如果以后需要正常更新 ROS，再单独处理 ROS 密钥。

---

## 15. 当前 U 盘最新问题

安装 exFAT 驱动后，用户反馈：

> U 盘现在完全识别不到，前面还能识别。

这时问题已经不一定是 exFAT 驱动，而是要区分：

```text
USB硬件未识别
→ 已识别但没有块设备
→ 有块设备但没有分区
→ 有分区但没有自动挂载
→ 文件系统损坏
```

目前该问题还未最终定位。

---

## 16. U 盘下一步排查命令

### 实时查看插拔日志

先拔掉 U 盘，然后执行：

```bash
sudo dmesg -C
sudo dmesg -w
```

再插入 U 盘。

正常可能出现：

```text
new high-speed USB device
usb-storage
Attached SCSI removable disk
sda
sda1
```

查看后按：

```text
Ctrl+C
```

### 检查 USB 和磁盘设备

```bash
lsusb
```

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINT,MODEL
```

```bash
sudo blkid
```

```bash
dmesg | tail -n 60
```

---

## 17. U 盘不同结果的处理方式

### 情况一：能看到 `/dev/sda1`

说明 U 盘硬件和分区都识别，只是没有自动挂载：

```bash
udisksctl mount -b /dev/sda1
```

正常会显示：

```text
Mounted /dev/sda1 at /media/wisdom/...
```

### 情况二：看到 `sda`，但没有 `sda1`

```bash
sudo fdisk -l /dev/sda
sudo partprobe /dev/sda
lsblk -f
```

### 情况三：`lsusb` 有 U 盘，但 `lsblk` 没有磁盘

加载 USB 存储驱动：

```bash
sudo modprobe usb_storage
sudo modprobe uas
```

再重新插拔 U 盘：

```bash
lsblk -f
dmesg | tail -n 60
```

### 情况四：`lsusb` 也没有 U 盘

说明系统没有检测到 U 盘硬件：

1. 换 Jetson 的另一个 USB 接口。
2. 不要经过 USB 扩展坞。
3. 暂时拔掉其他大功率 USB 设备。
4. 把 U 盘插到另一台电脑测试。
5. 检查 Jetson 电源是否稳定。

查看 USB 和供电错误：

```bash
dmesg | grep -iE "usb|voltage|over-current|reset|error" | tail -n 80
```

### 情况五：设备重新出现但文件系统报错

确认分区确实是 `/dev/sda1` 后再执行：

```bash
sudo umount /dev/sda1 2>/dev/null
sudo fsck.exfat /dev/sda1
```

修复后：

```bash
udisksctl mount -b /dev/sda1
```

注意：

> 在没有确认设备名之前，不要执行 fsck，也不要格式化 U 盘。

---

## 18. 当前最终状态

已经完成：

```text
Jetson Nano Ubuntu 18.04
→ 手机热点连接
→ 自动获取热点网关
→ 7890代理端口验证
→ HTTP/HTTPS代理正常
→ Codex CLI 0.144.4安装成功
→ ChatGPT登录成功
→ Codex可正常运行
→ 桌面一键启动和网络切换方案已给出
→ exFAT驱动安装成功
```

尚未最终解决：

```text
U盘安装exFAT驱动后暂时未被系统识别
```

下一步最需要收集的输出：

```bash
lsusb
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINT,MODEL
sudo blkid
dmesg | tail -n 60
```

---

## 19. 后续最常用的恢复命令

### Codex 无法联网

```bash
unset http_proxy https_proxy all_proxy
unset HTTP_PROXY HTTPS_PROXY ALL_PROXY
unset socks_proxy SOCKS_PROXY

source "$HOME/.codex/auto_proxy.sh"

env | grep -i proxy
codex --version
```

### 启动 Codex

```bash
cd "$HOME/CodexProjects/test"
codex
```

### U 盘不识别

```bash
lsusb
lsblk -f
dmesg | tail -n 60
```

### U 盘识别但未挂载

```bash
udisksctl mount -b /dev/sda1
```

### 检查 exFAT 支持

```bash
command -v mount.exfat
command -v fsck.exfat
```
