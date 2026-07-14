# 📹 OBS Studio

> [OBS Studio](https://obsproject.com/) 安装配置与常见问题。

---

## 1. OBS 提示插件加载失败：frontend-tools（2026-07-14）

**原因**：

OBS 启动时检测到过时或不兼容的 `frontend-tools` 插件，导致加载失败。

**解决方案**：

1. **关闭 OBS**
2. **删除有问题的插件文件**：

   ```bash
   sudo rm -rf /usr/lib/obs-plugins/frontend-tools.so
   sudo rm -rf /usr/share/obs/obs-plugins/frontend-tools
   ```

3. **重新打开 OBS** — 插件已移除，警告不再出现

---

## 模板

添加新问题时，按以下格式：

```markdown
### N. 问题标题（YYYY-MM-DD）

**解决方案**：

1. **步骤一** — 描述
2. **步骤二** — 描述
```
