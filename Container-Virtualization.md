# 📦 容器与虚拟化

> Docker、Podman、KVM/QEMU、virt-manager、Wine/Proton 等相关问题。

| # | 问题 | 环境 | 原因 / 解决方案 | 日期 |
|---|------|------|-----------------|------|
| 1 | **Niri 虚拟机内黑屏/卡死不动** | KVM/QEMU + Niri | **原因**：KVM 显卡配置未正确启用 3D 加速或 OpenGL 渲染<br><br>**解决方案（按顺序尝试）**：<br><br>**① 开启 3D 加速 + OpenGL**<br>确认虚拟机显卡的 3D 加速已开启（型号选 Virtio），且显式协议中 OpenGL 已启用。<br><br>**② 修改显卡 XML，删除 device 属性**<br>打开 KVM → 编辑 → 首选项 → 开启「启用 XML 编辑」。在显卡的 XML 中修改为：<br>`<video>`<br>  `<model type="virtio" heads="1" primary="yes">`<br>    `<acceleration accel3d="yes"/>`<br>  `</model>`<br>  `<address type="pci" domain="0x0000" bus="0x00" slot="0x01" function="0x0"/>`<br>`</video>`<br>即删除 `device="xxxxxx"` 这一整串后应用再尝试启动。<br><br>**③ 开启混合模式（核显+独显）并指定 rendernode**<br>查看渲染节点：`ls -l /dev/dri`（通常有 `renderD128`，也可能有 `renderD129`）<br>修改显式协议的 XML 内容如下：<br>`<graphics type="spice">`<br>  `<listen type="none"/>`<br>  `<image compression="off"/>`<br>  `<gl enable="yes" rendernode="/dev/dri/renderD128"/>`<br>`</graphics>`<br>如果 `renderD128` 不行，尝试改为 `renderD129`。 | 2025-07-08 |

---

## 模板

添加新问题时，请按以下格式填写：

```markdown
| # | **问题标题** | Docker/KVM/... | **原因**：简述原因<br>**解决**：`xxx` | 2025-01-01 |
```
