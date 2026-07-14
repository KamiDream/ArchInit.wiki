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

## 模板

添加新问题时，按以下格式：

```markdown
### N. 问题标题（YYYY-MM-DD）

**解决方案**：

1. **步骤一** — 描述
2. **步骤二** — 描述
```
