# 💻 开发环境

> 编程语言、编译器、IDE、版本控制、构建工具、数据库等相关问题。

---

## 1. 串口连不上单片机（2026-08-01）

**解决方案**：

1. **安装 PlatformIO udev 规则** — 在终端执行以下命令，为串口设备（如 CH340、CP210x 等 USB 转串口芯片）配置正确的权限，使当前用户无需 `sudo` 即可访问串口：

   ```bash
   curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/system/99-platformio-udev.rules | sudo tee /etc/udev/rules.d/99-platformio-udev.rules
   ```

2. **重新加载 udev 规则** — 执行以下命令使新规则立即生效：

   ```bash
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```

3. **重新插拔串口设备** — 生效后重新插拔 USB 转串口设备，确认设备出现在 `/dev/ttyUSB0` 或 `/dev/ttyACM0`，并检查当前用户是否在 `dialout` 组中（如不在可执行 `sudo usermod -aG dialout $USER` 并重新登录）。

---

## 2. Wireshark（Qt 版）非 root 抓包（2026-08-01）

**解决方案**：

直接使用 `sudo -E wireshark` 即可（`-E` 保留当前用户环境变量）。

> **备选方案**（普通用户免 root 抓包）：
>
> 1. **授予 dumpcap 抓包权限** — 为 `/usr/bin/dumpcap` 设置 capability，使普通用户也能捕获原始网络数据包：
>
>    ```bash
>    sudo setcap cap_net_raw,cap_net_admin=eip /usr/bin/dumpcap
>    ```
>
> 2. **将当前用户加入 wireshark 组** — 执行后需注销并重新登录使组权限生效：
>
>    ```bash
>    sudo usermod -aG wireshark $USER
>    ```

---

## 模板

添加新问题时，按以下格式：

```markdown
### N. 问题标题（YYYY-MM-DD）

**解决方案**：

1. **步骤一** — 描述
2. **步骤二** — 描述
```
