# 🏠 问题归档

> 我所遇到的问题及解决方案汇总 —— 按主题分类，方便查阅。

---

## 📂 分类索引

| 分类 | 说明 |
|------|------|
| [🖥️ 系统运维](System-Admin) | 系统安装、更新、服务管理、用户权限、分区挂载 |
| [💻 开发环境](Dev-Environment) | 编程语言、编译器、IDE、版本控制、构建工具、数据库 |
| [🌐 网络配置](Network) | 网络连接、代理设置、DNS 解析、防火墙、SSH、VPN |
| [🔧 硬件驱动](Hardware-Drivers) | 显卡（NVIDIA/AMD）、声卡、蓝牙、外设、内核模块 |
| [🛠️ 软件工具](Software-Tools) | 日常工具安装配置、应用兼容性、包管理、AUR |
| [🎨 桌面美化](Desktop-Customization) | 窗口管理器、终端美化（Zsh/Starship）、主题、字体 |
| [📦 容器与虚拟化](Container-Virtualization) | Docker、KVM/QEMU、virt-manager、Wine |
| [❓ 其他问题](Misc) | 未分类问题及实用小技巧 |

---

## ✏️ 如何添加新问题

在每个分类页面中，按表格格式添加一行：

```markdown
| N | **问题标题** | 环境/工具 | **原因**：简述原因<br>**解决**：`命令或操作` | 2025-01-01 |
```

### 示例

| # | 问题 | 环境 | 原因 / 解决方案 | 日期 |
|---|------|------|-----------------|------|
| 1 | **fcitx5 输入法无法激活** | Arch Linux + Niri | **原因**：缺少环境变量配置<br>**解决**：在 `~/.config/environment.d/im.conf` 中添加 `GTK_IM_MODULE=fcitx5` `QT_IM_MODULE=fcitx5` `XMODIFIERS=@im=fcitx5` | 2025-03-15 |
| 2 | **NVIDIA 驱动安装后黑屏** | Arch Linux + NVIDIA RTX 3060 | **原因**：mkinitcpio 未正确配置 `nvidia_drm.modeset=1`<br>**解决**：在 `/etc/default/grub` 的 `GRUB_CMDLINE_LINUX_DEFAULT` 中添加 `nvidia_drm.modeset=1`，然后 `sudo grub-mkconfig -o /boot/grub/grub.cfg` | 2025-04-02 |

---

## 📊 统计

| 分类 | 问题数 |
|------|:------:|
| [🖥️ 系统运维](System-Admin) | 0 |
| [💻 开发环境](Dev-Environment) | 0 |
| [🌐 网络配置](Network) | 0 |
| [🔧 硬件驱动](Hardware-Drivers) | 0 |
| [🛠️ 软件工具](Software-Tools) | 0 |
| [🎨 桌面美化](Desktop-Customization) | 0 |
| [📦 容器与虚拟化](Container-Virtualization) | 0 |
| [❓ 其他问题](Misc) | 0 |
| **合计** | **0** |

---

> 📝 **提示**：GitHub Wiki 支持直接在网页上编辑和创建页面，也可以 Clone 到本地用 Markdown 编辑器编辑后 Push。
