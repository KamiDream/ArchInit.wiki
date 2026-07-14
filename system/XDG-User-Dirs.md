# 📁 XDG 用户目录

> XDG 用户目录配置，包括 `~/.config/user-dirs.dirs` 文件管理、目录名本地化与迁移等问题。

---

## 1. 每次重启 Home 目录自动生成 Screenshots 文件夹（2026-07-14）

> 每次重启后，`~/Screenshots` 文件夹都会自动出现在 Home 目录下。

**原因**：`~/.config/user-dirs.dirs` 中缺少 `Pictures` 路径配置。当该配置缺失时，系统会自动补全并创建对应的文件夹（例如 `Screenshots`），而不是只创建配置文件中规定的内容。

**解决方案**：使用 `patch.sh` 中的 XDG 用户目录转英文功能，确保 `user-dirs.dirs` 配置完整。

1. **运行 XDG 用户目录转英文** — 执行 `patch.sh` 中的 `XDG 用户目录转英文 / Migrate XDG Dirs to English` 功能，将 `~/.config/user-dirs.dirs` 中的中文目录名转换为英文，并补全所有缺失的路径条目
2. **重启或重新登录** — 退出会话后重新登录，确认 Home 目录不再自动生成多余的文件夹

---

## 模板

添加新问题时，按以下格式：

```markdown
### N. 问题标题（YYYY-MM-DD）

**解决方案**：

1. **步骤一** — 描述
2. **步骤二** — 描述
```
