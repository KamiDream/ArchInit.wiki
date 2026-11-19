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

## 3. STM32CubeMX 在 niri 下窗口内容被裁切（2026-10-30）

**现象**：打开 STM32CubeMX 6.x，顶层窗口被合成器正常拉伸，但 Java Swing 内容面板仍保持约 1430x780 的初始尺寸——小窗口里 UI 被裁掉一部分，大窗口里留下大片空白。

**原因**：6.x 是 Java Swing/AWT 应用，AWT 默认假定窗口管理器会 reparent 顶层窗口。niri、sway 这类非 reparenting 合成器不这么做，内容面板就不会跟随窗口尺寸变化。

**解决方案**：用下面的启动脚本（存成 `stm32cubemx.sh` 并 `chmod +x`），它有两个作用。

### 作用一：注入 AWT 变量，修掉 UI 裁切

```sh
./stm32cubemx.sh            # 单次启动（带修复）
./stm32cubemx.sh file.ioc   # 附带参数会透传给 STM32CubeMX
```

脚本先 export `_JAVA_AWT_WM_NONREPARENTING=1`，再 `exec /usr/bin/stm32cubemx`。缺点是这样只对本次终端启动有效，从启动器点图标仍然是坏的。

### 作用二：把修复做成持久生效（启动器里也生效）

```sh
./stm32cubemx.sh --install     # 安装 wrapper + desktop 覆盖
./stm32cubemx.sh --status      # 查看三项状态：wrapper / desktop / 后端
./stm32cubemx.sh --uninstall   # 只删这两项，不动 pacman 包
```

`--install` 写两个文件：

| 文件 | 作用 |
|---|---|
| `~/.local/bin/stm32cubemx` | 脚本副本（`0755`），该目录在 `PATH` 首位，终端里直接敲 `stm32cubemx` 也带修复 |
| `~/.local/share/applications/stm32cubemx.desktop` | 与包内 `/usr/share/applications/stm32cubemx.desktop` 同 file ID；`~/.local/share` 在 XDG 搜索顺序中优先，所以启动器用这份，其 `Exec` 指向上面的 wrapper |

两个设计要点：

1. **不会递归**：脚本内后端是绝对路径 `${STM32CUBEMX_BIN:-/usr/bin/stm32cubemx}`，`~/.local/bin` 排在 `/usr/bin` 前面也不会自己调自己。
2. **不会被包升级冲掉**：pacman 只覆盖 `/usr/share/applications/` 下那份，用户级覆盖不受影响（反之，直接改系统级 `.desktop` 会被包升级抹掉）。

**验证是否真的生效**：

```sh
# 启动器实际解析到哪个文件、会执行什么命令
python3 -c 'import gi; gi.require_version("Gio","2.0"); from gi.repository import Gio; \
a=Gio.DesktopAppInfo.new("stm32cubemx.desktop"); print(a.get_filename()); print(a.get_commandline())'

# 变量是否真的传给了被启动的进程（用 env 冒充后端，不弹 GUI）
STM32CUBEMX_BIN=/usr/bin/env stm32cubemx | grep _JAVA_AWT_WM_NONREPARENTING

# desktop 文件语法
desktop-file-validate ~/.local/share/applications/stm32cubemx.desktop
```

**顺带记录的几个坑**：

- 官网 `.sh` 安装器装出来的实体被本地打成了 pacman 包 `stm32cubemx`（`pacman -Qm` 可见，`Unknown Packager`），卸载要用 `sudo pacman -Rns stm32cubemx`，**不要**跑 `/opt/stm32cubemx/Uninstaller/uninstall.sh`，否则包数据库里会残留上万条文件记录。
- 只想要「窗口异常」的原始状态做对照时：`.desktop` 恢复上游的 `Exec=stm32cubemx %F`（`sudo pacman -S stm32cubemx` 即可重铺），并确保没有任何地方（`/etc/environment`、`~/.config/environment.d/`、shell rc）导出 `_JAVA_AWT_WM_NONREPARENTING`。
- 想让它以浮窗打开属于另一件事，用 niri 的 `window-rule` 匹配 `app-id="com-st-microxplorer-maingui-STM32CubeMX"` 配 `open-floating true`，与该 AWT 变量无关。
- 改了脚本后要重新执行一次 `--install`，因为装到 `~/.local/bin` 的是副本。

**完整脚本**（原 `stm32cubemx.sh`，仓库里已不再保留该文件，需要时从这里复制）：

```sh
#!/bin/sh
# STM32CubeMX launcher for non-reparenting Wayland compositors (niri, sway, ...).
#
# STM32CubeMX 6.x uses Java Swing/AWT. Without this variable AWT assumes a
# reparenting window manager: the toplevel window is resized by the compositor,
# but the Swing content pane keeps its initial size (~1430x780). The result is
# a clipped UI in small tiles and large blank margins in big windows.
#
# Usage:
#   ./stm32cubemx.sh                 # start STM32CubeMX once, with the fix
#   ./stm32cubemx.sh file.ioc       # extra arguments are passed through
#   ./stm32cubemx.sh --install      # install wrapper + desktop entry (persistent)
#   ./stm32cubemx.sh --uninstall    # remove the installed wrapper + desktop entry
#   ./stm32cubemx.sh --status       # show what is currently installed
#
# --install writes:
#   ~/.local/bin/stm32cubemx                              (this script)
#   ~/.local/share/applications/stm32cubemx.desktop        (user-level override)
#
# The desktop file shares its file ID with the package one
# (/usr/share/applications/stm32cubemx.desktop), and ~/.local/share takes
# precedence in XDG_DATA_DIRS, so launchers use ours. Package upgrades rewrite
# /usr/share/applications/stm32cubemx.desktop but never touch the override.
#
# Note: the wrapper always execs the absolute path below, so it is safe to have
# ~/.local/bin ahead of /usr/bin in PATH - there is no recursion.

_JAVA_AWT_WM_NONREPARENTING=1
export _JAVA_AWT_WM_NONREPARENTING

APP=${STM32CUBEMX_BIN:-/usr/bin/stm32cubemx}

DATA_HOME=${XDG_DATA_HOME:-$HOME/.local/share}
BIN_HOME=${XDG_BIN_HOME:-$HOME/.local/bin}
DESKTOP_FILE=$DATA_HOME/applications/stm32cubemx.desktop
INSTALLED_BIN=$BIN_HOME/stm32cubemx

die() {
    echo "stm32cubemx: $*" >&2
    exit 1
}

refresh_desktop_db() {
    dir=$(dirname "$DESKTOP_FILE")
    if command -v update-desktop-database >/dev/null 2>&1; then
        update-desktop-database "$dir" 2>/dev/null || true
    fi
}

do_install() {
    [ -x "$APP" ] || die "$APP not found (is the stm32cubemx package installed?)"

    mkdir -p "$BIN_HOME" "$DATA_HOME/applications" || die "cannot create target directories"

    self_src=$0
    if [ -x "$INSTALLED_BIN" ] && [ "$(readlink -f "$self_src")" = "$(readlink -f "$INSTALLED_BIN")" ]; then
        echo "stm32cubemx: wrapper already in place: $INSTALLED_BIN"
    else
        install -Dm755 "$self_src" "$INSTALLED_BIN" || die "cannot install wrapper"
        echo "stm32cubemx: installed wrapper -> $INSTALLED_BIN"
    fi

    # Absolute icon path keeps desktop-file-validate quiet: the package's own
    # entry uses "stm32cubemx.png", which is technically an icon name *with* an
    # extension. Fall back to a plain name so theme lookup still works.
    if [ -f /usr/share/pixmaps/stm32cubemx.png ]; then
        ICON=/usr/share/pixmaps/stm32cubemx.png
    else
        ICON=stm32cubemx
    fi

    cat >"$DESKTOP_FILE" <<EOF || die "cannot write $DESKTOP_FILE"
[Desktop Entry]
Type=Application
Name=STM32CubeMX
GenericName=configuration tool for STM32 microcontrollers
Comment=graphical software configuration tool for STM32 microcontrollers that allows generating C initialization code
Icon=$ICON
Exec=$INSTALLED_BIN %F
Terminal=false
Categories=Development;IDE;
StartupNotify=false
EOF
    echo "stm32cubemx: installed desktop entry -> $DESKTOP_FILE"

    if command -v desktop-file-validate >/dev/null 2>&1; then
        desktop-file-validate "$DESKTOP_FILE" || die "generated desktop entry is invalid"
    fi
    refresh_desktop_db

    echo
    echo "Done. Launch STM32CubeMX from your application launcher, or run:"
    echo "  stm32cubemx"
    echo
    echo "If your launcher still shows the old behaviour, restart it (dms/quickshell,"
    echo "rofi, ...) or log out and back in to re-read the desktop entries."
}

do_uninstall() {
    removed=0
    for f in "$INSTALLED_BIN" "$DESKTOP_FILE"; do
        if [ -e "$f" ]; then
            rm -f "$f" && echo "stm32cubemx: removed $f"
            removed=1
        fi
    done
    [ "$removed" -eq 1 ] || echo "stm32cubemx: nothing to remove"
    refresh_desktop_db
    echo "stm32cubemx: the package itself is untouched; remove it with 'pacman -Rns stm32cubemx'"
}

do_status() {
    if [ -e "$INSTALLED_BIN" ]; then
        echo "wrapper:  installed  $INSTALLED_BIN"
    else
        echo "wrapper:  missing    $INSTALLED_BIN"
    fi
    if [ -e "$DESKTOP_FILE" ]; then
        echo "desktop:  installed  $DESKTOP_FILE (overrides /usr/share/applications)"
    else
        echo "desktop:  missing    $DESKTOP_FILE"
    fi
    if [ -x "$APP" ]; then
        echo "backend:  found      $APP"
    else
        echo "backend:  missing    $APP"
    fi
}

case $1 in
--install)
    do_install
    exit 0
    ;;
--uninstall)
    do_uninstall
    exit 0
    ;;
--status)
    do_status
    exit 0
    ;;
--help | -h)
    sed -n '2,26p' "$0" | sed 's/^# \{0,1\}//'
    exit 0
    ;;
esac

[ -x "$APP" ] || die "$APP not found (is the stm32cubemx package installed?)"

exec "$APP" "$@"
```

---

## 4. ST-LINK 探针普通用户无权限（2026-10-29）

**现象**：`lsusb` 能看到 ST-LINK（`0483:3748`、`0483:374b`、`0483:3752` 等），但 OpenOCD / pyOCD / VS Code 的 Cortex-Debug 一连探针就失败，报 `LIBUSB_ERROR_ACCESS` 或 `unable to open device`；只有 `sudo` 跑才正常。

**原因**：ST-LINK 需要 udev 规则给设备 `0660` 权限并绑定到某个组。ST 官方规则假定 `plugdev` 组，而 Arch Linux 没有这个组，等价的组是 `uucp`；同时保留 systemd 的 `uaccess` ACL，这样即使不加组也能用。

**解决方案**：写入 `/etc/udev/rules.d/99-stlink.rules`（规则取自 ST 的 `stlink-udev-rules 1.0.3-3` 包），然后重载 udev 并重插探针。

**完整脚本**（原 `install-stlink-udev.sh`，仓库里已不再保留该文件，需要时从这里复制；执行方式 `sudo sh install-stlink-udev.sh`）：

```sh
#!/bin/sh
# Install ST-LINK udev rules so a normal user can open the probe.
#
# Arch Linux uses the "uucp" group instead of "plugdev"; systemd's uaccess ACL
# is kept as well so it also works without group membership.
# Rule set taken from ST's stlink-udev-rules 1.0.3-3 bundle.
#
# Usage:
#   sudo sh install-stlink-udev.sh
#
# Then replug the ST-LINK (or run: sudo udevadm trigger --action=change \
# --subsystem-match=usb) and start the debug session again.

set -eu

if [ "$(id -u)" -ne 0 ]; then
    echo "需要 root 权限，请用: sudo sh $0" >&2
    exit 1
fi

RULES=/etc/udev/rules.d/99-stlink.rules

cat > "$RULES" <<'EOF'
# ST-LINK/V1, V2, V2-1 and V3 debug probes.
# Group "uucp" for Arch Linux; uaccess ACL for the active local session.
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3744", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv1_%n"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3748", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv2_%n"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="374b", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv2-1_%n"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3752", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv2-1_%n"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="374d", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv3loader_%n"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="374e", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv3_%n"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="374f", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv3_%n"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3753", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv3_%n"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3754", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv3_%n"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3755", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv3loader_%n"

SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="3757", \
    MODE="660", GROUP="uucp", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1", \
    SYMLINK+="stlinkv3_%n"
EOF

udevadm control --reload-rules
udevadm trigger --action=change --subsystem-match=usb

echo "已写入 $RULES 并重新加载 udev 规则。"
echo "请重新插拔 ST-LINK，然后在 VS Code 中重新开始调试。"
```

**验证**：重插探针后，`ls -l /dev/bus/usb/*/` 里对应节点的属组应为 `uucp`、权限 `crw-rw----`，且 `getfacl` 能看到 `user:<你的用户名>:rw-` 的 uaccess ACL。若仍失败，确认用户无需加入 `uucp`（ACL 已覆盖当前登录会话），并检查是否被 `ModemManager` 抢占（规则里的 `ENV{ID_MM_DEVICE_IGNORE}="1"` 正是为此）。

---

## 5. 串口权限开放（uucp 组）（2026-11-19）

**现象**：普通用户打开 `/dev/ttyUSB0`、`/dev/ttyACM0` 报 `Permission denied`，`sudo` 下才正常；`ls -l /dev/ttyUSB0` 显示属组为 `uucp`、权限 `crw-rw----`。

**原因**：Arch Linux 的 udev 默认把串口节点交给 `uucp` 组（Debian/Ubuntu 系是 `dialout`，见第 1 条），当前用户不在该组里就只剩 owner/other 权限位可用。

**开放权限**：

```bash
sudo usermod -aG uucp "$(whoami)"
```

命令检查：

- `-aG` 中 `-a` 是 append：只把 `uucp` **追加**到附加组，不影响用户已有的其它附加组。**必须带 `-a`**——写成 `usermod -G uucp` 会把附加组**覆盖**成只剩 `uucp`，是常见事故。
- `$(whoami)` 由当前 shell 展开成你的用户名（`sudo` 只作用于 `usermod`，不会把它变成 `root`）；等价写法 `sudo usermod -aG uucp "$USER"` 或 `sudo gpasswd -a "$USER" uucp`。
- 对已有用户重复执行是幂等的，只会提示已是成员，不会出错。
- **只对之后新建的登录会话生效**：当前 shell 继承的是旧组列表。需注销重登，或临时 `newgrp uucp` 仅在该子 shell 内验证。

**验证**：

```bash
id -nG | tr ' ' '\n' | grep -x uucp   # 当前会话是否已带上 uucp
getent group uucp                     # 组数据库里是否已有你的用户名
ls -l /dev/ttyUSB0                    # 属组应为 uucp、权限 crw-rw----
```

**取消开放（把用户移出 `uucp` 组）**：

```bash
sudo gpasswd -d "$(whoami)" uucp
```

> `usermod` **没有**「从组中删除」的选项；`usermod -G` 不带 `-a` 是**覆盖**附加组，不能当删除用。删除用 `gpasswd -d`，同样需要重新登录才生效，`getent group uucp` 里名字消失即生效。

**备注**：

- 只在本机图形会话里用串口时，systemd 的 `uaccess` ACL 通常已够用（`getfacl /dev/ttyUSB0` 能看到 `user:<你的用户名>:rw-`），加入 `uucp` 只是兜底。
- 若设备属组不是 `uucp`（厂商或 PlatformIO 的 udev 规则可能指定了别的组），以 `ls -l` 实际显示的组为准。
- 不想长期留在组里、只想用一次时：`sg uucp -c '命令'` 可单次以该组身份执行，不留永久成员关系。

---

## 模板

添加新问题时，按以下格式：

```markdown
### N. 问题标题（YYYY-MM-DD）

**解决方案**：

1. **步骤一** — 描述
2. **步骤二** — 描述
```
