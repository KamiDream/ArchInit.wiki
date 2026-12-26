# 🖥️ 系统运维

> 系统安装、更新、服务管理、用户权限、分区挂载等相关问题。

---

## 1. 开机 TPM NvPCR 相关服务失败（2026-12-26）

**现象**：`systemctl --failed` 报告 3 个服务失败：

```text
● systemd-tpm2-setup-early.service  failed  Early TPM SRK Setup
● systemd-pcrproduct.service        failed  TPM NvPCR Product ID Measurement
● systemd-pcrlogin@1000.service     failed  TPM NvPCR Measurement of User Record for UID 1000
```

`journalctl` 中的关键日志：

```text
systemd-tpm2-setup[546]: NvPCRs can only be initialized in the initrd, not initializing NvPCR 'verity'. Is systemd-tpm2-setup-early.service included in the initrd?
systemd-tpm2-setup[546]: 4 NvPCRs failed to initialize, proceeding anyway.
systemd-pcrextend[553]: NvPCR 'hardware' is not initialized, cannot extend it.
systemd-pcrextend[853]: NvPCR 'login' is not initialized, cannot extend it.
```

**原因**：systemd 263 引入了 NvPCR 功能，定义在 `/usr/lib/nvpcr/{cryptsetup,hardware,login,verity}.nvpcr`，只能在 **initrd 阶段** 由 `systemd-tpm2-setup-early.service` 初始化。使用 systemd-boot 启动的 UKI 使 `ConditionSecurity=measured-os` 成立，主系统于是会去扩展 NvPCR，但 initrd 用的是 mkinitcpio 的 `udev`（busybox）hook，里面不含 systemd，也就没有该 service 和 `.nvpcr` 文件，NvPCR 从未初始化，三个服务因此失败。与 TPM 硬件无关（`/dev/tpm0` 正常，SRK 已存在，`tpm_crb` / `tpm_tis` 为内核 builtin）。

**解决方案**：把 initrd 从 `udev` hook 换成 `systemd` hook，让 initrd 负责初始化 NvPCR：

1. **修改 `/etc/mkinitcpio.conf`** — 把 `udev` 改为 `systemd`，`keymap consolefont` 改为 `sd-vconsole`：

   ```bash
   sudo sed -i 's|^HOOKS=.*|HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block filesystems fsck)|' /etc/mkinitcpio.conf
   ```

   > 无 `encrypt` / `resume` hook 的普通安装可直接换；如有 LUKS 加密需把 `encrypt` 换成 `sd-encrypt`，`resume` 换成 `systemd-hibernate-resume` 相关 hook。

2. **重建 initrd / UKI**：

   ```bash
   sudo mkinitcpio -P
   ```

   生成结果中应包含以下文件（可用 `lsinitcpio` 检查）：

   ```text
   usr/lib/systemd/system/systemd-tpm2-setup-early.service
   usr/lib/systemd/systemd-tpm2-setup
   usr/lib/nvpcr/{cryptsetup,hardware,login,verity}.nvpcr
   usr/lib/libtss2-*.so*
   ```

3. **重启** — 启动后 `systemctl --failed` 应无失败单元；之后由 pacman 的 `90-mkinitcpio-install.hook` 在内核更新时自动重建。

> **备选方案（只消除报错，不修复 NvPCR 功能）**：mask 掉相关单元，NvPCR 相关功能（pcrlock、systemd-cryptsetup nvpcr 等）保持不可用：
>
> ```bash
> sudo systemctl mask systemd-tpm2-setup-early.service systemd-pcrproduct.service 'systemd-pcrlogin@.service'
> ```

---

## 模板

添加新问题时，按以下格式：

```markdown
### N. 问题标题（YYYY-MM-DD）

**解决方案**：

1. **步骤一** — 描述
2. **步骤二** — 描述
```
