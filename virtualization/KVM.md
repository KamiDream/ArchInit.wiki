# 📦 KVM/QEMU 虚拟化

> [KVM](https://linux-kvm.org/) / [QEMU](https://www.qemu.org/) 虚拟化环境的相关问题，包括 virt-manager 管理工具。

---

## 1. KVM 启动 Niri + DMS 黑屏/卡死不动（2026-07-08）

**解决方案**：

1. **开启 3D 加速 + OpenGL** — 确认虚拟机显卡的 3D 加速已开启（型号选 Virtio），且显式协议中 OpenGL 已启用。

2. **修改显卡 XML，删除 device 属性** — 打开 KVM → 编辑 → 首选项 → 开启「启用 XML 编辑」。将显卡 XML 修改为：

   ```xml
   <video>
     <model type="virtio" heads="1" primary="yes">
       <acceleration accel3d="yes"/>
     </model>
     <address type="pci" domain="0x0000" bus="0x00" slot="0x01" function="0x0"/>
   </video>
   ```

   即删除 `device="xxxxxx"` 这一整串后应用再尝试启动。

3. **开启混合模式（核显+独显）并指定 rendernode** — 执行以下命令查看渲染节点：

   ```bash
   ls -l /dev/dri
   ```

   通常有 `renderD128`，也可能有 `renderD129`。修改显式协议的 XML 为：

   ```xml
   <graphics type="spice">
     <listen type="none"/>
     <image compression="off"/>
     <gl enable="yes" rendernode="/dev/dri/renderD128"/>
   </graphics>
   ```

   如果 `renderD128` 不行，尝试改为 `renderD129`。

---

## 2. virt-manager 控制台报「指定的像素格式没有可用的设置」（2026-11-20）

**现象**：virt-manager 的 SPICE 控制台显示 `指定的像素格式没有可用的设置`（No available configurations for the given pixel format）。虚拟机本身启动正常，guest 的 `virtio-vga-gl` + `spice gl=on` 也没问题——失败的是宿主机上 GTK3 客户端在**原生 Wayland** 下创建 GL 上下文这一步。

**原因**：GTK3 的 Wayland 后端 `find_eglconfig_for_window()` 调 `eglChooseConfig()` 时没有指定 `EGL_RENDERABLE_TYPE`，按 EGL 规范缺省按 `EGL_OPENGL_ES_BIT`（GLES 1）过滤；当前 Mesa 不提供 ES1 renderable config，于是返回 0 个配置，`GtkGLArea` 初始化失败（改用 `EGL_OPENGL_BIT` 或 `EGL_OPENGL_ES2_BIT` 均能返回 20 个）。X11 下 `GtkGLArea` 走 GLX，所以正常。

**解决方案**：让 virt-manager 以 X11 客户端运行（Xwayland / xwayland-satellite），不改 GTK、不装补丁、不改虚拟机配置。

1. **临时启动** — 先退出 virt-manager（**关闭 virt-manager 不会停止虚拟机**）后执行：

   ```sh
   GDK_BACKEND=x11 virt-manager
   ```

   若提示 `cannot open display`，显式指定 xwayland-satellite 的显示号：

   ```sh
   GDK_BACKEND=x11 DISPLAY=:1 virt-manager
   ```

2. **持久生效** — 生成用户级 desktop entry 覆盖，只改 `Exec`：

   ```sh
   mkdir -p ~/.local/share/applications
   sed 's|^Exec=virt-manager$|Exec=env GDK_BACKEND=x11 virt-manager|' \
       /usr/share/applications/virt-manager.desktop \
       > ~/.local/share/applications/virt-manager.desktop
   update-desktop-database ~/.local/share/applications
   ```

   niri 快捷键或脚本里启动则用 `env GDK_BACKEND=x11 virt-manager`（环境无 `DISPLAY` 时再加 `DISPLAY=:1`）。

3. **确认已走 X11** —

   ```sh
   pgrep -af /usr/bin/virt-manager
   grep -z GDK_BACKEND=x11 /proc/<PID>/environ && echo "X11 backend"
   xprop -name "Virtual Machine Manager" WM_CLASS
   ```

   直观验证：打开控制台不再报错，3D 画面正常。

4. **还原** —

   ```sh
   rm ~/.local/share/applications/virt-manager.desktop
   update-desktop-database ~/.local/share/applications
   ```

**注意**：

- 只有 virt-manager 这一个窗口走 Xwayland（`xwayland-satellite`，`:1`），niri 会话与其它 GTK 程序仍是原生 Wayland。**不要**把 `GDK_BACKEND=x11` 写进 `environment.d` 全局生效。
- 不影响 guest：`virtio-vga-gl` + `spice gl=on` 保持不变，guest 内仍有 virgl 加速。
- 该窗口的缩放、输入法、剪贴板行为可能和原生 Wayland 窗口略有差异。

**未采用的方案**：给 GTK3 补 `EGL_RENDERABLE_TYPE`（`gtk3-egl-renderable-type.patch`，需重编 gtk3）；`LD_PRELOAD` 兼容层（本机已验证可行，但属临时手段）；关闭 3D 加速（guest 内退回 llvmpipe 软件渲染，性能差）。

**本机环境**：Arch Linux + niri（Wayland）+ xwayland-satellite（`:1`）；Intel ARL / i915，Mesa 26.3.1；gtk3 3.24.52、spice-gtk 0.43、qemu 11.1.3、virt-manager 5.1.0。systemd 用户环境已含 `DISPLAY=:1` 与 `WAYLAND_DISPLAY=wayland-1`，故经启动器（含 `systemd-run --user`）拉起也能正常工作。

---

## 模板

添加新问题时，按以下格式：

```markdown
### N. 问题标题（YYYY-MM-DD）

**解决方案**：

1. **步骤一** — 描述
2. **步骤二** — 描述
```
