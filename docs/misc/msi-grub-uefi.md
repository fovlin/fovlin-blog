# MSI 微星主板 Linux 引导排障记录

> 在 MSI PRO B860M-B WIFI 上安装 Arch Linux + GRUB：标准方式安装后，`EFI` 启动项在重启时被固件删除；最终通过保留回退路径文件解决。

## TL;DR

微星部分主板的 UEFI 固件在 **`/EFI/BOOT/BOOTX64.EFI` 不存在** 时，会在重启后删除 `/EFI/GRUB/grubx64.efi` 对应的自定义 NVRAM 启动项。

解决办法（任选其一）：

**方案 A：直接安装到回退路径（不依赖 NVRAM 启动项）**

```bash
sudo grub-install --target=x86_64-efi --efi-directory=/boot \
  --bootloader-id=GRUB --removable
```

**方案 B：回退路径放占位文件，保留标准 NVRAM 启动项**

```bash
sudo mkdir -p /boot/EFI/BOOT
sudo touch /boot/EFI/BOOT/BOOTX64.EFI
sudo grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

如果你也遇到 **`efibootmgr` 里明明有 `GRUB`，重启后启动项消失/直接黑屏/进 BIOS**，先检查回退路径上有没有文件，而不是怀疑分区类型。

---

## 测试环境

| 项目 | 信息 |
| --- | --- |
| 主板 | MSI PRO B860M-B WIFI (MS-7E45) |
| BIOS | 1.A70, 2026-06-25 |
| 系统 | Arch Linux (rolling) |
| 引导 | GRUB 2.16, UEFI 模式 |
| Secure Boot | 关闭 |
| 磁盘 | NVMe，/boot 独立 FAT32 分区（ESP） |
| Shell | bash |

---

## 问题现象

按 Arch Wiki 标准方式安装 GRUB：

```bash
sudo grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

安装过程正常：

```text
正在为 x86_64-efi 平台进行安装。
安装完成。没有报告错误。
```

此时 `efibootmgr` 可以看到新建的启动项：

```text
BootOrder: 0000,0001
Boot0000* GRUB     HD(1,GPT,...)/\EFI\GRUB\grubx64.efi
Boot0001* UEFI OS  HD(1,GPT,...)/\EFI\BOOT\BOOTX64.EFI
```

重启后：

```text
BootCurrent: 0001
BootOrder: 0001
Boot0001* UEFI OS  HD(1,GPT,...)/\EFI\BOOT\BOOTX64.EFI
```

- `Boot0000* GRUB` **消失**
- `BootOrder` 只剩 `0001`
- BIOS 启动菜单里看不到 `GRUB` / `Arch Linux`
- 严重时直接黑屏一段时间后失败，或回到 BIOS

---

## 对照实验

| 实验 | /boot 分区类型 | /EFI/BOOT/BOOTX64.EFI | 结果 |
| --- | --- | --- | --- |
| 1 | Linux filesystem | 不存在 | GRUB 启动项重启后消失 |
| 2 | EFI System Partition | 不存在 | GRUB 启动项重启后仍消失 |
| 3 | EFI System Partition | 0 字节占位文件 | GRUB 启动项保留，成功从它启动 |
| 4 | EFI System Partition | 可用的 GRUB 文件 | 正常启动，无黑屏等待 |

实验 2 把分区类型改成标准 ESP 后问题依旧，说明 **分区类型不是根因**：

```bash
# 实验 2 之前执行过
sudo parted /dev/nvme0n1 set 1 esp on
```

实验 3 只增加了一个 0 字节文件后重启：

```text
BootCurrent: 0000
BootOrder: 0001,0000
Boot0000* GRUB     .../\EFI\GRUB\grubx64.efi
Boot0001* UEFI OS  .../\EFI\BOOT\BOOTX64.EFI
```

`BootCurrent: 0000` 证明系统确实从标准 NVRAM 启动项 `GRUB` 启动，而且该项存活过了重启。

> 说明：实验 3 中固件把 `BootOrder` 改成了 `0001,0000`，先尝试空的 `BOOTX64.EFI`，等待超时后才尝试 `0000`，所以会有一段黑屏。实验 4 把真正可用的 GRUB 文件放到回退路径后，黑屏等待消失。

---

## 根因分析

这块微星主板的 UEFI 实现有一个非标准行为：

> 当回退启动路径 `/EFI/BOOT/BOOTX64.EFI` 不存在时，固件会在重启后清理/丢弃其他自定义 UEFI 启动项；当该路径上存在任意文件时，自定义启动项才会被保留。

这解释了几个现象：

- **`grub-install --removable` 能启动**：GRUB 直接写在 `/EFI/BOOT/BOOTX64.EFI`，固件走回退路径，不依赖 NVRAM 启动项。
- **标准 `grub-install` 不行**：只写 `/EFI/GRUB/grubx64.efi` 并创建 NVRAM 项，不创建回退文件，启动项被固件删除。
- **改成 ESP 分区类型也不行**：固件检查的是文件是否存在，而不是分区类型。

社区中 MSI Z170、Z270、Z490、Z690、X570 等主板也有类似报告，说明这并非个例。

---

## 解决方案

### 方案 A：`--removable`（最简单，放弃独立 NVRAM 启动项）

```bash
sudo grub-install --target=x86_64-efi --efi-directory=/boot \
  --bootloader-id=GRUB --removable
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

特点：

- 写入 `\EFI\BOOT\BOOTX64.EFI`
- BIOS 里通常显示为 `UEFI OS` 之类的通用项
- 不依赖微星 NVRAM 实现
- 缺点：和 Windows 共用 ESP 时，回退路径可能和 Windows fallback 冲突或被更新覆盖

### 方案 B：标准安装 + 占位文件（推荐）

```bash
sudo mkdir -p /boot/EFI/BOOT
sudo touch /boot/EFI/BOOT/BOOTX64.EFI

sudo grub-install --target=x86_64-efi \
  --efi-directory=/boot \
  --bootloader-id=GRUB

sudo grub-mkconfig -o /boot/grub/grub.cfg
```

查看启动项并调整顺序：

```bash
efibootmgr -v
sudo efibootmgr -o 0000,0001  # 以实际输出中的编号为准
```

### 方案 C：标准安装 + 可用 GRUB 作为回退文件（最终形态）

```bash
sudo cp /boot/EFI/GRUB/grubx64.efi /boot/EFI/BOOT/BOOTX64.EFI
sudo efibootmgr -o 0000,0001
```

效果：

- `\EFI\GRUB\grubx64.efi`：标准 NVRAM 启动项
- `\EFI\BOOT\BOOTX64.EFI`：回退路径保险
- 两条路径都能进入 GRUB，无黑屏等待

---

## 其他发行版会中招吗？

不一定。Arch 中招是因为 `grub-install` 默认不创建 `/EFI/BOOT/BOOTX64.EFI`。

例如 Fedora 的 `shim-x64` 软件包会主动把回退文件铺到 ESP：

```text
cp -pR /usr/lib/efi/shim/16.1-7/EFI/fedora/. /boot/efi/EFI/fedora
cp -pR /usr/lib/efi/shim/16.1-7/EFI/BOOT/.   /boot/efi/EFI/BOOT
```

其中包含 `EFI/BOOT/BOOTX64.EFI`。因此新盘正常安装 Fedora 通常会自带回退文件，大概率可以正常启动。

安装后建议确认：

```bash
ls -l /boot/efi/EFI/BOOT/BOOTX64.EFI
ls -l /boot/efi/EFI/fedora/shimx64.efi
efibootmgr -v | grep -i fedora
```

如果目标 ESP 上没有回退文件，可以补一个占位文件后重新写入启动项；如果使用 systemd-boot，`bootctl install` 通常也会生成 `EFI/BOOT/BOOTX64.EFI`。

---

## 排查命令备忘

```bash
# NVRAM 启动项
efibootmgr -v

# ESP 文件树
find /boot/EFI -maxdepth 3 -printf '%y %p %s\n'

# 分区类型
lsblk -o NAME,SIZE,FSTYPE,PARTTYPE,PARTTYPENAME
parted /dev/nvme0n1 print

# GPT 备份
sudo sfdisk --dump /dev/nvme0n1 | sudo tee gpt-backup.txt
```

---

## 注意事项

1. **准备一个可启动的 Live USB**，折腾引导前先确保能救急。
2. 与 Windows 共用 ESP 时，操作 `/EFI/BOOT/BOOTX64.EFI` 前先备份。
3. 修改分区类型前先备份 GPT：`sudo sfdisk --dump /dev/nvme0n1 > gpt-backup.txt`。
4. 本文仅针对实测平台：MSI PRO B860M-B WIFI + BIOS 1.A70 + Arch Linux。不同型号/BIOS 版本行为可能不同，后续 BIOS 更新也可能修复该问题。
5. 如果你遇到“`efibootmgr` 有启动项，重启就消失”，请优先检查 `/EFI/BOOT/BOOTX64.EFI` 是否存在。

---

## 参考

- [Arch Wiki: GRUB](https://wiki.archlinux.org/title/GRUB)
- [MSI Motherboard Woes — kris.sh](https://kris.sh/posts/msi-motherboard-woes/)
- [Arch Linux BBS: GRUB UEFI entry being deleted on reboot](https://bbs.archlinux.org/viewtopic.php?id=257156)
- [Arch Linux BBS: Efi boot entry disappears after reboot (MSI)](https://bbs.archlinux.org/viewtopic.php?id=250928)
- [Arch Linux BBS: Dualboot MSI Motherboard Bootable Entry Missing/Resets](https://bbs.archlinux.org/viewtopic.php?id=283676)
- [Arch Linux BBS: Cannot get UEFI/grub to work with MSI motherboard](https://bbs.archlinux.org/viewtopic.php?id=283707)

---

## License

本文内容可作为技术记录自由转载/引用，请保留出处链接。

原文链接：[知乎专栏](https://zhuanlan.zhihu.com/p/2119138126555772670)
