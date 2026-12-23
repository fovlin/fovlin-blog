# Linux 双显卡切换

程序默认跑在集显时，用环境变量指定显卡。

## AMD

Mesa 的 `DRI_PRIME`：

```bash
DRI_PRIME=1 <命令>
```

支持：

- `DRI_PRIME=N`：第 N 个非默认 GPU。
- `DRI_PRIME=pci-0000_02_00_0`：按 PCI 总线选择。
- `DRI_PRIME=vendor_id:device_id`：按厂商/设备 ID 选择。
- Vulkan 加 `!` 只暴露所选 GPU，如 `DRI_PRIME=1!`。

## NVIDIA

```bash
__NV_PRIME_RENDER_OFFLOAD=1 <命令>
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia <命令>   # GLX
```

更细的控制：

- Vulkan：`__VK_LAYER_NV_optimus=NVIDIA_only` 或 `non_NVIDIA_only`。
- OpenGL：`__NV_PRIME_RENDER_OFFLOAD_PROVIDER=NVIDIA-G0` 指定具体 GPU；名称用 `xrandr --listproviders` 查看。

## 参考

- [NVIDIA driver index](https://download.nvidia.com/XFree86/)
- [Arch Linux Wiki: PRIME](https://wiki.archlinux.org.cn/title/PRIME)
- [Mesa 3D Environment Variables](https://docs.mesa3d.org/envvars.html#envvar-DRI_PRIME)

## 相关

- [桌面环境、驱动与显卡](/notes/linux/desktop-and-gpu)：桌面环境、终端提示符与 NVIDIA 驱动安装。
