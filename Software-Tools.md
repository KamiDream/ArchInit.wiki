# 🛠️ 软件工具

> 日常工具安装配置、应用兼容性、包管理、AUR 等相关问题。

### 1. DMS 警告字体缺失（2026-07-09）

**解决方案**：

安装所需字体：

```bash
sudo pacman -S ttf-fira-code inter-font
```

### 2. 明月拼音无法使用简体中文（2026-07-09）

**原因**：

明月拼音（`luna_pinyin` / `luna_pinyin_simp`）的繁简转换模块存在问题，导致无法正常输出简体中文。

**解决方案**：

更换为雾凇拼音（Rime-ice）一步到位：

1. **使用 [`niri_append.sh`]脚本安装（推荐）** — 运行脚本后选择 **Step 11: 雾凇拼音 / Rime-ice Input Method** 即可自动完成安装与配置,记得重启。
2. **手动安装**：
   - 安装词库：`yay -S rime-ice-pinyin-git`
   - 将项目仓库中的 [`fcitx5/default.custom.yaml`] 复制到 `~/.local/share/fcitx5/rime/default.custom.yaml`，将默认方案设为 `rime_ice`
   - 重启 Fcitx5 或右键托盘图标 → 重新部署，使配置生效
3. **验证** — 切换输入法后输入中文，确认输出为简体中文

### 3. OBS 提示插件加载失败：frontend-tools（2026-07-14）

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
### N. 问题标题

**解决方案**：

1. **步骤一** — 描述
2. **步骤二** — 描述
```
