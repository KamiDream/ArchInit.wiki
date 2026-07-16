# 📊 LibreOffice

> [LibreOffice](https://www.libreoffice.org/) 安装配置与常见问题。

---

## 1. LibreOffice 无法转换成 Excel（2026-07-16）

**原因**：

用户配置文件损坏，导致 LibreOffice 在转换文档到 Excel 格式时异常。

**解决方案**：

1. **关闭 LibreOffice**
2. **删除用户配置文件**：

   ```bash
   rm -rf ~/.config/libreoffice
   ```

3. **重新打开 LibreOffice** — 配置文件自动重建，转换功能恢复正常

---

## 模板

添加新问题时，按以下格式：

```markdown
### N. 问题标题（YYYY-MM-DD）

**解决方案**：

1. **步骤一** — 描述
2. **步骤二** — 描述
```
