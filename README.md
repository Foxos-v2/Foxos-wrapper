# Foxos-wrapper

Winlator Bionic/CMOD compatible (DX) Vk-on-Vk wrapper for Mali, old Adreno drivers, and Xclipse.
兼容 Winlator Bionic/CMOD 的（DX）Vk-on-Vk 封装层，适用于 Mali、旧 Adreno 驱动和 Xclipse。

Upstream: https://github.com/leegao/bionic-vulkan-wrapper  
Build: https://github.com/leegao/vulkan_wrapper_termux-packages

## 预构建包

Release：[wrapper-packages](https://github.com/Foxos-v2/Foxos-wrapper/releases/tag/wrapper-packages)

- [bionic.tar.xz](https://github.com/Foxos-v2/Foxos-wrapper/releases/download/wrapper-packages/bionic.tar.xz)
- 大小：2,077,860 字节
- SHA-256：`657ccc7bfd6788b87873e8811f5c1a8c38aec6240c0e6d81cb952283f1aebb53`
- 包内版本：v0.0.5r5
- 包内文件：`libvulkan_wrapper.so`、`libhook_impl.so`、`libmain_hook.so`、`libfile_redirect_hook.so`、`libgsl_alloc_hook.so`、`README.txt`

## 使用方法

1. 将 `bionic.tar.xz` 放到：
   `/data/data/com.termux/files/usr/glibc/opt/wrapper/bionic.tar.xz`
2. 打开 Wine 菜单，进入“驱动切换”，选择 **Bionic**。
3. 菜单会把包解压到同目录，把 hooks 复制到 `glibc/opt/vortek/server`，并让 Vortek 宿主以 `--libvulkan .../libvulkan_wrapper.so` 启动。
4. 还需要 Vortek 包；如果缺少 Vortek 客户端，菜单会先解压 `glibc/opt/vortek/vortek.tar.gz`。

说明：本包是 Android/Bionic ELF（NDK 构建），由 Termux 侧的 Vortek 宿主加载，不是 glibc ELF；FoxOS glibc Wine 通过 Vortek 客户端使用这个 Bionic 驱动。
